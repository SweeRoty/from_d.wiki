## Specific Python Environment for Spark

### Step 1: Compile Python
`tar -zxvf Python-2.7.9.tgz`

`cd Python-2.7.9`

`./configue --prefix=/home/hangeyang/tmp/python2.7.9 --enable-unicode=ucs4 --with-libs=/usr/lib64/`

`make && make install`

### Step 2: Install specified packages
`pip install -t /home/hangeyang/tmp/python2.7.9/lib/python2.7/site-packages xxx`

### Step 3: Package
`cd /home/hangeyang/tmp/python2.7.9`

`tar -zcf python2.7.9.tgz *`

### Step 4: Upload the package to HDFS
`hadoop fs -put python2.7.9.tgz /xxx/xx/x/env/`

### Step 5: Client mode
(1) conf/spark-defaults.conf

`spark.yarn.dist.archives hdfs://xxx/xx/x/env/python2.7.9.tgz#python2.7.9`

(2) conf/spark-env.sh **or** use spark-submit --conf
* for driver
`export PYSPARK_DRIVER_PYTHON=/home/hangeyang/tmp/python2.7.9/bin/python`

* for executor
`export PYSPARK_PYTHON=./python2.7.9/bin/python`

### Step 6: Cluster mode
conf/spark-defaults.conf

`spark.yarn.dist.archives hdfs://xxx/xx/x/env/python2.7.9.tgz#python`

`spark.yarn.appMasterEnv.PYSPARK_PYTHON=./python2.7.9/bin/python`
