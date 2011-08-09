# How to run FORMA #

This stuff applies as forma-clj 0.2.0 on the master branch.

## Booting the Cluster ##

The first step is to boot up the damned hadoop cluster. Start up a repl, navigate over to `forma.hadoop.cluster`, compile the namespace, and call `(create-cluster <node-count>)`. Tweak the cluster definition, if you want! We're going to have to mess around with this so that different clusters become default for different jobs.

Once the cluster successfully loads, head to the AWS console, get the DNS name for the jobtracker, start up a terminal window and ssh in.

## Uploading the Jar ##

Next step is actually getting the project jar up onto the cluster. In the root directory of `forma-clj`, run

    $ cake clean; cake deps; cake uberjar

This will create a file called something like `forma-0.2.0-SNAPSHOT-standalone.jar`. Once this has finished, run (with the proper path and DNS address, of course):

    $ scp ./the-uber.jar ec2.dns.address:/home/hadoop/forma-standalone.jar

Once that's done, we're ready to go! Head back to the terminal window with the SSH connection.

## Hadoop User ##

On the cluster, we need to act as the Hadoop user to run this stuff. Do so by typing the following:

    $ sudo su - hadoop

## Preprocessing ##

This section describes how to process raw files into our datastore. Currently, this datastore is located in the `redddata` bucket on our S3 account. Replace `redddata` if that changes.

### MODIS Preprocessing ###

Right now, it's a simple command to go and process all MODIS HDF files at some given path on S3 into our datastore. Try this:

    $ hadoop jar forma-standalone.jar forma.hadoop.jobs.preprocess modis s3n://modisdata/MOD13A3/*/ s3n://pailbucket/rawstore/ :IDN

The final arguments, slapped onto the end, can be country codes or tiles, formatted as `[8 6]`. The system will find the union, and ONLY process files inside the supplied directory template that match these tiles. In the example above, `MOD13A3/*/` refers to a directory structure of `<dataset>/<date>/`. We pull from all dates, here. We'll do some more work on allowing this to happen more dynamically.

## PRECL Preprocessing ##

This isn't totally up to speed, now, since I haven't handled the case of grabbing PRECL data in the middle of the year -- we're in danger of processing a bunch of empty values into the datastore, since we don't have a filter. Don't worry about this for now!

To process data into the datastore, do this:

    $ hadoop jar forma-standalone.jar forma.hadoop.jobs.preprocess rain s3n://modisdata/PRECL/ s3n://pailbucket/rawstore/ :IDN

Same deal with with MODIS. Need to adjust this for better handling of file selection, so we don't have to grab all of these (or type in the exact filename).

### Timeseries ###

To get the rain and ndvi series loaded, we ran

    $ hadoop jar jarpath forma.hadoop.jobs.load_tseries "s3n://redddata/ndvi/1000-32/*/*/" "/timeseries/ndvi/"
    $ hadoop jar jarpath forma.hadoop.jobs.load_tseries "s3n://redddata/precl/1000-32/*/*/" "/timeseries/precl/"

This loads EVERYTHING from the NDVI and PRECL datastores. We depend on a function in run-forma right now to trim the ends of these, as they definitely don't match up.

## Fires Pre and TimeSeries ##

To process ALL monthly and daily fires data into the redd bucket:

    $ hadoop jar forma-standalone.jar forma.source.fire "monthly" "s3n://modisfiles/MonthlyFires/" "s3n://pailbucket/rawstore/"
    $ hadoop jar forma-standalone.jar forma.source.fire "daily" "s3n://modisfiles/DailyFires/" "s3n://pailbucket/rawstore/"

The months business only needed to happen the first time, really. The days are the files that need to get continually updated... This is a bad model, as we can't append onto our datastore. Really, we need to use something like Pail, to give ourselves safe updates.

Next, to get ready for the FORMA analysis and process this stuff into timeseries located on HDFS, run the following:

    $ hadoop jar forma-standalone.jar forma.source.fire "32" "2000-11-01" "2011-04-01" "s3n://redddata/fire/1000-01/*/" "/timeseries/fire/"

The last command loads all of the fire timeseries into HDFS. We start at "2000-11-01" because that's where our data starts. Because these timeseries consist of running totals of the information in each FireTuple, `forma.hadoop.jobs.run-forma/adjust-fires` just drops the unneeded values off of the beginning and end of the timeseries that we've constructed. (It also means we need to load full timeseries initially. For something like NDVI, We can get away with loading the beginning of the period minus the long block, or whatever the hell the trends functions need.)

## Static Dataset Processing ##

Currently, static datasets need to have an entry in `forma.static/static-datasets`. If the supplied resolution of the ASCII grid is higher than the supplied MODIS resolution, the ASCII dataset is downsampled; the system pulls apart all rows and columns, converts them to MODIS pixel coordinates, and then runs some sort of aggregation on all duplicates. Currently, we support `max` and `sum`. It's trivial to support `avg`, `min`, etc given their support in cascalog.

If the static dataset needs to be upsampled, we generate a temporary tap of MODIS pixels and do a join between these and the torn apart ASCII grid, forcing the sampling (and lots of duplication of values). This choice happens without user input.

GZIPPED files can't be chunked from S3 -- currently, we have to transfer these files over to the jobtracker, unzip them, put them in HDFS before loading them in.

    $ sudo apt-get install unzip  
    $ wget asciipath.txt.gz
    $ unzip asciipath.txt.gz
    $ hadoop dfs -copyFromLocal ./asciipath.txt ascii-path.txt
    $ rm asciipath.txt; rm asciipath.txt.gz

Now we're good to go for processing:

    $ hadoop jar forma-standalone.jar forma.hadoop.jobs.preprocess static /home/hadoop/asciipath.txt s3n://redddata/ :IDN

## Running FORMA ##

Now, we have all of the pieces necessary to run FORMA, the big job! Currently it takes a bunch of paths. Note that we don't have a country static dataset yet, so we can't really do this successfully. GADM is too finely segmented.

    $ hadoop jar forma-standalone.jar forma.hadoop.jobs.run_forma /timeseries/ndvi/ /timeseries/precl/
                /timeseries/fire/ s3n://redddata/vcf/1000-00/*/ s3n://redddata/gadm/1000-00/*/ s3n://outbucket/

It's really important to have that trailing slash on the output path!

That path to VCF and country is simply not going to work for us now. We need to write code that generates a template path to pull only the proper tiles. Or, we need to get our `dfs-datastores` integration working really well.

The final step would be concatenating all of the files at the final directories into one file, then appending a CSV header onto each one. That's being discussed in [this cascading thread](http://groups.google.com/group/cascading-user/browse_thread/thread/b91f0cbdbaae50ff?hl=en).

## Running Forma with Dan -- the New Way

Tonight, we're going to run the following commands, prefixed with `hadoop jar /home/sritchie/forma.jar`:

    forma.hadoop.jobs.preprocess.PreprocessModis "s3n://modisfiles/MOD13A2/" "s3n://pailbucket/rawstore/" "*" :IDN :MYS
    forma.hadoop.jobs.timeseries.DynamicTimeseries "s3n://pailbucket/rawstore/" "s3n://pailbucket/timeseries/" "1000" "16"
    forma.hadoop.jobs.scatter.RunForma "s3n://pailbucket/rawstore/" "s3n://pailbucket/timeseries/" "s3n://formares/unbucked/" ":1000-16" ":IDN" ":MYS"
    forma.hadoop.jobs.scatter.BucketForma "s3n://formares/unbucked/" "s3n://formares/bucked/"
