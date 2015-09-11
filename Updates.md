## Update input data

### local setup

```shell
git clone https://github.com/wri/modis-sync.git
git clone https://github.com/wri/forma-updates-rain.git
```

Make sure you have credentials set up - you need aws_access_key_id and aws_secret_access_key as environment variables

### cloud setup

To avoid having to clone anything or set up credentials, log into our always-on micro instance (ssh -i ~/.ssh/id_rsa-forma-keypair.pem ubuntu@ec2-107-22-159-109.compute-1.amazonaws.com) and run the scripts below.

### scripts

These scripts update the rain data (the major constraint), and sync new fires and MODIS vegetation data sets to our S3 buckets.

```shell
email='your@email.com'
python ~/forma-updates-rain/src/forma_updates/rain_update.py
python ~/forma-updates-rain/src/forma_updates/fires_update.py --bucket modisfiles --staging-bucket modisfiles -e $email
python ~/modis-sync/modis_sync/modis.py --bucket modisfiles --staging-bucket modisfiles —emails $email
```

## Set up a cluster

Download the AWS EMR ruby client ([installation instructions](http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/emr-cli-install.html#emr-gsg-install-ruby)):

https://aws.amazon.com/developertools/2264

Make the proper version of Ruby active.

```shell
/bin/bash --login
rvm use 1.8.7 # EMR CLI
```

Make sure you have `credentials.json` in the folder you’re launching the cluster from. I usually keep it in the forma-clj project folder. It's in [`.gitignore`](https://github.com/wri/forma-clj/blob/ecc2184cb8f68428958bc90085f079d6f28ba9ca/.gitignore#L1) so you shouldn't worry about committing it.

```json
{
    "access-id": "<id>",
    "private-key": "<pk>",
    "key-pair": "forma-keypair",
    "key-pair-file": "~/.ssh/id_rsa-forma-keypair",
    "log-uri": "s3n://reddemrlogs"
}
```

Run these commands to launch a properly configured cluster. Two hundred of these `c3.2xlarge` instances is a nice balance of cost, speed of completion, and availability. If you can't get this many instances in a particular availability zone (we default to `us-east-1d`), just pick another one in `us-east-1`. Check the `c3.2xlarge` spot prices in the [AWS console](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#SpotInstances:sort=requestId) to see where you are more likely to have success. Processing should take 6 hours or so with a cluster configured this way, assuming no hiccups.

```shell
$ instancecount=200
$ bidprice=0.50
$ mappers=5
$ reducers=4
$ availabilityzone="us-east-1d"
$ elastic-mapreduce --create --alive --name dev --availability-zone $availabilityzone --ami-version 2.0.5 --instance-group master --instance-type c3.2xlarge --instance-count 1 --bid-price $bidprice --instance-group core --instance-type c3.2xlarge --instance-count $instancecount --enable-debugging --bid-price $bidprice --bootstrap-action s3://elasticmapreduce/bootstrap-actions/add-swap --args 2048 --bootstrap-action s3://elasticmapreduce/bootstrap-actions/configure-hadoop --args "--site-config-file,s3://reddconfig/bootstrap-actions/config_new.xml,-s,mapred.tasktracker.map.tasks.maximum=$mappers,-s,mapred.tasktracker.reduce.tasks.maximum=$reducers,-s,mapred.reduce.tasks=$((10*$instancecount))" --bootstrap-action s3://reddconfig/bootstrap-actions/forma_bootstrap.sh
```

## Logging into the cluster

Logging into the cluster is easy - just use SSH with proper credentials. But to save you some hassle, you can add this to your `.bashrc` or `.bash_profile` file:

```shell
export ec2_creds="/Users/robin/.ssh/id_rsa-forma-keypair"
function  emr() { ssh -i $ec2_creds hadoop@$@; }
```

Then find out what the DNS address is for your instance:

```shell
$ elastic-mapreduce --list --active
# you'll see something like this:
Waiting      Dev
  j-3GJ4FRRNKGY97     COMPLETED      ec2-67-202-3-73.compute-1.amazonaws.com
```

Grab that DNS address and log in:

```shell
$ emr ec2-67-202-3-73.compute-1.amazonaws.com
```

Then, from the master node, you need to get the FORMA code and create an uberjar. There are a few aliases created in the `forma_bootstrap.sh` file in our `reddconfig` s3 bucket. A lot of other stuff happens there too, so if you're curious go have a read.

```shell
$ gc # alias for git clone https://github.com/wri/forma-clj.git
$ li # install leiningen - manages dependencies, compiles code, etc.
cd forma-clj
uj # alias for "lein do deps, compile :all, uberjar"
```

Now you need to get the start and end dates of the MODIS data. You are looking for the dates straddling the end/beginning of the month since the end of the month won't yet have rain data. For example, if when generating the data you see,

```bash
Getting HDF file list for http://e4ftl01.cr.usgs.gov/MOLT/MOD13A1.005/2015.03.22
Getting HDF file list for http://e4ftl01.cr.usgs.gov/MOLT/MOD13A1.005/2015.04.07
Getting HDF file list for http://e4ftl01.cr.usgs.gov/MOLT/MOD13A1.005/2015.04.23
Getting HDF file list for http://e4ftl01.cr.usgs.gov/MOLT/MOD13A1.005/2015.05.09
Getting HDF file list for http://e4ftl01.cr.usgs.gov/MOLT/MOD13A1.005/2015.05.25
```

the dates are 4/23-5/09.


Once you're ready to start processing, set the start and end dates you want to process, then hit go!

```
start="2015-02-18"
end="2015-03-06"
today="2015-09-01"
cd forma-clj
hadoop jar target/uberforma.jar forma.hadoop.jobs.update.RunUpdates $start $end $today
```

Then run the following to send out emails:

```
sh ./dev/run-updates.sh $today $end
```

Intermediate (checkpoints, in case something breaks halfway through) and final data will show up in an s3 folder like this:

`s3://pailbucket/output/run-2015-04-11/`

#### Postprocessing after first step

N.B. The first step is "[Preprocessing MODIS data](https://github.com/wri/forma-clj/blob/master/dev/run-updates.sh#L61)". That loads all of the new MODIS data into our Pail for later processing. You don't want to process the same data twice because it will give you longer time series than you expect, and later steps will fail when they notice the inconsistency.

So, all you have to do is move the processed MODIS data from the `MOD13A1` directory in `formastaging` bucket to the same directory in `modisfiles`. The easiest way to do this is via the [AWS S3 Console](https://console.aws.amazon.com/s3/home?region=us-east-1). Just select the date directories in `s3://formastaging/MOD13A1/` then do cut/paste into `s3://modisfiles/MOD13A1`, and leave the browser window open until it completes. The copy/paste commands are part of the console UI - you'll see 'em.

You could also use haddop's [distributed copy](https://hadoop.apache.org/docs/r1.2.1/distcp2.html) tool `distcp`, but I never got the paths working quite right. It's a trial/error kinda thing the first time.

## Real postprocessing

Now that you have a lot of data sitting on s3, you need to prep it for use in the GFW API and the GFW website. This means turning a bunch of text data into a table on CartoDB.

From the micro instance mentioned at the beginning, run these commands:

#### Process data into table for GFW visualization

```shell
$ rundate="2015-04-11"
$ enddate="2015-03-06"
$ startdate="2005-12-19"  # beginning of time for our purposes

$ # prep data for data cube queries - drives FORMA vis on GFW site
$ sh prep_datacube_table.sh $rundate
```
Add to cartodb:
http://forvizz.s3.amazonaws.com/gfw2_forma_latest.zip

Then run this:

```shell
$ # process table gfw2_forma_latest - builds indexes, optimizes a few things, etc.
$ python forma_update_queries.py datacube_queries.txt
```

#### Prep data for GFW API and download file

```shell
$ sh prep_download_file.sh $rundate $startdate $enddate
```

Add this to cartodb:
http://forma.s3.amazonaws.com/1.0/forma_all.zip

Rename table from something like forma_1_0_2005_12_19_2015_02_02 to forma_api_new

Then run more SQL commands to optimize the table:

```shell
python forma_update_queries.py api_queries.txt
```

#### Renaming production tables

Now you’re ready to swap the production tables!

For the visualization:

0. Set gfw2_forma_latest privacy to link (only people with link can view)
1. Rename gfw2_forma -> gfw2_forma_201Y_MM e.g. gfw2_forma_2015_01
2. Rename gfw2_forma_latest -> gfw2_forma

For the API:

0. set forma_api_new privacy to link (only people with link can view)
1. Rename forma_api -> forma_api_201Y_MM e.g. forma_api_2015_01
2. Rename forma_api_new -> forma_api

You’re almost done! To ensure that the new data shows up on the GFW site, be sure to update the `maxdate` field in the layerspec table. Set the value for `maxdate` to the end of the month you’re updating - like this:

```sql
UPDATE layerspec SET maxdate='2015-02-28' WHERE table_name = 'gfw2_forma'
```

Or you can do it by hand by editing the table in CartoDB.

Then go check out the GFW website and admire your handiwork, preferably while drinking a beer.