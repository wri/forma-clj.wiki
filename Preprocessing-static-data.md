Of the various static datasets we use (VCF, ecoregions, GADM, Hansen, borders and GADM v.2), some start out as images (Hansen and VCF), while others start out as polygon datasets (GADM 1 & 2, ecoregions, and borders). Before any of the following steps, polygons must be converted to raster format.

### Environment

```shell
# install gdal 1.9.2
sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable
sudo apt-get update
sudo apt-get install gdal-bin

# install s3cmd
sudo apt-get install s3cmd
s3cmd --configure

# install unzip
sudo apt-get install unzip

# change permissions for /mnt
sudo chown ubuntu /mnt
```

### On a single instance, convert image to ascii grid and add line numbers

Make sure you have plenty of storage available - at least 20 gb.

```shell
dataset="gadm2"
nodata_in=2147483647
nodata_out=-9999

# get the file and unzip
s3cmd get "s3://forma_test/data/$dataset/$dataset.zip
unzip $dataset.zip # takes 5-6 minutes

# clean up the tif as necessary, convert to ascii
# this may not be necessary

# this is specific to the gdal v.2 dataset
gdalwarp -ot Int32 -of VRT -srcnodata $nodata_in -dstnodata $nodata_out $dataset.tif $dataset.vrt

# convert tif or vrt to ascii grid
gdal_translate -of AAIgrid $dataset.vrt $dataset.asc


# prepare for processing - strip out header, add line numbers, and replace tabs with spaces
suffix="_lines.txt"
fname="$dataset$suffix"
tail -n +7 $dataset.asc | nl -v 0 -w 1 | tr "\t" " " > $fname

gzip $fname
s3cmd put $fname.gz s3://forma_test/data/gadm2/
```

### On a cluster, process lines into datachunks and add to pail

This takes an hour or so with 5 high-memory instances

```shell
dataset="gadm2"
suffix="_lines.txt"
fname="$dataset$suffix" # e.g. gadm2_lines.txt

# dl and decompress lines
cd /mnt/; s3cmd get s3://forma_test/data/$dataset/$fname.gz
gunzip $fname.gz

# preprocess into pail
hadoop fs -copyFromLocal $fname /
hadoop jar ~/forma-clj/target/forma-0.2.0-SNAPSHOT-standalone.jar forma.hadoop.jobs.preprocess.PreprocessStatic $dataset /$fname s3n://pailbucket/all-static 500 :all

# explode datachunks into individual pixels
hadoop jar ~/forma-clj/target/forma-0.2.0-SNAPSHOT-standalone.jar forma.hadoop.jobs.preprocess.ExplodeStatic $dataset 500 s3n://pailbucket/all-static "s3n://pailbucket/all-static-seq/$dataset"
```