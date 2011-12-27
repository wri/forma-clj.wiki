## Compiling GDAL

`forma-clj` requires GDAL 1.8.0's native java bindings. These can be a bit of a pain to acquire, and must be built for the system you plan on using.


## POM.xml

Add the following to `pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd" xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <modelVersion>4.0.0</modelVersion>
  <groupId>forma</groupId>
  <artifactId>gdal</artifactId>
  <version>1.8.0</version>
  <name>gdal</name>
</project>
```

Then run

    scp pom.xml gdal.jar clojars@clojars.org:
