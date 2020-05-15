Welcome to the from_d wiki!
### Step 1: Compile Python
`tar -zxvf Python-2.7.9.tgz`

`cd Python-2.7.9`

`./configue --prefix=/home/hangeyang/tmp/python2.7.9`

`make && make install`

### Step 2: Install specified packages
`pip install -t /home/hangeyang/tmp/python2.7.9/lib/python2.7/site-packages xxx`

### Step 3: Package
`cd python2.7.9`
`tar -zcf python2.7.9.tgz *`

### Step 4: Upload the package to HDFS
`hadoop fs -put python2.7.9.tgz /xxx/xx/x/env/`