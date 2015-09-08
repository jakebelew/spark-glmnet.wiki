[Building Spark](http://spark.apache.org/docs/latest/building-spark.html)

### 1. Clone Spark

    git clone git@github.com:apache/spark.git

### 2. Setting up Maven’s Memory Usage

    export MAVEN_OPTS="-Xmx2g -XX:MaxPermSize=512M -XX:ReservedCodeCacheSize=512m"

### 3A. Building with build/mvn (works)

    build/mvn --force -Pyarn -Phadoop-2.4 -Dhadoop.version=2.4.0 -DskipTests clean package

### 3B. Building a Runnable Distribution (fails)

    ./make-distribution.sh --name custom-spark --tgz -Phadoop-2.4 -Pyarn
