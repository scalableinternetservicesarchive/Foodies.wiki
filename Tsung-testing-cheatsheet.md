* on local machine, copy local test.xml file to remote tsung machine's home directory
```
scp -i Foodies.pem ./load_tests/test.xml ec2-user@ec2-...us-west-2.compute.amazonaws.com:~
```
* in another terminal tab, connect to remove tsung machine
```
ssh -i Foodies.pem ec2-user@ec2-...us-west-2.compute.amazonaws.com
```
* on tsung machine, at home directory, start load testing using test.xml
```
tsung -f test.xml start
```
* on tsung machine, after load testing is done, cd into corresponding log directory
```
cd /home/ec2-user/.tsung/log/2015XXXX-XXXX
```
* on tsung machine, generate load testing report inside corresponding log directory
```
tsung_stats.pl
```
* on local machine, if you are interested in inspecting the log on local machine, you could copy the log files over
```
scp -r -i Foodies.pem ec2-user@ec2-...us-west-2.compute.amazonaws.com:/home/ec2-user/.tsung/log/2015XXXX-XXXX ./tmp/tsung_logs/.
```
