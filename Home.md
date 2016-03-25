# Welcome to the telehealth wiki!

This is web application project built on Django, Grafana, and ElasticSearch to continuously visualize real-time biomedical data from biosensors in the web browser.

Kernel information: t1.micro Amazon Linux AMI server

> https://aws.amazon.com/amazon-linux-ami/2015.09-release-notes/

## Development log March 25, 2016

Installed MongoDB 3.2.4.1

> https://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/

Current disk capacity at 28%

Installed dependencies for Nodejs

     sudo yum install openssl-devel

Current disk capacity at 32%

Installed Nodejs and NPM

     sudo yum install nodejs npm --enablerepo=epel

Current disk capacity at 33%

Installed cube

     sudo npm install cube

Error encountered development source for websocker-server down
> 397 error Error: No dist in websocket-server package

Solution to error discussed here

> http://stackoverflow.com/questions/33687334/npm-install-cube-error-no-dist-in-websocket-server-package
*  cd node_modules/
*  git clone https://github.com/miksago/node-websocket-server
*  mv node-websocket-server websocket-server
*  cd ..
*  npm install cube

Install successful!

> [websocket v1.0.8] Native extension compilation successful!
Current disk capacity at 33%

Encountered error with depreciated web-socket package dependency required by Cube
No further development on the package since 2013.

Switched to InfluxDB (momentarily!)

<s> wget https://s3.amazonaws.com/influxdb/influxdb-0.11.0-1.x86_64.rpm </s>
<s> sudo yum localinstall influxdb-0.11.0-1.x86_64.rpm </s>

Switched to elasticsearch

Due to some further reading on the subject of real-time data analysis and based on what CERN's performance benchmarking recommends, I uninstalled InfluxDB then switched to elasticsearch for scalability.

Current disk capacity at 36%

Elasticsearch also requires Java version 1.8.0 and the current Linux AMI has Java 1.7.0_72 by default.

So we uninstall Java 1.7.0 and install Java 1.8.0 instead 

     sudo yum remove java-1.7.0-openjdk
     sudo yum install java-1.8.0
    
Installed Grafana for dashboard visualization for time series data and configured to use ElasticSearch as a its datasource