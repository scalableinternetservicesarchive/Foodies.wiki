```
scp -i Foodies.pem ./load_tests/test.xml ec2-user@ec2-...us-west-2.compute.amazonaws.com:~
```
```
ssh -i Foodies.pem ec2-user@ec2-...us-west-2.compute.amazonaws.com
```
```
tsung -f test.xml start
```
```
cd /home/ec2-user/.tsung/log/2015XXXX-XXXX
```
```
tsung_stats.pl
```

