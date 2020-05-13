Welcome to the from_d wiki!
### Compile Python
`tar -zxvf Python-2.7.9.tgz
cd Python-2.7.9
./configue --prefix=/home/hangeyang/tmp/python2.7.9
make && make install
`
### Install specified packages
`pip install -t /home/hangeyang/tmp/python2.7.9/lib/python2.7/site-packages xxx`

### Package
`cd python2.7.9
tar -zcf python2.7.9.tgz *'

### Upload to HDFS
`hadoop fs -put python2.7.9.tgz /xxx/xx/x/env/