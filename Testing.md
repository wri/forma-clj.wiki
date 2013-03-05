At last count (Dec. 18, 2012), there were some 567 tests in the `forma-clj` project. Great! Now we just need to run them all periodically.

# Local testing

For local testing, make sure you have JBLAS and GDAL configured appropriately, and midje-cascalog installed. Run [`setup.sh`](https://github.com/reddmetrics/forma-clj/blob/develop/dev/setup.sh) if you're using Ubuntu. Once that's done, run `lein midje` from the project directory, then kick back for a few minutes while the tests fly by.

# Cluster

If you've ever had trouble getting the GDAL or JBLAS bindings working correctly, you may want instead to run this on a tiny cluster instead. In that case, the very basic `run-tests.sh` script in `dev/` is for you. Assuming you've got the elastic-mapreduce CLI properly installed, you should be able to run it with a mere 

```shell
./dev/run-tests.sh
```
[This script](https://github.com/reddmetrics/forma-clj/blob/develop/dev/run-tests.sh) will start up an EMR cluster based on the FORMA config, and within 10 minutes or so you'll be able to log in and check the status of the tests. Be sure to shut it down when you're done!

Keep in mind that this script is really barebones. It doesn't check whether there's already a running cluster,  nor does it shut anything down. There are no notifications of test completion or failure, and the use of ssh is probably less than L337.

But, as of Dec. 18, 2012, it works. Treat it gently, and please suggest improvements!