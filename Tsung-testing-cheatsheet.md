1. create a stack for app on ec2
  - template for regular testing: https://scalableinternetservices.s3.amazonaws.com/SinglePassenger.json
  - AppInstance: select one
  - branch: specify branch if testing feature branch, default is master
  - stack name: could be something like Foodies-app-1
2. create a stack for tsung on ec2
  - template: https://scalableinternetservices.s3.amazonaws.com/Tsung.json
  - AppInstance: do not use t1.micro
  - stack name: could be something like Foodies-tsung-1
3. on local machine, edit test.xml file for load testing
  - remember to specify the correct app server url
4. on local machine, copy local test.xml file to remote tsung machine's home directory (assuming Foodies.pem is under application root)

   ```
   scp -i Foodies.pem ./load_tests/test.xml ec2-user@ec2-...us-west-2.compute.amazonaws.com:~
   ```
5. in another terminal tab, connect to remote tsung machine

   ```
   ssh -i Foodies.pem ec2-user@ec2-...us-west-2.compute.amazonaws.com
   ```
6. on tsung machine, go to home directory (already at home directory after ssh)

   ```
   cd ~
   ```
7. on tsung machine, at home directory, start load testing using test.xml

   ```
   tsung -f test.xml start
   ```
8. on tsung machine, after load testing is done, cd into corresponding log directory

   ```
   cd /home/ec2-user/.tsung/log/2015XXXX-XXXX
   ```
9. on tsung machine, generate load testing report inside corresponding log directory

   ```
   tsung_stats.pl
   ```
10. see the tsung load testing graph report in browser
  - go to ec2-...us-west-2.compute.amazonaws.com (tsung machine)
  - select the corresponding folder 2015XXXX-XXXX
  - check graph.html, pay attention to the following graph

      | Graph                                  | It is BAD if the following is true :-1:                           |
      | :------------------------------------- | :---------------------------------------------------------------- |
      | Response Time - Transactions and Pages | Transaction duration > 2000 ms                                    |
      | Throughput - New Users                 | users_count and finish_users_count lines are not at the same pace |
      | HTTP return code Status (rate)         | a lot of 4XX, 5XX return codes                                    |
11. on local machine, if you are interested in inspecting the log on local machine, you could copy the log files over

   ```
   scp -r -i Foodies.pem ec2-user@ec2-...us-west-2.compute.amazonaws.com:/home/ec2-user/.tsung/log/2015XXXX-XXXX ./tmp/tsung_logs/.
   ```
12. on local machine, see tsung log files
  - check ./tmp/tsung_logs/2015XXXX-XXXX
13. doing another load test?
  - start over from step 6