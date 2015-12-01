```pre
Cloud-init v. 0.7.2 running 'init-local' at Tue, 01 Dec 2015 00:15:42 +0000. Up 14.81 seconds.
Cloud-init v. 0.7.2 running 'init' at Tue, 01 Dec 2015 00:15:42 +0000. Up 15.61 seconds.
ci-info: +++++++++++++++++++++++Net device info+++++++++++++++++++++++
ci-info:  Device   Up     Address         Mask          Hw-Address    
ci-info:    lo    True   127.0.0.1     255.0.0.0            .         
ci-info:   eth0   True  172.31.46.5  255.255.240.0  02:67:a7:9a:ca:21 
ci-info: +++++++++++++++++++++++++++++++Route info+++++++++++++++++++++++++++++++
ci-info:  Route    Destination      Gateway        Genmask      Interface  Flags 
ci-info:    0        0.0.0.0      172.31.32.1      0.0.0.0         eth0      UG  
ci-info:    1    169.254.169.254    0.0.0.0    255.255.255.255     eth0      UH  
ci-info:    2      172.31.32.0      0.0.0.0     255.255.240.0      eth0      U   
Dec 01 00:15:43 cloud-init[1309]: cc_write_files.py[WARNING]: Undecodable permissions None, assuming 420
Dec 01 00:15:43 cloud-init[1309]: cc_write_files.py[WARNING]: Undecodable permissions None, assuming 420
Cloud-init v. 0.7.2 running 'modules:config' at Tue, 01 Dec 2015 00:15:44 +0000. Up 17.73 seconds.
Generating public/private rsa key pair.
Your identification has been saved in /etc/ssh/ssh_host_rsa_key.
Your public key has been saved in /etc/ssh/ssh_host_rsa_key.pub.
The key fingerprint is:
0b:db:0f:10:58:26:73:ce:62:97:70:8b:81:76:44:10 root@ip-172-31-46-5
The key's randomart image is:
+--[ RSA 2048]----+
|  E*B =          |
|  o .# o         |
| . .= B          |
|   . o .         |
|      o S        |
|       = .       |
|      . +        |
|         o       |
|          .      |
+-----------------+
Generating public/private dsa key pair.
Your identification has been saved in /etc/ssh/ssh_host_dsa_key.
Your public key has been saved in /etc/ssh/ssh_host_dsa_key.pub.
The key fingerprint is:
81:e5:5b:6e:91:12:bd:1f:e0:f6:cd:12:e4:06:da:1a root@ip-172-31-46-5
The key's randomart image is:
+--[ DSA 1024]----+
|        o.       |
|       + .+..    |
|      . +++*     |
|        E*=.=    |
|        S+o+ =   |
|        ..  + o  |
|             .   |
|                 |
|                 |
+-----------------+
Generating public/private ecdsa key pair.
Your identification has been saved in /etc/ssh/ssh_host_ecdsa_key.
Your public key has been saved in /etc/ssh/ssh_host_ecdsa_key.pub.
The key fingerprint is:
4b:fa:3b:1d:05:1a:2b:b6:f6:b4:53:cf:e2:4d:4a:e8 root@ip-172-31-46-5
The key's randomart image is:
+--[ECDSA  256]---+
|                 |
|        . .      |
|         + .     |
|      o o   .    |
|     . oS  .     |
|      oo.oo      |
|     ..oo+.+.    |
|       o=.o+o    |
|        E=o..    |
+-----------------+
Loaded plugins: priorities, update-motd, upgrade-helper
Metadata Cache Created
Loaded plugins: priorities, update-motd, upgrade-helper
20 package(s) needed (+0 related) for security, out of 195 available
Resolving Dependencies
--> Running transaction check
---> Package bind-libs.x86_64 32:9.8.2-0.23.rc1.32.amzn1 will be updated
---> Package bind-libs.x86_64 32:9.8.2-0.30.rc1.39.amzn1 will be an update
---> Package bind-utils.x86_64 32:9.8.2-0.23.rc1.32.amzn1 will be updated
---> Package bind-utils.x86_64 32:9.8.2-0.30.rc1.39.amzn1 will be an update
---> Package freetype.x86_64 0:2.3.11-14.13.amzn1 will be updated
---> Package freetype.x86_64 0:2.3.11-15.14.amzn1 will be an update
---> Package glibc.x86_64 0:2.17-55.87.amzn1 will be updated
---> Package glibc.x86_64 0:2.17-78.161.amzn1 will be an update
--> Processing Dependency: nss-softokn-freebl(x86-64) >= 3.16.2.3 for package: glibc-2.17-78.161.amzn1.x86_64
---> Package glibc-common.x86_64 0:2.17-55.87.amzn1 will be updated
---> Package glibc-common.x86_64 0:2.17-78.161.amzn1 will be an update
---> Package java-1.7.0-openjdk.x86_64 1:1.7.0.65-2.5.1.2.45.amzn1 will be updated
---> Package java-1.7.0-openjdk.x86_64 1:1.7.0.91-2.6.2.2.63.amzn1 will be an update
---> Package libXfont.x86_64 0:1.4.5-3.9.amzn1 will be updated
---> Package libXfont.x86_64 0:1.4.5-5.12.amzn1 will be an update
---> Package libuser.x86_64 0:0.56.13-5.12.amzn1 will be updated
---> Package libuser.x86_64 0:0.60-7.23.amzn1 will be an update
---> Package nspr.x86_64 0:4.10.6-1.28.amzn1 will be updated
---> Package nspr.x86_64 0:4.10.8-2.35.amzn1 will be an update
---> Package nss.x86_64 0:3.16.2-7.49.amzn1 will be updated
---> Package nss.x86_64 0:3.19.1-7.74.amzn1 will be an update
--> Processing Dependency: nss-softokn(x86-64) >= 3.16.2.3-11 for package: nss-3.19.1-7.74.amzn1.x86_64
---> Package nss-sysinit.x86_64 0:3.16.2-7.49.amzn1 will be updated
---> Package nss-sysinit.x86_64 0:3.19.1-7.74.amzn1 will be an update
---> Package nss-tools.x86_64 0:3.16.2-7.49.amzn1 will be updated
---> Package nss-tools.x86_64 0:3.19.1-7.74.amzn1 will be an update
---> Package nss-util.x86_64 0:3.16.2-2.4.amzn1 will be updated
---> Package nss-util.x86_64 0:3.19.1-4.47.amzn1 will be an update
---> Package ntp.x86_64 0:4.2.6p5-2.21.amzn1 will be updated
---> Package ntp.x86_64 0:4.2.6p5-34.27.amzn1 will be an update
--> Processing Dependency: libopts.so.25()(64bit) for package: ntp-4.2.6p5-34.27.amzn1.x86_64
---> Package ntpdate.x86_64 0:4.2.6p5-2.21.amzn1 will be updated
---> Package ntpdate.x86_64 0:4.2.6p5-34.27.amzn1 will be an update
---> Package openldap.x86_64 0:2.4.23-34.23.amzn1 will be updated
---> Package openldap.x86_64 0:2.4.23-34.25.amzn1 will be an update
---> Package openssl.x86_64 1:1.0.1i-1.78.amzn1 will be updated
---> Package openssl.x86_64 1:1.0.1k-10.87.amzn1 will be an update
---> Package rpm.x86_64 0:4.11.2-2.56.amzn1 will be updated
--> Processing Dependency: rpm = 4.11.2-2.56.amzn1 for package: rpm-python-4.11.2-2.56.amzn1.x86_64
---> Package rpm.x86_64 0:4.11.2-2.73.amzn1 will be an update
---> Package rpm-build-libs.x86_64 0:4.11.2-2.56.amzn1 will be updated
---> Package rpm-build-libs.x86_64 0:4.11.2-2.73.amzn1 will be an update
---> Package rpm-libs.x86_64 0:4.11.2-2.56.amzn1 will be updated
---> Package rpm-libs.x86_64 0:4.11.2-2.73.amzn1 will be an update
--> Running transaction check
---> Package autogen-libopts.x86_64 0:5.18-5.8.amzn1 will be installed
---> Package nss-softokn.x86_64 0:3.16.2-2.2.amzn1 will be updated
---> Package nss-softokn.x86_64 0:3.16.2.3-13.37.amzn1 will be an update
---> Package nss-softokn-freebl.x86_64 0:3.16.2-2.2.amzn1 will be updated
---> Package nss-softokn-freebl.x86_64 0:3.16.2.3-13.37.amzn1 will be an update
---> Package rpm-python.x86_64 0:4.11.2-2.56.amzn1 will be obsoleted
---> Package rpm-python26.x86_64 0:4.11.2-2.73.amzn1 will be obsoleting
--> Processing Dependency: python26(dist-packages) for package: rpm-python26-4.11.2-2.73.amzn1.x86_64
---> Package yum-python26.noarch 0:3.4.3-137.65.amzn1 will be obsoleting
--> Processing Dependency: yum = 3.4.3-137.65.amzn1 for package: yum-python26-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: yum-metadata-parser(python26) >= 1.1.0 for package: yum-python26-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python26-urlgrabber >= 3.9.0-8 for package: yum-python26-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python26-pyxattr for package: yum-python26-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python26-pyliblzma for package: yum-python26-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python26-iniparse for package: yum-python26-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python26-pygpgme for package: yum-python26-3.4.3-137.65.amzn1.noarch
--> Running transaction check
---> Package pygpgme.x86_64 0:0.1-18.20090824bzr68.8.amzn1 will be obsoleted
---> Package pyliblzma.x86_64 0:0.5.3-11.4.amzn1 will be obsoleted
---> Package python.noarch 1:2.6-2.26.amzn1 will be obsoleted
---> Package python-iniparse.noarch 0:0.3.1-2.1.7.amzn1 will be obsoleted
---> Package python-urlgrabber.noarch 0:3.9.1-9.10.amzn1 will be obsoleted
---> Package python26.x86_64 0:2.6.9-1.55.amzn1 will be updated
--> Processing Dependency: python26 = 2.6.9-1.55.amzn1 for package: python26-libs-2.6.9-1.55.amzn1.x86_64
---> Package python26.x86_64 0:2.6.9-1.80.amzn1 will be obsoleting
--> Processing Dependency: expat >= 2.1.0 for package: python26-2.6.9-1.80.amzn1.x86_64
--> Processing Dependency: alternatives(force) for package: python26-2.6.9-1.80.amzn1.x86_64
---> Package python26-iniparse.noarch 0:0.3.1-2.1.9.amzn1 will be obsoleting
---> Package python26-pygpgme.x86_64 0:0.3-9.12.amzn1 will be obsoleting
---> Package python26-pyliblzma.x86_64 0:0.5.3-11.6.amzn1 will be obsoleting
---> Package python26-pyxattr.x86_64 0:0.5.0-1.6.amzn1 will be obsoleting
---> Package python26-urlgrabber.noarch 0:3.9.1-9.13.amzn1 will be obsoleting
--> Processing Dependency: python26-pycurl for package: python26-urlgrabber-3.9.1-9.13.amzn1.noarch
---> Package pyxattr.x86_64 0:0.5.0-1.4.amzn1 will be obsoleted
---> Package yum.noarch 0:3.4.3-137.51.amzn1 will be updated
---> Package yum.noarch 0:3.4.3-137.65.amzn1 will be an update
--> Processing Dependency: python(abi) = 2.7 for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: rpm-python27 > 4.11.2-2.63.amzn1 for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python27-urlgrabber >= 3.9.0-8 for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: yum-metadata-parser(python27) >= 1.1.0 for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python27-iniparse for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python27-pyxattr for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: /usr/bin/python2.7 for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python27-pygpgme for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python27-pyliblzma for package: yum-3.4.3-137.65.amzn1.noarch
--> Processing Dependency: python27(dist-packages) for package: yum-3.4.3-137.65.amzn1.noarch
---> Package yum-metadata-parser-python26.x86_64 0:1.1.4-8.12.amzn1 will be installed
--> Running transaction check
---> Package chkconfig.x86_64 0:1.3.49.3-2.11.amzn1 will be updated
--> Processing Dependency: chkconfig = 1.3.49.3-2.11.amzn1 for package: ntsysv-1.3.49.3-2.11.amzn1.x86_64
---> Package chkconfig.x86_64 0:1.3.49.3-2.14.amzn1 will be an update
---> Package expat.x86_64 0:2.0.1-11.9.amzn1 will be updated
---> Package expat.x86_64 0:2.1.0-8.18.amzn1 will be an update
---> Package python-pycurl.x86_64 0:7.19.0-17.9.amzn1 will be obsoleted
---> Package python26-libs.x86_64 0:2.6.9-1.55.amzn1 will be updated
---> Package python26-libs.x86_64 0:2.6.9-1.80.amzn1 will be an update
---> Package python26-pycurl.x86_64 0:7.19.0-17.12.amzn1 will be obsoleting
--> Processing Dependency: libcurl >= 7.40.0 for package: python26-pycurl-7.19.0-17.12.amzn1.x86_64
---> Package python27.x86_64 0:2.7.10-4.119.amzn1 will be installed
--> Processing Dependency: python27-libs(x86-64) = 2.7.10-4.119.amzn1 for package: python27-2.7.10-4.119.amzn1.x86_64
--> Processing Dependency: libpython2.7.so.1.0()(64bit) for package: python27-2.7.10-4.119.amzn1.x86_64
---> Package python27-iniparse.noarch 0:0.3.1-2.1.9.amzn1 will be installed
---> Package python27-pygpgme.x86_64 0:0.3-9.12.amzn1 will be installed
---> Package python27-pyliblzma.x86_64 0:0.5.3-11.6.amzn1 will be installed
---> Package python27-pyxattr.x86_64 0:0.5.0-1.6.amzn1 will be installed
---> Package python27-urlgrabber.noarch 0:3.9.1-9.13.amzn1 will be installed
--> Processing Dependency: python27-pycurl for package: python27-urlgrabber-3.9.1-9.13.amzn1.noarch
---> Package rpm-python27.x86_64 0:4.11.2-2.73.amzn1 will be installed
---> Package yum-metadata-parser.x86_64 0:1.1.4-8.8.amzn1 will be updated
---> Package yum-metadata-parser.x86_64 0:1.1.4-8.12.amzn1 will be an update
--> Running transaction check
---> Package libcurl.x86_64 0:7.38.0-1.48.amzn1 will be updated
--> Processing Dependency: libcurl(x86-64) = 7.38.0-1.48.amzn1 for package: curl-7.38.0-1.48.amzn1.x86_64
---> Package libcurl.x86_64 0:7.40.0-3.52.amzn1 will be an update
---> Package ntsysv.x86_64 0:1.3.49.3-2.11.amzn1 will be updated
---> Package ntsysv.x86_64 0:1.3.49.3-2.14.amzn1 will be an update
---> Package python27-libs.x86_64 0:2.7.10-4.119.amzn1 will be installed
---> Package python27-pycurl.x86_64 0:7.19.0-17.12.amzn1 will be installed
--> Running transaction check
---> Package curl.x86_64 0:7.38.0-1.48.amzn1 will be updated
---> Package curl.x86_64 0:7.40.0-3.52.amzn1 will be an update
--> Processing Conflict: yum-3.4.3-137.65.amzn1.noarch conflicts yum-plugin-priorities <= 1.1.31-18.17.amzn1
--> Restarting Dependency Resolution with new changes.
--> Running transaction check
---> Package yum-plugin-priorities.noarch 0:1.1.31-18.17.amzn1 will be updated
---> Package yum-plugin-priorities.noarch 0:1.1.31-29.26.amzn1 will be an update
--> Processing Conflict: yum-3.4.3-137.65.amzn1.noarch conflicts yum-utils <= 1.1.31-18.17.amzn1
--> Restarting Dependency Resolution with new changes.
--> Running transaction check
---> Package yum-utils.noarch 0:1.1.31-18.17.amzn1 will be updated
---> Package yum-utils.noarch 0:1.1.31-29.26.amzn1 will be an update
--> Processing Dependency: libxml2-python27 for package: yum-utils-1.1.31-29.26.amzn1.noarch
--> Processing Dependency: python27-kitchen for package: yum-utils-1.1.31-29.26.amzn1.noarch
--> Running transaction check
---> Package libxml2-python27.x86_64 0:2.9.1-3.1.35.amzn1 will be installed
--> Processing Dependency: libxml2 = 2.9.1-3.1.35.amzn1 for package: libxml2-python27-2.9.1-3.1.35.amzn1.x86_64
---> Package python27-kitchen.noarch 0:1.1.1-5.6.amzn1 will be installed
--> Processing Dependency: python27-chardet for package: python27-kitchen-1.1.1-5.6.amzn1.noarch
--> Running transaction check
---> Package libxml2.x86_64 0:2.9.1-1.1.31.amzn1 will be updated
---> Package libxml2.x86_64 0:2.9.1-3.1.35.amzn1 will be an update
---> Package python27-chardet.noarch 0:2.0.1-7.7.amzn1 will be installed
--> Processing Conflict: yum-3.4.3-137.65.amzn1.noarch conflicts yum-plugin-upgrade-helper <= 1.1.31-18.17.amzn1
--> Restarting Dependency Resolution with new changes.
--> Running transaction check
---> Package yum-plugin-upgrade-helper.noarch 0:1.1.31-18.17.amzn1 will be updated
---> Package yum-plugin-upgrade-helper.noarch 0:1.1.31-29.26.amzn1 will be an update
--> Processing Conflict: python26-2.6.9-1.80.amzn1.x86_64 conflicts aws-cfn-bootstrap <= 1.4-5.amzn1
--> Restarting Dependency Resolution with new changes.
--> Running transaction check
---> Package aws-cfn-bootstrap.noarch 0:1.4-2.amzn1 will be updated
---> Package aws-cfn-bootstrap.noarch 0:1.4-10.5.amzn1 will be an update
--> Processing Dependency: python27-setuptools for package: aws-cfn-bootstrap-1.4-10.5.amzn1.noarch
--> Processing Dependency: python27-daemon for package: aws-cfn-bootstrap-1.4-10.5.amzn1.noarch
--> Processing Dependency: python27-pystache for package: aws-cfn-bootstrap-1.4-10.5.amzn1.noarch
--> Running transaction check
---> Package python27-daemon.noarch 0:1.5.2-1.5.amzn1 will be installed
--> Processing Dependency: python27-lockfile for package: python27-daemon-1.5.2-1.5.amzn1.noarch
---> Package python27-pystache.noarch 0:0.5.3-2.8.amzn1 will be installed
---> Package python27-setuptools.noarch 0:12.2-1.30.amzn1 will be installed
--> Processing Dependency: python27-backports-ssl_match_hostname for package: python27-setuptools-12.2-1.30.amzn1.noarch
--> Running transaction check
---> Package python27-backports-ssl_match_hostname.noarch 0:3.4.0.2-1.12.amzn1 will be installed
--> Processing Dependency: python27-backports for package: python27-backports-ssl_match_hostname-3.4.0.2-1.12.amzn1.noarch
---> Package python27-lockfile.noarch 0:0.8-3.5.amzn1 will be installed
--> Running transaction check
---> Package python27-backports.x86_64 0:1.0-3.14.amzn1 will be installed
--> Processing Conflict: python27-setuptools-12.2-1.30.amzn1.noarch conflicts python-setuptools <= 5.7-1.18.amzn1.noarch
--> Restarting Dependency Resolution with new changes.
--> Running transaction check
---> Package python26-setuptools.noarch 0:5.7-1.18.amzn1 will be updated
---> Package python26-setuptools.noarch 0:12.2-1.30.amzn1 will be an update
--> Processing Conflict: python27-pystache-0.5.3-2.8.amzn1.noarch conflicts pystache <= 0.5.3-2.3.amzn1
--> Restarting Dependency Resolution with new changes.
--> Running transaction check
---> Package pystache.noarch 0:0.5.3-2.3.amzn1 will be obsoleted
---> Package python26-pystache.noarch 0:0.5.3-2.8.amzn1 will be obsoleting
--> Processing Conflict: python26-2.6.9-1.80.amzn1.x86_64 conflicts authconfig <= 6.1.12-13.17.amzn1
--> Restarting Dependency Resolution with new changes.
--> Running transaction check
---> Package authconfig.x86_64 0:6.1.12-13.17.amzn1 will be updated
---> Package authconfig.x86_64 0:6.2.8-9.27.amzn1 will be an update
--> Processing Dependency: policycoreutils for package: authconfig-6.2.8-9.27.amzn1.x86_64
--> Processing Dependency: newt-python27 for package: authconfig-6.2.8-9.27.amzn1.x86_64
--> Running transaction check
---> Package newt-python27.x86_64 0:0.52.11-3.11.amzn1 will be installed
--> Processing Dependency: newt = 0.52.11-3.11.amzn1 for package: newt-python27-0.52.11-3.11.amzn1.x86_64
---> Package policycoreutils.x86_64 0:2.1.12-5.23.amzn1 will be installed
--> Processing Dependency: libselinux-utils >= 2.1.10-1 for package: policycoreutils-2.1.12-5.23.amzn1.x86_64
--> Processing Dependency: libcgroup.so.1(CGROUP_0.32)(64bit) for package: policycoreutils-2.1.12-5.23.amzn1.x86_64
--> Processing Dependency: libcgroup.so.1(CGROUP_0.34)(64bit) for package: policycoreutils-2.1.12-5.23.amzn1.x86_64
--> Processing Dependency: checkpolicy for package: policycoreutils-2.1.12-5.23.amzn1.x86_64
--> Processing Dependency: libsemanage.so.1(LIBSEMANAGE_1.0)(64bit) for package: policycoreutils-2.1.12-5.23.amzn1.x86_64
--> Processing Dependency: libsemanage.so.1()(64bit) for package: policycoreutils-2.1.12-5.23.amzn1.x86_64
--> Processing Dependency: libcgroup.so.1()(64bit) for package: policycoreutils-2.1.12-5.23.amzn1.x86_64
--> Running transaction check
---> Package checkpolicy.x86_64 0:2.1.10-1.9.amzn1 will be installed
---> Package libcgroup.x86_64 0:0.40.rc1-5.11.amzn1 will be installed
---> Package libselinux-utils.x86_64 0:2.1.10-3.22.amzn1 will be installed
--> Processing Dependency: libselinux = 2.1.10-3.22.amzn1 for package: libselinux-utils-2.1.10-3.22.amzn1.x86_64
---> Package libsemanage.x86_64 0:2.1.6-3.13.amzn1 will be installed
--> Processing Dependency: libustr-1.0.so.1(USTR_1.0.1)(64bit) for package: libsemanage-2.1.6-3.13.amzn1.x86_64
--> Processing Dependency: libustr-1.0.so.1(USTR_1.0)(64bit) for package: libsemanage-2.1.6-3.13.amzn1.x86_64
--> Processing Dependency: libustr-1.0.so.1()(64bit) for package: libsemanage-2.1.6-3.13.amzn1.x86_64
---> Package newt.x86_64 0:0.52.11-3.7.amzn1 will be updated
--> Processing Dependency: newt = 0.52.11-3.7.amzn1 for package: newt-python-0.52.11-3.7.amzn1.x86_64
---> Package newt.x86_64 0:0.52.11-3.11.amzn1 will be an update
--> Running transaction check
---> Package libselinux.x86_64 0:2.1.10-3.17.amzn1 will be updated
---> Package libselinux.x86_64 0:2.1.10-3.22.amzn1 will be an update
---> Package newt-python.x86_64 0:0.52.11-3.7.amzn1 will be obsoleted
---> Package newt-python26.x86_64 0:0.52.11-3.11.amzn1 will be obsoleting
---> Package ustr.x86_64 0:1.0.4-9.1.6.amzn1 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package                  Arch   Version                     Repository    Size
================================================================================
Installing:
 newt-python26            x86_64 0.52.11-3.11.amzn1          amzn-main     54 k
     replacing  newt-python.x86_64 0.52.11-3.7.amzn1
 python26                 x86_64 2.6.9-1.80.amzn1            amzn-main    5.7 M
     replacing  python.noarch 1:2.6-2.26.amzn1
 python26-iniparse        noarch 0.3.1-2.1.9.amzn1           amzn-main     39 k
     replacing  python-iniparse.noarch 0.3.1-2.1.7.amzn1
 python26-pycurl          x86_64 7.19.0-17.12.amzn1          amzn-main     85 k
     replacing  python-pycurl.x86_64 7.19.0-17.9.amzn1
 python26-pygpgme         x86_64 0.3-9.12.amzn1              amzn-main     68 k
     replacing  pygpgme.x86_64 0.1-18.20090824bzr68.8.amzn1
 python26-pyliblzma       x86_64 0.5.3-11.6.amzn1            amzn-main     50 k
     replacing  pyliblzma.x86_64 0.5.3-11.4.amzn1
 python26-pystache        noarch 0.5.3-2.8.amzn1             amzn-main    154 k
     replacing  pystache.noarch 0.5.3-2.3.amzn1
 python26-pyxattr         x86_64 0.5.0-1.6.amzn1             amzn-main     25 k
     replacing  pyxattr.x86_64 0.5.0-1.4.amzn1
 python26-urlgrabber      noarch 3.9.1-9.13.amzn1            amzn-main    105 k
     replacing  python-urlgrabber.noarch 3.9.1-9.10.amzn1
 rpm-python26             x86_64 4.11.2-2.73.amzn1           amzn-updates  86 k
     replacing  rpm-python.x86_64 4.11.2-2.56.amzn1
 yum-python26             noarch 3.4.3-137.65.amzn1          amzn-updates 705 k
     replacing  rpm-python.x86_64 4.11.2-2.56.amzn1
Updating:
 authconfig               x86_64 6.2.8-9.27.amzn1            amzn-main    602 k
 aws-cfn-bootstrap        noarch 1.4-10.5.amzn1              amzn-updates 863 k
 bind-libs                x86_64 32:9.8.2-0.30.rc1.39.amzn1  amzn-main    1.0 M
 bind-utils               x86_64 32:9.8.2-0.30.rc1.39.amzn1  amzn-main    264 k
 freetype                 x86_64 2.3.11-15.14.amzn1          amzn-main    398 k
 glibc                    x86_64 2.17-78.161.amzn1           amzn-main    5.7 M
 glibc-common             x86_64 2.17-78.161.amzn1           amzn-main     28 M
 java-1.7.0-openjdk       x86_64 1:1.7.0.91-2.6.2.2.63.amzn1 amzn-updates  32 M
 libXfont                 x86_64 1.4.5-5.12.amzn1            amzn-main    149 k
 libuser                  x86_64 0.60-7.23.amzn1             amzn-main    571 k
 nspr                     x86_64 4.10.8-2.35.amzn1           amzn-updates 133 k
 nss                      x86_64 3.19.1-7.74.amzn1           amzn-updates 947 k
 nss-sysinit              x86_64 3.19.1-7.74.amzn1           amzn-updates  55 k
 nss-tools                x86_64 3.19.1-7.74.amzn1           amzn-updates 856 k
 nss-util                 x86_64 3.19.1-4.47.amzn1           amzn-updates  80 k
 ntp                      x86_64 4.2.6p5-34.27.amzn1         amzn-updates 654 k
 ntpdate                  x86_64 4.2.6p5-34.27.amzn1         amzn-updates  88 k
 openldap                 x86_64 2.4.23-34.25.amzn1          amzn-updates 389 k
 openssl                  x86_64 1:1.0.1k-10.87.amzn1        amzn-main    1.6 M
 python26-setuptools      noarch 12.2-1.30.amzn1             amzn-main    582 k
 rpm                      x86_64 4.11.2-2.73.amzn1           amzn-updates 1.4 M
 rpm-build-libs           x86_64 4.11.2-2.73.amzn1           amzn-updates 110 k
 rpm-libs                 x86_64 4.11.2-2.73.amzn1           amzn-updates 294 k
 yum-plugin-priorities    noarch 1.1.31-29.26.amzn1          amzn-updates  25 k
 yum-plugin-upgrade-helper
                          noarch 1.1.31-29.26.amzn1          amzn-updates  25 k
 yum-utils                noarch 1.1.31-29.26.amzn1          amzn-updates 120 k
Installing for dependencies:
 autogen-libopts          x86_64 5.18-5.8.amzn1              amzn-main     69 k
 checkpolicy              x86_64 2.1.10-1.9.amzn1            amzn-main    456 k
 libcgroup                x86_64 0.40.rc1-5.11.amzn1         amzn-main    146 k
 libselinux-utils         x86_64 2.1.10-3.22.amzn1           amzn-main    119 k
 libsemanage              x86_64 2.1.6-3.13.amzn1            amzn-main    119 k
 libxml2-python27         x86_64 2.9.1-3.1.35.amzn1          amzn-main    329 k
 newt-python27            x86_64 0.52.11-3.11.amzn1          amzn-main     54 k
 policycoreutils          x86_64 2.1.12-5.23.amzn1           amzn-main    623 k
 python27                 x86_64 2.7.10-4.119.amzn1          amzn-main     98 k
 python27-backports       x86_64 1.0-3.14.amzn1              amzn-main    5.0 k
 python27-backports-ssl_match_hostname
                          noarch 3.4.0.2-1.12.amzn1          amzn-main     12 k
 python27-chardet         noarch 2.0.1-7.7.amzn1             amzn-main    377 k
 python27-daemon          noarch 1.5.2-1.5.amzn1             amzn-main     33 k
 python27-iniparse        noarch 0.3.1-2.1.9.amzn1           amzn-main     39 k
 python27-kitchen         noarch 1.1.1-5.6.amzn1             amzn-main    352 k
 python27-libs            x86_64 2.7.10-4.119.amzn1          amzn-main    6.8 M
 python27-lockfile        noarch 0.8-3.5.amzn1               amzn-main     17 k
 python27-pycurl          x86_64 7.19.0-17.12.amzn1          amzn-main     84 k
 python27-pygpgme         x86_64 0.3-9.12.amzn1              amzn-main     68 k
 python27-pyliblzma       x86_64 0.5.3-11.6.amzn1            amzn-main     50 k
 python27-pystache        noarch 0.5.3-2.8.amzn1             amzn-main    154 k
 python27-pyxattr         x86_64 0.5.0-1.6.amzn1             amzn-main     25 k
 python27-setuptools      noarch 12.2-1.30.amzn1             amzn-main    579 k
 python27-urlgrabber      noarch 3.9.1-9.13.amzn1            amzn-main    105 k
 rpm-python27             x86_64 4.11.2-2.73.amzn1           amzn-updates  85 k
 ustr                     x86_64 1.0.4-9.1.6.amzn1           amzn-main     96 k
 yum-metadata-parser-python26
                          x86_64 1.1.4-8.12.amzn1            amzn-main     29 k
Updating for dependencies:
 chkconfig                x86_64 1.3.49.3-2.14.amzn1         amzn-main    180 k
 curl                     x86_64 7.40.0-3.52.amzn1           amzn-main    285 k
 expat                    x86_64 2.1.0-8.18.amzn1            amzn-main     86 k
 libcurl                  x86_64 7.40.0-3.52.amzn1           amzn-main    258 k
 libselinux               x86_64 2.1.10-3.22.amzn1           amzn-main    132 k
 libxml2                  x86_64 2.9.1-3.1.35.amzn1          amzn-main    718 k
 newt                     x86_64 0.52.11-3.11.amzn1          amzn-main    102 k
 nss-softokn              x86_64 3.16.2.3-13.37.amzn1        amzn-main    470 k
 nss-softokn-freebl       x86_64 3.16.2.3-13.37.amzn1        amzn-main    229 k
 ntsysv                   x86_64 1.3.49.3-2.14.amzn1         amzn-main     31 k
 python26-libs            x86_64 2.6.9-1.80.amzn1            amzn-main    692 k
 yum                      noarch 3.4.3-137.65.amzn1          amzn-updates 1.7 M
 yum-metadata-parser      x86_64 1.1.4-8.12.amzn1            amzn-main     29 k

Transaction Summary
================================================================================
Install  11 Packages (+27 Dependent packages)
Upgrade  26 Packages (+13 Dependent packages)

Total download size: 99 M
Downloading packages:
--------------------------------------------------------------------------------
Total                                               19 MB/s |  99 MB  00:05     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Updating   : nss-softokn-freebl-3.16.2.3-13.37.amzn1.x86_64             1/127 
  Updating   : glibc-common-2.17-78.161.amzn1.x86_64                      2/127 
  Updating   : glibc-2.17-78.161.amzn1.x86_64                             3/127 
  Updating   : libselinux-2.1.10-3.22.amzn1.x86_64                        4/127 
  Updating   : chkconfig-1.3.49.3-2.14.amzn1.x86_64                       5/127 
  Updating   : nspr-4.10.8-2.35.amzn1.x86_64                              6/127 
  Updating   : nss-util-3.19.1-4.47.amzn1.x86_64                          7/127 
  Updating   : 1:openssl-1.0.1k-10.87.amzn1.x86_64                        8/127 
  Updating   : newt-0.52.11-3.11.amzn1.x86_64                             9/127 
  Updating   : libxml2-2.9.1-3.1.35.amzn1.x86_64                         10/127 
  Updating   : nss-softokn-3.16.2.3-13.37.amzn1.x86_64                   11/127 
  Updating   : nss-sysinit-3.19.1-7.74.amzn1.x86_64                      12/127 
  Updating   : nss-3.19.1-7.74.amzn1.x86_64                              13/127 
  Updating   : freetype-2.3.11-15.14.amzn1.x86_64                        14/127 
  Updating   : expat-2.1.0-8.18.amzn1.x86_64                             15/127 
  Installing : python26-2.6.9-1.80.amzn1.x86_64                          16/127 
  Updating   : python26-libs-2.6.9-1.80.amzn1.x86_64                     17/127 
  Installing : python27-libs-2.7.10-4.119.amzn1.x86_64                   18/127 
  Installing : python27-2.7.10-4.119.amzn1.x86_64                        19/127 
  Updating   : yum-metadata-parser-1.1.4-8.12.amzn1.x86_64               20/127 
  Installing : yum-metadata-parser-python26-1.1.4-8.12.amzn1.x86_64      21/127 
  Installing : libxml2-python27-2.9.1-3.1.35.amzn1.x86_64                22/127 
  Installing : python27-iniparse-0.3.1-2.1.9.amzn1.noarch                23/127 
  Installing : python27-backports-1.0-3.14.amzn1.x86_64                  24/127 
  Installing : python27-backports-ssl_match_hostname-3.4.0.2-1.12.amz    25/127 
  Installing : python27-setuptools-12.2-1.30.amzn1.noarch                26/127 
  Installing : python27-pyliblzma-0.5.3-11.6.amzn1.x86_64                27/127 
  Installing : python27-chardet-2.0.1-7.7.amzn1.noarch                   28/127 
  Installing : python27-kitchen-1.1.1-5.6.amzn1.noarch                   29/127 
  Installing : python27-pystache-0.5.3-2.8.amzn1.noarch                  30/127 
  Installing : python27-lockfile-0.8-3.5.amzn1.noarch                    31/127 
  Installing : python27-daemon-1.5.2-1.5.amzn1.noarch                    32/127 
  Installing : python27-pygpgme-0.3-9.12.amzn1.x86_64                    33/127 
  Installing : python27-pyxattr-0.5.0-1.6.amzn1.x86_64                   34/127 
  Installing : newt-python27-0.52.11-3.11.amzn1.x86_64                   35/127 
  Installing : python26-pygpgme-0.3-9.12.amzn1.x86_64                    36/127 
  Installing : python26-pyliblzma-0.5.3-11.6.amzn1.x86_64                37/127 
  Installing : python26-pyxattr-0.5.0-1.6.amzn1.x86_64                   38/127 
  Installing : python26-iniparse-0.3.1-2.1.9.amzn1.noarch                39/127 
  Updating   : nss-tools-3.19.1-7.74.amzn1.x86_64                        40/127 
  Updating   : openldap-2.4.23-34.25.amzn1.x86_64                        41/127 
  Updating   : libcurl-7.40.0-3.52.amzn1.x86_64                          42/127 
  Installing : python26-pycurl-7.19.0-17.12.amzn1.x86_64                 43/127 
  Installing : python26-urlgrabber-3.9.1-9.13.amzn1.noarch               44/127 
  Installing : python27-pycurl-7.19.0-17.12.amzn1.x86_64                 45/127 
  Installing : python27-urlgrabber-3.9.1-9.13.amzn1.noarch               46/127 
  Updating   : curl-7.40.0-3.52.amzn1.x86_64                             47/127 
  Updating   : rpm-libs-4.11.2-2.73.amzn1.x86_64                         48/127 
  Updating   : rpm-4.11.2-2.73.amzn1.x86_64                              49/127 
  Updating   : rpm-build-libs-4.11.2-2.73.amzn1.x86_64                   50/127 
  Installing : rpm-python27-4.11.2-2.73.amzn1.x86_64                     51/127 
  Updating   : yum-3.4.3-137.65.amzn1.noarch                             52/127 
  Installing : rpm-python26-4.11.2-2.73.amzn1.x86_64                     53/127 
  Updating   : 32:bind-libs-9.8.2-0.30.rc1.39.amzn1.x86_64               54/127 
  Updating   : ntpdate-4.2.6p5-34.27.amzn1.x86_64                        55/127 
  Installing : libcgroup-0.40.rc1-5.11.amzn1.x86_64                      56/127 
  Installing : libselinux-utils-2.1.10-3.22.amzn1.x86_64                 57/127 
  Installing : autogen-libopts-5.18-5.8.amzn1.x86_64                     58/127 
  Installing : ustr-1.0.4-9.1.6.amzn1.x86_64                             59/127 
  Installing : libsemanage-2.1.6-3.13.amzn1.x86_64                       60/127 
  Installing : checkpolicy-2.1.10-1.9.amzn1.x86_64                       61/127 
  Installing : policycoreutils-2.1.12-5.23.amzn1.x86_64                  62/127 
  Updating   : authconfig-6.2.8-9.27.amzn1.x86_64                        63/127 
  Updating   : ntp-4.2.6p5-34.27.amzn1.x86_64                            64/127 
  Updating   : 32:bind-utils-9.8.2-0.30.rc1.39.amzn1.x86_64              65/127 
  Installing : yum-python26-3.4.3-137.65.amzn1.noarch                    66/127 
  Updating   : yum-utils-1.1.31-29.26.amzn1.noarch                       67/127 
  Updating   : yum-plugin-upgrade-helper-1.1.31-29.26.amzn1.noarch       68/127 
  Updating   : yum-plugin-priorities-1.1.31-29.26.amzn1.noarch           69/127 
  Updating   : libuser-0.60-7.23.amzn1.x86_64                            70/127 
  Updating   : aws-cfn-bootstrap-1.4-10.5.amzn1.noarch                   71/127 
  Installing : newt-python26-0.52.11-3.11.amzn1.x86_64                   72/127 
  Updating   : python26-setuptools-12.2-1.30.amzn1.noarch                73/127 
  Installing : python26-pystache-0.5.3-2.8.amzn1.noarch                  74/127 
  Updating   : libXfont-1.4.5-5.12.amzn1.x86_64                          75/127 
  Updating   : 1:java-1.7.0-openjdk-1.7.0.91-2.6.2.2.63.amzn1.x86_64     76/127 
  Updating   : ntsysv-1.3.49.3-2.14.amzn1.x86_64                         77/127 
  Cleanup    : aws-cfn-bootstrap-1.4-2.amzn1.noarch                      78/127 
  Cleanup    : yum-utils-1.1.31-18.17.amzn1.noarch                       79/127 
  Erasing    : pystache-0.5.3-2.3.amzn1.noarch                           80/127 
  Cleanup    : yum-plugin-priorities-1.1.31-18.17.amzn1.noarch           81/127 
  Cleanup    : python26-setuptools-5.7-1.18.amzn1.noarch                 82/127 
  Cleanup    : yum-plugin-upgrade-helper-1.1.31-18.17.amzn1.noarch       83/127 
  Cleanup    : yum-3.4.3-137.51.amzn1.noarch                             84/127 
  Erasing    : rpm-python-4.11.2-2.56.amzn1.x86_64                       85/127 
  Cleanup    : rpm-build-libs-4.11.2-2.56.amzn1.x86_64                   86/127 
  Cleanup    : rpm-libs-4.11.2-2.56.amzn1.x86_64                         87/127 
  Cleanup    : rpm-4.11.2-2.56.amzn1.x86_64                              88/127 
  Cleanup    : curl-7.38.0-1.48.amzn1.x86_64                             89/127 
  Cleanup    : authconfig-6.1.12-13.17.amzn1.x86_64                      90/127 
  Cleanup    : ntp-4.2.6p5-2.21.amzn1.x86_64                             91/127 
  Cleanup    : 32:bind-utils-9.8.2-0.23.rc1.32.amzn1.x86_64              92/127 
  Erasing    : pyxattr-0.5.0-1.4.amzn1.x86_64                            93/127 
  Cleanup    : yum-metadata-parser-1.1.4-8.8.amzn1.x86_64                94/127 
  Cleanup    : 1:java-1.7.0-openjdk-1.7.0.65-2.5.1.2.45.amzn1.x86_64     95/127 
  Cleanup    : ntpdate-4.2.6p5-2.21.amzn1.x86_64                         96/127 
  Erasing    : newt-python-0.52.11-3.7.amzn1.x86_64                      97/127 
  Erasing    : pygpgme-0.1-18.20090824bzr68.8.amzn1.x86_64               98/127 
  Erasing    : pyliblzma-0.5.3-11.4.amzn1.x86_64                         99/127 
  Cleanup    : ntsysv-1.3.49.3-2.11.amzn1.x86_64                        100/127 
  Erasing    : python-urlgrabber-3.9.1-9.10.amzn1.noarch                101/127 
  Erasing    : python-pycurl-7.19.0-17.9.amzn1.x86_64                   102/127 
  Cleanup    : libcurl-7.38.0-1.48.amzn1.x86_64                         103/127 
  Cleanup    : 32:bind-libs-9.8.2-0.23.rc1.32.amzn1.x86_64              104/127 
  Cleanup    : libXfont-1.4.5-3.9.amzn1.x86_64                          105/127 
  Cleanup    : libuser-0.56.13-5.12.amzn1.x86_64                        106/127 
  Erasing    : 1:python-2.6-2.26.amzn1.noarch                           107/127 
  Erasing    : python-iniparse-0.3.1-2.1.7.amzn1.noarch                 108/127 
  Cleanup    : openldap-2.4.23-34.23.amzn1.x86_64                       109/127 
  Cleanup    : nss-tools-3.16.2-7.49.amzn1.x86_64                       110/127 
  Cleanup    : nss-sysinit-3.16.2-7.49.amzn1.x86_64                     111/127 
  Cleanup    : nss-3.16.2-7.49.amzn1.x86_64                             112/127 
  Cleanup    : nss-softokn-3.16.2-2.2.amzn1.x86_64                      113/127 
  Cleanup    : python26-libs-2.6.9-1.55.amzn1.x86_64                    114/127 
  Cleanup    : python26-2.6.9-1.55.amzn1.x86_64                         115/127 
  Cleanup    : nss-util-3.16.2-2.4.amzn1.x86_64                         116/127 
  Cleanup    : nspr-4.10.6-1.28.amzn1.x86_64                            117/127 
  Cleanup    : 1:openssl-1.0.1i-1.78.amzn1.x86_64                       118/127 
  Cleanup    : expat-2.0.1-11.9.amzn1.x86_64                            119/127 
  Cleanup    : chkconfig-1.3.49.3-2.11.amzn1.x86_64                     120/127 
  Cleanup    : freetype-2.3.11-14.13.amzn1.x86_64                       121/127 
  Cleanup    : newt-0.52.11-3.7.amzn1.x86_64                            122/127 
  Cleanup    : libxml2-2.9.1-1.1.31.amzn1.x86_64                        123/127 
  Cleanup    : libselinux-2.1.10-3.17.amzn1.x86_64                      124/127 
  Cleanup    : glibc-common-2.17-55.87.amzn1.x86_64                     125/127 
  Cleanup    : nss-softokn-freebl-3.16.2-2.2.amzn1.x86_64               126/127 
  Cleanup    : glibc-2.17-55.87.amzn1.x86_64                            127/127 
  Verifying  : libxml2-python27-2.9.1-3.1.35.amzn1.x86_64                 1/127 
  Verifying  : rpm-python27-4.11.2-2.73.amzn1.x86_64                      2/127 
  Verifying  : yum-utils-1.1.31-29.26.amzn1.noarch                        3/127 
  Verifying  : 32:bind-libs-9.8.2-0.30.rc1.39.amzn1.x86_64                4/127 
  Verifying  : newt-0.52.11-3.11.amzn1.x86_64                             5/127 
  Verifying  : python26-pygpgme-0.3-9.12.amzn1.x86_64                     6/127 
  Verifying  : python26-pycurl-7.19.0-17.12.amzn1.x86_64                  7/127 
  Verifying  : rpm-python26-4.11.2-2.73.amzn1.x86_64                      8/127 
  Verifying  : python27-iniparse-0.3.1-2.1.9.amzn1.noarch                 9/127 
  Verifying  : nss-softokn-3.16.2.3-13.37.amzn1.x86_64                   10/127 
  Verifying  : yum-metadata-parser-python26-1.1.4-8.12.amzn1.x86_64      11/127 
  Verifying  : python26-libs-2.6.9-1.80.amzn1.x86_64                     12/127 
  Verifying  : libselinux-utils-2.1.10-3.22.amzn1.x86_64                 13/127 
  Verifying  : freetype-2.3.11-15.14.amzn1.x86_64                        14/127 
  Verifying  : python27-urlgrabber-3.9.1-9.13.amzn1.noarch               15/127 
  Verifying  : autogen-libopts-5.18-5.8.amzn1.x86_64                     16/127 
  Verifying  : chkconfig-1.3.49.3-2.14.amzn1.x86_64                      17/127 
  Verifying  : expat-2.1.0-8.18.amzn1.x86_64                             18/127 
  Verifying  : newt-python26-0.52.11-3.11.amzn1.x86_64                   19/127 
  Verifying  : libselinux-2.1.10-3.22.amzn1.x86_64                       20/127 
  Verifying  : python27-backports-1.0-3.14.amzn1.x86_64                  21/127 
  Verifying  : python27-2.7.10-4.119.amzn1.x86_64                        22/127 
  Verifying  : python27-daemon-1.5.2-1.5.amzn1.noarch                    23/127 
  Verifying  : yum-plugin-upgrade-helper-1.1.31-29.26.amzn1.noarch       24/127 
  Verifying  : python27-pyliblzma-0.5.3-11.6.amzn1.x86_64                25/127 
  Verifying  : libcgroup-0.40.rc1-5.11.amzn1.x86_64                      26/127 
  Verifying  : yum-3.4.3-137.65.amzn1.noarch                             27/127 
  Verifying  : libuser-0.60-7.23.amzn1.x86_64                            28/127 
  Verifying  : python27-setuptools-12.2-1.30.amzn1.noarch                29/127 
  Verifying  : nss-softokn-freebl-3.16.2.3-13.37.amzn1.x86_64            30/127 
  Verifying  : 32:bind-utils-9.8.2-0.30.rc1.39.amzn1.x86_64              31/127 
  Verifying  : python26-pyliblzma-0.5.3-11.6.amzn1.x86_64                32/127 
  Verifying  : python26-iniparse-0.3.1-2.1.9.amzn1.noarch                33/127 
  Verifying  : rpm-libs-4.11.2-2.73.amzn1.x86_64                         34/127 
  Verifying  : ntsysv-1.3.49.3-2.14.amzn1.x86_64                         35/127 
  Verifying  : libsemanage-2.1.6-3.13.amzn1.x86_64                       36/127 
  Verifying  : python27-chardet-2.0.1-7.7.amzn1.noarch                   37/127 
  Verifying  : aws-cfn-bootstrap-1.4-10.5.amzn1.noarch                   38/127 
  Verifying  : nss-tools-3.19.1-7.74.amzn1.x86_64                        39/127 
  Verifying  : nss-util-3.19.1-4.47.amzn1.x86_64                         40/127 
  Verifying  : python26-urlgrabber-3.9.1-9.13.amzn1.noarch               41/127 
  Verifying  : nss-3.19.1-7.74.amzn1.x86_64                              42/127 
  Verifying  : python26-setuptools-12.2-1.30.amzn1.noarch                43/127 
  Verifying  : python26-pystache-0.5.3-2.8.amzn1.noarch                  44/127 
  Verifying  : python27-libs-2.7.10-4.119.amzn1.x86_64                   45/127 
  Verifying  : yum-python26-3.4.3-137.65.amzn1.noarch                    46/127 
  Verifying  : nss-sysinit-3.19.1-7.74.amzn1.x86_64                      47/127 
  Verifying  : python27-kitchen-1.1.1-5.6.amzn1.noarch                   48/127 
  Verifying  : python27-pystache-0.5.3-2.8.amzn1.noarch                  49/127 
  Verifying  : 1:openssl-1.0.1k-10.87.amzn1.x86_64                       50/127 
  Verifying  : ntp-4.2.6p5-34.27.amzn1.x86_64                            51/127 
  Verifying  : ntpdate-4.2.6p5-34.27.amzn1.x86_64                        52/127 
  Verifying  : openldap-2.4.23-34.25.amzn1.x86_64                        53/127 
  Verifying  : yum-metadata-parser-1.1.4-8.12.amzn1.x86_64               54/127 
  Verifying  : rpm-4.11.2-2.73.amzn1.x86_64                              55/127 
  Verifying  : libXfont-1.4.5-5.12.amzn1.x86_64                          56/127 
  Verifying  : ustr-1.0.4-9.1.6.amzn1.x86_64                             57/127 
  Verifying  : checkpolicy-2.1.10-1.9.amzn1.x86_64                       58/127 
  Verifying  : 1:java-1.7.0-openjdk-1.7.0.91-2.6.2.2.63.amzn1.x86_64     59/127 
  Verifying  : glibc-common-2.17-78.161.amzn1.x86_64                     60/127 
  Verifying  : rpm-build-libs-4.11.2-2.73.amzn1.x86_64                   61/127 
  Verifying  : authconfig-6.2.8-9.27.amzn1.x86_64                        62/127 
  Verifying  : python27-pycurl-7.19.0-17.12.amzn1.x86_64                 63/127 
  Verifying  : python27-lockfile-0.8-3.5.amzn1.noarch                    64/127 
  Verifying  : yum-plugin-priorities-1.1.31-29.26.amzn1.noarch           65/127 
  Verifying  : python26-pyxattr-0.5.0-1.6.amzn1.x86_64                   66/127 
  Verifying  : libxml2-2.9.1-3.1.35.amzn1.x86_64                         67/127 
  Verifying  : python27-pygpgme-0.3-9.12.amzn1.x86_64                    68/127 
  Verifying  : python27-pyxattr-0.5.0-1.6.amzn1.x86_64                   69/127 
  Verifying  : libcurl-7.40.0-3.52.amzn1.x86_64                          70/127 
  Verifying  : policycoreutils-2.1.12-5.23.amzn1.x86_64                  71/127 
  Verifying  : python27-backports-ssl_match_hostname-3.4.0.2-1.12.amz    72/127 
  Verifying  : python26-2.6.9-1.80.amzn1.x86_64                          73/127 
  Verifying  : glibc-2.17-78.161.amzn1.x86_64                            74/127 
  Verifying  : curl-7.40.0-3.52.amzn1.x86_64                             75/127 
  Verifying  : newt-python27-0.52.11-3.11.amzn1.x86_64                   76/127 
  Verifying  : nspr-4.10.8-2.35.amzn1.x86_64                             77/127 
  Verifying  : python26-libs-2.6.9-1.55.amzn1.x86_64                     78/127 
  Verifying  : 1:openssl-1.0.1i-1.78.amzn1.x86_64                        79/127 
  Verifying  : rpm-python-4.11.2-2.56.amzn1.x86_64                       80/127 
  Verifying  : python26-2.6.9-1.55.amzn1.x86_64                          81/127 
  Verifying  : ntsysv-1.3.49.3-2.11.amzn1.x86_64                         82/127 
  Verifying  : nss-tools-3.16.2-7.49.amzn1.x86_64                        83/127 
  Verifying  : libselinux-2.1.10-3.17.amzn1.x86_64                       84/127 
  Verifying  : python26-setuptools-5.7-1.18.amzn1.noarch                 85/127 
  Verifying  : rpm-libs-4.11.2-2.56.amzn1.x86_64                         86/127 
  Verifying  : nss-softokn-freebl-3.16.2-2.2.amzn1.x86_64                87/127 
  Verifying  : yum-metadata-parser-1.1.4-8.8.amzn1.x86_64                88/127 
  Verifying  : yum-3.4.3-137.51.amzn1.noarch                             89/127 
  Verifying  : authconfig-6.1.12-13.17.amzn1.x86_64                      90/127 
  Verifying  : openldap-2.4.23-34.23.amzn1.x86_64                        91/127 
  Verifying  : python-pycurl-7.19.0-17.9.amzn1.x86_64                    92/127 
  Verifying  : curl-7.38.0-1.48.amzn1.x86_64                             93/127 
  Verifying  : rpm-build-libs-4.11.2-2.56.amzn1.x86_64                   94/127 
  Verifying  : aws-cfn-bootstrap-1.4-2.amzn1.noarch                      95/127 
  Verifying  : 32:bind-libs-9.8.2-0.23.rc1.32.amzn1.x86_64               96/127 
  Verifying  : expat-2.0.1-11.9.amzn1.x86_64                             97/127 
  Verifying  : rpm-4.11.2-2.56.amzn1.x86_64                              98/127 
  Verifying  : 32:bind-utils-9.8.2-0.23.rc1.32.amzn1.x86_64              99/127 
  Verifying  : libcurl-7.38.0-1.48.amzn1.x86_64                         100/127 
  Verifying  : libXfont-1.4.5-3.9.amzn1.x86_64                          101/127 
  Verifying  : nss-softokn-3.16.2-2.2.amzn1.x86_64                      102/127 
  Verifying  : pygpgme-0.1-18.20090824bzr68.8.amzn1.x86_64              103/127 
  Verifying  : pystache-0.5.3-2.3.amzn1.noarch                          104/127 
  Verifying  : pyxattr-0.5.0-1.4.amzn1.x86_64                           105/127 
  Verifying  : nss-3.16.2-7.49.amzn1.x86_64                             106/127 
  Verifying  : 1:python-2.6-2.26.amzn1.noarch                           107/127 
  Verifying  : yum-plugin-upgrade-helper-1.1.31-18.17.amzn1.noarch      108/127 
  Verifying  : glibc-2.17-55.87.amzn1.x86_64                            109/127 
  Verifying  : glibc-common-2.17-55.87.amzn1.x86_64                     110/127 
  Verifying  : python-iniparse-0.3.1-2.1.7.amzn1.noarch                 111/127 
  Verifying  : chkconfig-1.3.49.3-2.11.amzn1.x86_64                     112/127 
  Verifying  : nss-sysinit-3.16.2-7.49.amzn1.x86_64                     113/127 
  Verifying  : libxml2-2.9.1-1.1.31.amzn1.x86_64                        114/127 
  Verifying  : freetype-2.3.11-14.13.amzn1.x86_64                       115/127 
  Verifying  : nss-util-3.16.2-2.4.amzn1.x86_64                         116/127 
  Verifying  : newt-python-0.52.11-3.7.amzn1.x86_64                     117/127 
  Verifying  : yum-plugin-priorities-1.1.31-18.17.amzn1.noarch          118/127 
  Verifying  : newt-0.52.11-3.7.amzn1.x86_64                            119/127 
  Verifying  : libuser-0.56.13-5.12.amzn1.x86_64                        120/127 
  Verifying  : ntp-4.2.6p5-2.21.amzn1.x86_64                            121/127 
  Verifying  : yum-utils-1.1.31-18.17.amzn1.noarch                      122/127 
  Verifying  : nspr-4.10.6-1.28.amzn1.x86_64                            123/127 
  Verifying  : ntpdate-4.2.6p5-2.21.amzn1.x86_64                        124/127 
  Verifying  : python-urlgrabber-3.9.1-9.10.amzn1.noarch                125/127 
  Verifying  : 1:java-1.7.0-openjdk-1.7.0.65-2.5.1.2.45.amzn1.x86_64    126/127 
  Verifying  : pyliblzma-0.5.3-11.4.amzn1.x86_64                        127/127 

Installed:
  newt-python26.x86_64 0:0.52.11-3.11.amzn1                                     
  python26.x86_64 0:2.6.9-1.80.amzn1                                            
  python26-iniparse.noarch 0:0.3.1-2.1.9.amzn1                                  
  python26-pycurl.x86_64 0:7.19.0-17.12.amzn1                                   
  python26-pygpgme.x86_64 0:0.3-9.12.amzn1                                      
  python26-pyliblzma.x86_64 0:0.5.3-11.6.amzn1                                  
  python26-pystache.noarch 0:0.5.3-2.8.amzn1                                    
  python26-pyxattr.x86_64 0:0.5.0-1.6.amzn1                                     
  python26-urlgrabber.noarch 0:3.9.1-9.13.amzn1                                 
  rpm-python26.x86_64 0:4.11.2-2.73.amzn1                                       
  yum-python26.noarch 0:3.4.3-137.65.amzn1                                      

Dependency Installed:
  autogen-libopts.x86_64 0:5.18-5.8.amzn1                                       
  checkpolicy.x86_64 0:2.1.10-1.9.amzn1                                         
  libcgroup.x86_64 0:0.40.rc1-5.11.amzn1                                        
  libselinux-utils.x86_64 0:2.1.10-3.22.amzn1                                   
  libsemanage.x86_64 0:2.1.6-3.13.amzn1                                         
  libxml2-python27.x86_64 0:2.9.1-3.1.35.amzn1                                  
  newt-python27.x86_64 0:0.52.11-3.11.amzn1                                     
  policycoreutils.x86_64 0:2.1.12-5.23.amzn1                                    
  python27.x86_64 0:2.7.10-4.119.amzn1                                          
  python27-backports.x86_64 0:1.0-3.14.amzn1                                    
  python27-backports-ssl_match_hostname.noarch 0:3.4.0.2-1.12.amzn1             
  python27-chardet.noarch 0:2.0.1-7.7.amzn1                                     
  python27-daemon.noarch 0:1.5.2-1.5.amzn1                                      
  python27-iniparse.noarch 0:0.3.1-2.1.9.amzn1                                  
  python27-kitchen.noarch 0:1.1.1-5.6.amzn1                                     
  python27-libs.x86_64 0:2.7.10-4.119.amzn1                                     
  python27-lockfile.noarch 0:0.8-3.5.amzn1                                      
  python27-pycurl.x86_64 0:7.19.0-17.12.amzn1                                   
  python27-pygpgme.x86_64 0:0.3-9.12.amzn1                                      
  python27-pyliblzma.x86_64 0:0.5.3-11.6.amzn1                                  
  python27-pystache.noarch 0:0.5.3-2.8.amzn1                                    
  python27-pyxattr.x86_64 0:0.5.0-1.6.amzn1                                     
  python27-setuptools.noarch 0:12.2-1.30.amzn1                                  
  python27-urlgrabber.noarch 0:3.9.1-9.13.amzn1                                 
  rpm-python27.x86_64 0:4.11.2-2.73.amzn1                                       
  ustr.x86_64 0:1.0.4-9.1.6.amzn1                                               
  yum-metadata-parser-python26.x86_64 0:1.1.4-8.12.amzn1                        

Updated:
  authconfig.x86_64 0:6.2.8-9.27.amzn1                                          
  aws-cfn-bootstrap.noarch 0:1.4-10.5.amzn1                                     
  bind-libs.x86_64 32:9.8.2-0.30.rc1.39.amzn1                                   
  bind-utils.x86_64 32:9.8.2-0.30.rc1.39.amzn1                                  
  freetype.x86_64 0:2.3.11-15.14.amzn1                                          
  glibc.x86_64 0:2.17-78.161.amzn1                                              
  glibc-common.x86_64 0:2.17-78.161.amzn1                                       
  java-1.7.0-openjdk.x86_64 1:1.7.0.91-2.6.2.2.63.amzn1                         
  libXfont.x86_64 0:1.4.5-5.12.amzn1                                            
  libuser.x86_64 0:0.60-7.23.amzn1                                              
  nspr.x86_64 0:4.10.8-2.35.amzn1                                               
  nss.x86_64 0:3.19.1-7.74.amzn1                                                
  nss-sysinit.x86_64 0:3.19.1-7.74.amzn1                                        
  nss-tools.x86_64 0:3.19.1-7.74.amzn1                                          
  nss-util.x86_64 0:3.19.1-4.47.amzn1                                           
  ntp.x86_64 0:4.2.6p5-34.27.amzn1                                              
  ntpdate.x86_64 0:4.2.6p5-34.27.amzn1                                          
  openldap.x86_64 0:2.4.23-34.25.amzn1                                          
  openssl.x86_64 1:1.0.1k-10.87.amzn1                                           
  python26-setuptools.noarch 0:12.2-1.30.amzn1                                  
  rpm.x86_64 0:4.11.2-2.73.amzn1                                                
  rpm-build-libs.x86_64 0:4.11.2-2.73.amzn1                                     
  rpm-libs.x86_64 0:4.11.2-2.73.amzn1                                           
  yum-plugin-priorities.noarch 0:1.1.31-29.26.amzn1                             
  yum-plugin-upgrade-helper.noarch 0:1.1.31-29.26.amzn1                         
  yum-utils.noarch 0:1.1.31-29.26.amzn1                                         

Dependency Updated:
  chkconfig.x86_64 0:1.3.49.3-2.14.amzn1                                        
  curl.x86_64 0:7.40.0-3.52.amzn1                                               
  expat.x86_64 0:2.1.0-8.18.amzn1                                               
  libcurl.x86_64 0:7.40.0-3.52.amzn1                                            
  libselinux.x86_64 0:2.1.10-3.22.amzn1                                         
  libxml2.x86_64 0:2.9.1-3.1.35.amzn1                                           
  newt.x86_64 0:0.52.11-3.11.amzn1                                              
  nss-softokn.x86_64 0:3.16.2.3-13.37.amzn1                                     
  nss-softokn-freebl.x86_64 0:3.16.2.3-13.37.amzn1                              
  ntsysv.x86_64 0:1.3.49.3-2.14.amzn1                                           
  python26-libs.x86_64 0:2.6.9-1.80.amzn1                                       
  yum.noarch 0:3.4.3-137.65.amzn1                                               
  yum-metadata-parser.x86_64 0:1.1.4-8.12.amzn1                                 

Replaced:
  newt-python.x86_64 0:0.52.11-3.7.amzn1                                        
  pygpgme.x86_64 0:0.1-18.20090824bzr68.8.amzn1                                 
  pyliblzma.x86_64 0:0.5.3-11.4.amzn1                                           
  pystache.noarch 0:0.5.3-2.3.amzn1                                             
  python.noarch 1:2.6-2.26.amzn1                                                
  python-iniparse.noarch 0:0.3.1-2.1.7.amzn1                                    
  python-pycurl.x86_64 0:7.19.0-17.9.amzn1                                      
  python-urlgrabber.noarch 0:3.9.1-9.10.amzn1                                   
  pyxattr.x86_64 0:0.5.0-1.4.amzn1                                              
  rpm-python.x86_64 0:4.11.2-2.56.amzn1                                         

Complete!
Cloud-init v. 0.7.2 running 'modules:final' at Tue, 01 Dec 2015 00:17:33 +0000. Up 126.67 seconds.
#!/bin/bash -v
yum update -y aws-cfn-bootstrap
Loaded plugins: priorities, update-motd, upgrade-helper
No packages marked for update
yum update
Loaded plugins: priorities, update-motd, upgrade-helper
Resolving Dependencies
--> Running transaction check
---> Package PyYAML.x86_64 0:3.10-3.6.amzn1 will be obsoleted
---> Package acl.x86_64 0:2.2.49-6.9.amzn1 will be updated
---> Package acl.x86_64 0:2.2.49-6.11.amzn1 will be an update
---> Package at.x86_64 0:3.1.10-43.11.amzn1 will be updated
---> Package at.x86_64 0:3.1.10-44.13.amzn1 will be an update
---> Package attr.x86_64 0:2.4.44-7.9.amzn1 will be updated
---> Package attr.x86_64 0:2.4.46-12.10.amzn1 will be an update
---> Package audit.x86_64 0:2.3.3-4.21.amzn1 will be updated
---> Package audit.x86_64 0:2.4.1-5.27.amzn1 will be an update
---> Package audit-libs.x86_64 0:2.3.3-4.21.amzn1 will be updated
---> Package audit-libs.x86_64 0:2.4.1-5.27.amzn1 will be an update
---> Package aws-amitools-ec2.noarch 0:1.5.4-1.1.amzn1 will be updated
---> Package aws-amitools-ec2.noarch 0:1.5.7-1.0.amzn1 will be an update
---> Package aws-apitools-common.noarch 0:1.1.0-1.8.amzn1 will be updated
---> Package aws-apitools-common.noarch 0:1.1.0-1.9.amzn1 will be an update
---> Package aws-apitools-ec2.noarch 0:1.7.1.1-1.3.amzn1 will be updated
---> Package aws-apitools-ec2.noarch 0:1.7.3.0-1.0.amzn1 will be an update
---> Package aws-apitools-rds.noarch 0:1.15.001-1.0.amzn1 will be updated
---> Package aws-apitools-rds.noarch 0:1.19.002-1.0.amzn1 will be an update
---> Package aws-cli.noarch 0:1.5.0-1.0.amzn1 will be updated
---> Package aws-cli.noarch 0:1.9.1-1.29.amzn1 will be an update
--> Processing Dependency: python27-botocore = 1.3.1 for package: aws-cli-1.9.1-1.29.amzn1.noarch
--> Processing Dependency: python27-jmespath = 0.7.1 for package: aws-cli-1.9.1-1.29.amzn1.noarch
--> Processing Dependency: python27-rsa >= 3.1.2-4.7 for package: aws-cli-1.9.1-1.29.amzn1.noarch
--> Processing Dependency: python27-docutils >= 0.10 for package: aws-cli-1.9.1-1.29.amzn1.noarch
--> Processing Dependency: python27-colorama >= 0.2.5 for package: aws-cli-1.9.1-1.29.amzn1.noarch
---> Package bash.x86_64 0:4.1.2-15.21.amzn1 will be updated
---> Package bash.x86_64 0:4.2.46-12.34.amzn1 will be an update
---> Package binutils.x86_64 0:2.23.52.0.1-16.47.amzn1 will be updated
---> Package binutils.x86_64 0:2.23.52.0.1-30.64.amzn1 will be an update
---> Package ca-certificates.noarch 0:2014.1.98-65.0.11.amzn1 will be updated
---> Package ca-certificates.noarch 0:2015.2.4-65.0.1.14.amzn1 will be an update
---> Package cloud-disk-utils.x86_64 0:0.27-1.3.amzn1 will be obsoleted
---> Package cloud-disk-utils.noarch 0:0.27-1.4.amzn1 will be obsoleting
---> Package cloud-init.noarch 0:0.7.2-8.33.amzn1 will be updated
---> Package cloud-init.noarch 0:0.7.6-2.10.amzn1 will be an update
--> Processing Dependency: python27-PyYAML for package: cloud-init-0.7.6-2.10.amzn1.noarch
--> Processing Dependency: python27-requests for package: cloud-init-0.7.6-2.10.amzn1.noarch
--> Processing Dependency: python27-jinja2 for package: cloud-init-0.7.6-2.10.amzn1.noarch
--> Processing Dependency: python27-jsonpatch for package: cloud-init-0.7.6-2.10.amzn1.noarch
--> Processing Dependency: python27-configobj for package: cloud-init-0.7.6-2.10.amzn1.noarch
---> Package coreutils.x86_64 0:8.21-13.31.amzn1 will be updated
---> Package coreutils.x86_64 0:8.22-11.39.amzn1 will be an update
---> Package cracklib.x86_64 0:2.8.16-4.11.amzn1 will be updated
---> Package cracklib.x86_64 0:2.8.16-4.14.amzn1 will be an update
---> Package cracklib-dicts.x86_64 0:2.8.16-4.11.amzn1 will be updated
---> Package cracklib-dicts.x86_64 0:2.8.16-4.14.amzn1 will be an update
---> Package cryptsetup.x86_64 0:1.6.3-2.14.amzn1 will be updated
---> Package cryptsetup.x86_64 0:1.6.6-3.21.amzn1 will be an update
---> Package cryptsetup-libs.x86_64 0:1.6.3-2.14.amzn1 will be updated
---> Package cryptsetup-libs.x86_64 0:1.6.6-3.21.amzn1 will be an update
---> Package dbus.x86_64 1:1.6.12-8.26.amzn1 will be updated
---> Package dbus.x86_64 1:1.6.12-8.27.amzn1 will be an update
---> Package dbus-libs.x86_64 1:1.6.12-8.26.amzn1 will be updated
---> Package dbus-libs.x86_64 1:1.6.12-8.27.amzn1 will be an update
---> Package device-mapper.x86_64 0:1.02.79-8.22.amzn1 will be updated
---> Package device-mapper.x86_64 0:1.02.93-3.26.amzn1 will be an update
---> Package device-mapper-event.x86_64 0:1.02.79-8.22.amzn1 will be updated
---> Package device-mapper-event.x86_64 0:1.02.93-3.26.amzn1 will be an update
---> Package device-mapper-event-libs.x86_64 0:1.02.79-8.22.amzn1 will be updated
---> Package device-mapper-event-libs.x86_64 0:1.02.93-3.26.amzn1 will be an update
---> Package device-mapper-libs.x86_64 0:1.02.79-8.22.amzn1 will be updated
---> Package device-mapper-libs.x86_64 0:1.02.93-3.26.amzn1 will be an update
---> Package device-mapper-persistent-data.x86_64 0:0.2.8-4.5.amzn1 will be updated
---> Package device-mapper-persistent-data.x86_64 0:0.3.2-1.7.amzn1 will be an update
---> Package dhclient.x86_64 12:4.1.1-38.P1.19.amzn1 will be updated
---> Package dhclient.x86_64 12:4.1.1-43.P1.21.amzn1 will be an update
---> Package dhcp-common.x86_64 12:4.1.1-38.P1.19.amzn1 will be updated
---> Package dhcp-common.x86_64 12:4.1.1-43.P1.21.amzn1 will be an update
---> Package diffutils.x86_64 0:2.8.1-28.9.amzn1 will be updated
---> Package diffutils.x86_64 0:3.3-4.15.amzn1 will be an update
---> Package dracut.noarch 0:004-336.23.amzn1 will be updated
---> Package dracut.noarch 0:004-336.28.amzn1 will be an update
---> Package dracut-modules-growroot.x86_64 0:0.20-1.3.amzn1 will be obsoleted
---> Package dracut-modules-growroot.noarch 0:0.20-1.4.amzn1 will be obsoleting
---> Package e2fsprogs.x86_64 0:1.42.9-4.33.amzn1 will be updated
---> Package e2fsprogs.x86_64 0:1.42.12-4.40.amzn1 will be an update
---> Package e2fsprogs-libs.x86_64 0:1.42.9-4.33.amzn1 will be updated
---> Package e2fsprogs-libs.x86_64 0:1.42.12-4.40.amzn1 will be an update
---> Package ec2-net-utils.noarch 0:0.4-1.22.amzn1 will be updated
---> Package ec2-net-utils.noarch 0:0.4-1.23.amzn1 will be an update
---> Package ec2-utils.noarch 0:0.4-1.22.amzn1 will be updated
---> Package ec2-utils.noarch 0:0.4-1.23.amzn1 will be an update
---> Package elfutils-libelf.x86_64 0:0.158-3.16.amzn1 will be updated
---> Package elfutils-libelf.x86_64 0:0.160-1.17.amzn1 will be an update
---> Package ethtool.x86_64 2:3.8-3.6.amzn1 will be updated
---> Package ethtool.x86_64 2:3.15-2.27.amzn1 will be an update
---> Package file.x86_64 0:5.19-6.20.amzn1 will be updated
---> Package file.x86_64 0:5.22-4.31.amzn1 will be an update
---> Package file-libs.x86_64 0:5.19-6.20.amzn1 will be updated
---> Package file-libs.x86_64 0:5.22-4.31.amzn1 will be an update
---> Package fontconfig.x86_64 0:2.8.0-5.7.amzn1 will be updated
---> Package fontconfig.x86_64 0:2.8.0-5.8.amzn1 will be an update
---> Package glib2.x86_64 0:2.36.3-5.16.amzn1 will be updated
---> Package glib2.x86_64 0:2.36.3-5.18.amzn1 will be an update
---> Package gmp.x86_64 0:4.3.2-1.11.amzn1 will be updated
---> Package gmp.x86_64 0:6.0.0-11.16.amzn1 will be an update
---> Package gnupg2.x86_64 0:2.0.25-1.26.amzn1 will be updated
---> Package gnupg2.x86_64 0:2.0.28-1.30.amzn1 will be an update
--> Processing Dependency: pinentry for package: gnupg2-2.0.28-1.30.amzn1.x86_64
---> Package gpgme.x86_64 0:1.3.2-1.13.amzn1 will be updated
---> Package gpgme.x86_64 0:1.4.3-5.15.amzn1 will be an update
---> Package grep.x86_64 0:2.6.3-6.10.amzn1 will be updated
---> Package grep.x86_64 0:2.20-1.15.amzn1 will be an update
---> Package grub.x86_64 1:0.97-84.25.amzn1 will be updated
---> Package grub.x86_64 1:0.97-94.29.amzn1 will be an update
---> Package initscripts.x86_64 0:9.03.40-2.29.amzn1 will be updated
---> Package initscripts.x86_64 0:9.03.40-2.31.amzn1 will be an update
---> Package iproute.x86_64 0:3.6.0-8.16.amzn1 will be updated
---> Package iproute.x86_64 0:3.14.0-2.21.amzn1 will be an update
---> Package irqbalance.x86_64 2:1.0.7-1.15.amzn1 will be updated
---> Package irqbalance.x86_64 2:1.0.8-1.21.amzn1 will be an update
---> Package javapackages-tools.noarch 0:0.9.1-1.2.amzn1 will be updated
---> Package javapackages-tools.noarch 0:0.9.1-1.5.amzn1 will be an update
---> Package kernel.x86_64 0:4.1.13-18.26.amzn1 will be installed
---> Package kernel-tools.x86_64 0:3.14.20-20.44.amzn1 will be updated
---> Package kernel-tools.x86_64 0:4.1.13-18.26.amzn1 will be an update
---> Package kmod.x86_64 0:14-9.9.amzn1 will be updated
---> Package kmod.x86_64 0:14-10.10.amzn1 will be an update
---> Package kmod-libs.x86_64 0:14-9.9.amzn1 will be updated
---> Package kmod-libs.x86_64 0:14-10.10.amzn1 will be an update
---> Package krb5-libs.x86_64 0:1.10.3-10.26.amzn1 will be updated
---> Package krb5-libs.x86_64 0:1.12.2-14.43.amzn1 will be an update
--> Processing Dependency: libverto.so.1()(64bit) for package: krb5-libs-1.12.2-14.43.amzn1.x86_64
---> Package libX11.x86_64 0:1.5.0-4.10.amzn1 will be updated
---> Package libX11.x86_64 0:1.6.0-2.2.12.amzn1 will be an update
---> Package libX11-common.x86_64 0:1.5.0-4.10.amzn1 will be updated
---> Package libX11-common.x86_64 0:1.6.0-2.2.12.amzn1 will be an update
---> Package libXext.x86_64 0:1.3.1-2.9.amzn1 will be updated
---> Package libXext.x86_64 0:1.3.2-2.1.10.amzn1 will be an update
---> Package libXi.x86_64 0:1.6.1-3.7.amzn1 will be updated
---> Package libXi.x86_64 0:1.7.2-2.2.9.amzn1 will be an update
---> Package libXrender.x86_64 0:0.9.7-2.7.amzn1 will be updated
---> Package libXrender.x86_64 0:0.9.8-2.1.9.amzn1 will be an update
---> Package libXtst.x86_64 0:1.2.1-2.8.amzn1 will be updated
---> Package libXtst.x86_64 0:1.2.2-2.1.9.amzn1 will be an update
---> Package libacl.x86_64 0:2.2.49-6.9.amzn1 will be updated
---> Package libacl.x86_64 0:2.2.49-6.11.amzn1 will be an update
---> Package libaio.x86_64 0:0.3.107-10.7.amzn1 will be updated
---> Package libaio.x86_64 0:0.3.109-12.8.amzn1 will be an update
---> Package libattr.x86_64 0:2.4.44-7.9.amzn1 will be updated
---> Package libattr.x86_64 0:2.4.46-12.10.amzn1 will be an update
---> Package libblkid.x86_64 0:2.23.2-16.22.amzn1 will be updated
---> Package libblkid.x86_64 0:2.23.2-22.26.amzn1 will be an update
---> Package libcap-ng.x86_64 0:0.6.4-3.8.amzn1 will be updated
---> Package libcap-ng.x86_64 0:0.7.3-5.13.amzn1 will be an update
---> Package libcom_err.x86_64 0:1.42.9-4.33.amzn1 will be updated
---> Package libcom_err.x86_64 0:1.42.12-4.40.amzn1 will be an update
---> Package libgcc48.x86_64 0:4.8.2-16.2.99.amzn1 will be updated
---> Package libgcc48.x86_64 0:4.8.3-9.109.amzn1 will be an update
---> Package libgcrypt.x86_64 0:1.5.3-4.15.amzn1 will be updated
---> Package libgcrypt.x86_64 0:1.5.3-12.18.amzn1 will be an update
---> Package libjpeg-turbo.x86_64 0:1.2.1-3.4.amzn1 will be updated
---> Package libjpeg-turbo.x86_64 0:1.2.90-5.14.amzn1 will be an update
---> Package libmount.x86_64 0:2.23.2-16.22.amzn1 will be updated
---> Package libmount.x86_64 0:2.23.2-22.26.amzn1 will be an update
---> Package libnih.x86_64 0:1.0.1-7.5.amzn1 will be updated
---> Package libnih.x86_64 0:1.0.1-7.8.amzn1 will be an update
---> Package libpng.x86_64 2:1.2.49-1.12.amzn1 will be updated
---> Package libpng.x86_64 2:1.2.49-1.13.amzn1 will be an update
---> Package libpwquality.x86_64 0:1.2.3-4.6.amzn1 will be updated
---> Package libpwquality.x86_64 0:1.2.3-4.8.amzn1 will be an update
---> Package libss.x86_64 0:1.42.9-4.33.amzn1 will be updated
---> Package libss.x86_64 0:1.42.12-4.40.amzn1 will be an update
---> Package libstdc++48.x86_64 0:4.8.2-16.2.99.amzn1 will be updated
---> Package libstdc++48.x86_64 0:4.8.3-9.109.amzn1 will be an update
---> Package libuuid.x86_64 0:2.23.2-16.22.amzn1 will be updated
---> Package libuuid.x86_64 0:2.23.2-22.26.amzn1 will be an update
---> Package libxcb.x86_64 0:1.8.1-1.15.amzn1 will be updated
---> Package libxcb.x86_64 0:1.8.1-1.18.amzn1 will be an update
---> Package libxslt.x86_64 0:1.1.28-5.9.amzn1 will be updated
---> Package libxslt.x86_64 0:1.1.28-5.12.amzn1 will be an update
---> Package libyaml.x86_64 0:0.1.6-1.6.amzn1 will be updated
---> Package libyaml.x86_64 0:0.1.6-6.7.amzn1 will be an update
---> Package lvm2.x86_64 0:2.02.100-8.22.amzn1 will be updated
---> Package lvm2.x86_64 0:2.02.115-3.26.amzn1 will be an update
---> Package lvm2-libs.x86_64 0:2.02.100-8.22.amzn1 will be updated
---> Package lvm2-libs.x86_64 0:2.02.115-3.26.amzn1 will be an update
---> Package make.x86_64 1:3.81-20.7.amzn1 will be updated
---> Package make.x86_64 1:3.82-21.10.amzn1 will be an update
---> Package nano.x86_64 0:2.0.9-7.9.amzn1 will be updated
---> Package nano.x86_64 0:2.3.1-10.16.amzn1 will be an update
---> Package nc.x86_64 0:1.84-22.7.amzn1 will be updated
---> Package nc.x86_64 0:1.84-24.8.amzn1 will be an update
---> Package openssh.x86_64 0:6.2p2-8.42.amzn1 will be updated
---> Package openssh.x86_64 0:6.6.1p1-12.57.amzn1 will be an update
---> Package openssh-clients.x86_64 0:6.2p2-8.42.amzn1 will be updated
---> Package openssh-clients.x86_64 0:6.6.1p1-12.57.amzn1 will be an update
---> Package openssh-server.x86_64 0:6.2p2-8.42.amzn1 will be updated
---> Package openssh-server.x86_64 0:6.6.1p1-12.57.amzn1 will be an update
---> Package pam.x86_64 0:1.1.8-9.31.amzn1 will be updated
---> Package pam.x86_64 0:1.1.8-12.33.amzn1 will be an update
---> Package passwd.x86_64 0:0.77-4.10.amzn1 will be updated
---> Package passwd.x86_64 0:0.79-4.13.amzn1 will be an update
---> Package pcre.x86_64 0:8.21-7.5.amzn1 will be updated
---> Package pcre.x86_64 0:8.21-7.7.amzn1 will be an update
---> Package procps.x86_64 0:3.2.8-25.11.amzn1 will be updated
---> Package procps.x86_64 0:3.2.8-30.14.amzn1 will be an update
---> Package python-argparse.noarch 0:1.2.1-2.2.amzn1 will be obsoleted
---> Package python-boto.noarch 0:2.32.1-1.0.amzn1 will be obsoleted
---> Package python-botocore.noarch 0:0.64.0-1.0.amzn1 will be obsoleted
---> Package python-chardet.noarch 0:2.0.1-7.2.amzn1 will be obsoleted
---> Package python-cheetah.x86_64 0:2.4.1-1.7.amzn1 will be obsoleted
---> Package python-colorama.noarch 0:0.2.5-1.4.amzn1 will be obsoleted
---> Package python-configobj.noarch 0:4.7.2-7.11.amzn1 will be obsoleted
---> Package python-crypto.x86_64 0:2.6.1-1.7.amzn1 will be obsoleted
---> Package python-daemon.noarch 0:1.5.2-1.2.amzn1 will be obsoleted
---> Package python-dateutil.noarch 0:2.1-1.0.amzn1 will be obsoleted
---> Package python-docutils.noarch 0:0.11-1.11.amzn1 will be obsoleted
---> Package python-imaging.x86_64 0:1.1.6-19.6.amzn1 will be obsoleted
---> Package python-jmespath.noarch 0:0.4.1-1.0.amzn1 will be obsoleted
---> Package python-kitchen.noarch 0:1.1.1-5.2.amzn1 will be obsoleted
---> Package python-lockfile.noarch 0:0.8-3.2.amzn1 will be obsoleted
---> Package python-markdown.noarch 0:2.4.1-1.3.amzn1 will be obsoleted
---> Package python-ordereddict.noarch 0:1.1-2.2.amzn1 will be obsoleted
---> Package python-paramiko.noarch 0:1.7.5-2.1.4.amzn1 will be obsoleted
---> Package python-ply.noarch 0:3.4-3.3.amzn1 will be obsoleted
---> Package python-pygments.noarch 0:1.4-4.8.amzn1 will be obsoleted
---> Package python-requests.noarch 0:1.2.3-5.7.amzn1 will be obsoleted
---> Package python-rsa.noarch 0:3.1.2-4.3.amzn1 will be obsoleted
---> Package python-simplejson.x86_64 0:3.5.3-1.7.amzn1 will be obsoleted
---> Package python-six.noarch 0:1.3.0-4.5.amzn1 will be obsoleted
---> Package python-urllib3.noarch 0:1.8.2-1.2.amzn1 will be obsoleted
---> Package python26-PyYAML.x86_64 0:3.10-3.10.amzn1 will be obsoleting
---> Package python26-argparse.noarch 0:1.2.1-2.8.amzn1 will be obsoleting
---> Package python26-backports.x86_64 0:1.0-3.4.amzn1 will be updated
---> Package python26-backports.x86_64 0:1.0-3.14.amzn1 will be an update
---> Package python26-backports-ssl_match_hostname.noarch 0:3.4.0.2-1.11.amzn1 will be updated
---> Package python26-backports-ssl_match_hostname.noarch 0:3.4.0.2-1.12.amzn1 will be an update
---> Package python26-boto.noarch 0:2.38.0-1.7.amzn1 will be obsoleting
---> Package python26-botocore.noarch 0:1.3.1-1.38.amzn1 will be obsoleting
---> Package python26-chardet.noarch 0:2.0.1-7.7.amzn1 will be obsoleting
---> Package python26-cheetah.x86_64 0:2.4.4-1.10.amzn1 will be obsoleting
---> Package python26-colorama.noarch 0:0.2.5-1.7.amzn1 will be obsoleting
---> Package python26-configobj.noarch 0:4.7.2-7.15.amzn1 will be obsoleting
---> Package python26-crypto.x86_64 0:2.6.1-1.12.amzn1 will be obsoleting
---> Package python26-daemon.noarch 0:1.5.2-1.5.amzn1 will be obsoleting
---> Package python26-dateutil.noarch 0:2.1-1.3.amzn1 will be obsoleting
---> Package python26-docutils.noarch 0:0.11-1.15.amzn1 will be obsoleting
---> Package python26-imaging.x86_64 0:1.1.6-19.9.amzn1 will be obsoleting
---> Package python26-jmespath.noarch 0:0.7.1-1.9.amzn1 will be obsoleting
---> Package python26-kitchen.noarch 0:1.1.1-5.6.amzn1 will be obsoleting
---> Package python26-lockfile.noarch 0:0.8-3.5.amzn1 will be obsoleting
---> Package python26-markdown.noarch 0:2.4.1-1.7.amzn1 will be obsoleting
---> Package python26-ordereddict.noarch 0:1.1-2.5.amzn1 will be obsoleting
---> Package python26-paramiko.noarch 0:1.15.1-1.5.amzn1 will be obsoleting
--> Processing Dependency: python26-ecdsa for package: python26-paramiko-1.15.1-1.5.amzn1.noarch
---> Package python26-ply.noarch 0:3.4-3.12.amzn1 will be obsoleting
---> Package python26-pygments.noarch 0:1.4-4.11.amzn1 will be obsoleting
---> Package python26-requests.noarch 0:1.2.3-5.10.amzn1 will be obsoleting
---> Package python26-rsa.noarch 0:3.1.2-4.8.amzn1 will be obsoleting
--> Processing Dependency: python26-pyasn1 >= 0.1.3 for package: python26-rsa-3.1.2-4.8.amzn1.noarch
---> Package python26-simplejson.x86_64 0:3.6.5-1.12.amzn1 will be obsoleting
---> Package python26-six.noarch 0:1.8.0-1.23.amzn1 will be obsoleting
---> Package python26-urllib3.noarch 0:1.8.2-1.5.amzn1 will be obsoleting
---> Package rng-tools.x86_64 0:4-3.3.6.amzn1 will be updated
---> Package rng-tools.x86_64 0:5-2.11.amzn1 will be an update
---> Package rsyslog.x86_64 0:5.8.10-8.25.amzn1 will be updated
---> Package rsyslog.x86_64 0:5.8.10-9.26.amzn1 will be an update
---> Package ruby20.x86_64 0:2.0.0.481-1.18.amzn1 will be updated
---> Package ruby20.x86_64 0:2.0.0.647-1.28.amzn1 will be an update
---> Package ruby20-irb.noarch 0:2.0.0.481-1.18.amzn1 will be updated
---> Package ruby20-irb.noarch 0:2.0.0.647-1.28.amzn1 will be an update
---> Package ruby20-libs.x86_64 0:2.0.0.481-1.18.amzn1 will be updated
---> Package ruby20-libs.x86_64 0:2.0.0.647-1.28.amzn1 will be an update
---> Package rubygem20-bigdecimal.x86_64 0:1.2.0-1.18.amzn1 will be updated
---> Package rubygem20-bigdecimal.x86_64 0:1.2.0-1.28.amzn1 will be an update
---> Package rubygem20-json.x86_64 0:1.8.1-1.34.amzn1 will be updated
---> Package rubygem20-json.x86_64 0:1.8.2-1.39.amzn1 will be an update
---> Package rubygem20-psych.x86_64 0:2.0.0-1.18.amzn1 will be updated
---> Package rubygem20-psych.x86_64 0:2.0.0-1.28.amzn1 will be an update
---> Package rubygem20-rdoc.noarch 0:4.1.0-1.23.amzn1 will be updated
---> Package rubygem20-rdoc.noarch 0:4.1.0-1.28.amzn1 will be an update
---> Package rubygems20.noarch 0:2.0.14-1.18.amzn1 will be updated
---> Package rubygems20.noarch 0:2.0.14.1-1.28.amzn1 will be an update
---> Package sqlite.x86_64 0:3.7.17-4.11.amzn1 will be updated
---> Package sqlite.x86_64 0:3.7.17-6.13.amzn1 will be an update
---> Package sudo.x86_64 0:1.8.6p3-12.17.amzn1 will be updated
---> Package sudo.x86_64 0:1.8.6p3-20.21.amzn1 will be an update
---> Package system-release.noarch 0:2014.09-1.0 will be updated
---> Package system-release.noarch 0:2015.09-0.3 will be an update
---> Package time.x86_64 0:1.7-37.1.8.amzn1 will be updated
---> Package time.x86_64 0:1.7-38.9.amzn1 will be an update
---> Package tzdata.noarch 0:2014f-1.28.amzn1 will be updated
---> Package tzdata.noarch 0:2015g-1.35.amzn1 will be an update
---> Package tzdata-java.noarch 0:2014f-1.28.amzn1 will be updated
---> Package tzdata-java.noarch 0:2015g-1.35.amzn1 will be an update
---> Package unzip.x86_64 0:6.0-1.8.amzn1 will be updated
---> Package unzip.x86_64 0:6.0-2.9.amzn1 will be an update
---> Package update-motd.noarch 0:1.0.1-2.0.amzn1 will be updated
---> Package update-motd.noarch 0:1.0.1-3.0.amzn1 will be an update
---> Package util-linux.x86_64 0:2.23.2-16.22.amzn1 will be updated
---> Package util-linux.x86_64 0:2.23.2-22.26.amzn1 will be an update
---> Package vim-common.x86_64 2:7.4.027-2.28.amzn1 will be updated
---> Package vim-common.x86_64 2:7.4.891-1.34.amzn1 will be an update
---> Package vim-enhanced.x86_64 2:7.4.027-2.28.amzn1 will be updated
---> Package vim-enhanced.x86_64 2:7.4.891-1.34.amzn1 will be an update
---> Package vim-filesystem.x86_64 2:7.4.027-2.28.amzn1 will be updated
---> Package vim-filesystem.x86_64 2:7.4.891-1.34.amzn1 will be an update
---> Package vim-minimal.x86_64 2:7.4.027-2.28.amzn1 will be updated
---> Package vim-minimal.x86_64 2:7.4.891-1.34.amzn1 will be an update
---> Package wget.x86_64 0:1.15-3.12.amzn1 will be updated
---> Package wget.x86_64 0:1.16.1-3.18.amzn1 will be an update
--> Processing Dependency: libpsl.so.0()(64bit) for package: wget-1.16.1-3.18.amzn1.x86_64
---> Package zlib.x86_64 0:1.2.7-10.17.amzn1 will be updated
---> Package zlib.x86_64 0:1.2.8-7.18.amzn1 will be an update
--> Running transaction check
---> Package libpsl.x86_64 0:0.6.2-1.2.amzn1 will be installed
--> Processing Dependency: libicuuc.so.50()(64bit) for package: libpsl-0.6.2-1.2.amzn1.x86_64
---> Package libverto.x86_64 0:0.2.5-4.9.amzn1 will be installed
---> Package pinentry.x86_64 0:0.7.6-6.11.amzn1 will be installed
---> Package python26-ecdsa.noarch 0:0.11-3.3.amzn1 will be installed
---> Package python26-pyasn1.noarch 0:0.1.7-2.9.amzn1 will be installed
---> Package python27-PyYAML.x86_64 0:3.10-3.10.amzn1 will be installed
---> Package python27-botocore.noarch 0:1.3.1-1.38.amzn1 will be installed
--> Processing Dependency: python27-dateutil >= 2.1 for package: python27-botocore-1.3.1-1.38.amzn1.noarch
---> Package python27-colorama.noarch 0:0.2.5-1.7.amzn1 will be installed
---> Package python27-configobj.noarch 0:4.7.2-7.15.amzn1 will be installed
---> Package python27-docutils.noarch 0:0.11-1.15.amzn1 will be installed
--> Processing Dependency: python27-imaging for package: python27-docutils-0.11-1.15.amzn1.noarch
---> Package python27-jinja2.noarch 0:2.7.2-2.15.amzn1 will be installed
--> Processing Dependency: python27-markupsafe for package: python27-jinja2-2.7.2-2.15.amzn1.noarch
--> Processing Dependency: python27-babel for package: python27-jinja2-2.7.2-2.15.amzn1.noarch
---> Package python27-jmespath.noarch 0:0.7.1-1.9.amzn1 will be installed
--> Processing Dependency: python27-ply >= 3.4 for package: python27-jmespath-0.7.1-1.9.amzn1.noarch
---> Package python27-jsonpatch.noarch 0:1.2-2.5.amzn1 will be installed
--> Processing Dependency: python27-jsonpointer for package: python27-jsonpatch-1.2-2.5.amzn1.noarch
---> Package python27-requests.noarch 0:1.2.3-5.10.amzn1 will be installed
--> Processing Dependency: python27-urllib3 >= 1.7 for package: python27-requests-1.2.3-5.10.amzn1.noarch
---> Package python27-rsa.noarch 0:3.1.2-4.8.amzn1 will be installed
--> Processing Dependency: python27-pyasn1 >= 0.1.3 for package: python27-rsa-3.1.2-4.8.amzn1.noarch
--> Running transaction check
---> Package libicu.x86_64 0:50.1.2-11.12.amzn1 will be installed
---> Package python27-babel.noarch 0:0.9.4-5.1.8.amzn1 will be installed
---> Package python27-dateutil.noarch 0:2.1-1.3.amzn1 will be installed
--> Processing Dependency: python27-six for package: python27-dateutil-2.1-1.3.amzn1.noarch
---> Package python27-imaging.x86_64 0:1.1.6-19.9.amzn1 will be installed
---> Package python27-jsonpointer.noarch 0:1.0-3.4.amzn1 will be installed
---> Package python27-markupsafe.x86_64 0:0.11-4.6.amzn1 will be installed
---> Package python27-ply.noarch 0:3.4-3.12.amzn1 will be installed
---> Package python27-pyasn1.noarch 0:0.1.7-2.9.amzn1 will be installed
---> Package python27-urllib3.noarch 0:1.8.2-1.5.amzn1 will be installed
--> Running transaction check
---> Package python27-six.noarch 0:1.8.0-1.23.amzn1 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package                     Arch   Version                  Repository    Size
================================================================================
Installing:
 cloud-disk-utils            noarch 0.27-1.4.amzn1           amzn-main     11 k
     replacing  cloud-disk-utils.x86_64 0.27-1.3.amzn1
 dracut-modules-growroot     noarch 0.20-1.4.amzn1           amzn-main    5.1 k
     replacing  dracut-modules-growroot.x86_64 0.20-1.3.amzn1
 kernel                      x86_64 4.1.13-18.26.amzn1       amzn-updates  16 M
 python26-PyYAML             x86_64 3.10-3.10.amzn1          amzn-main    186 k
     replacing  PyYAML.x86_64 3.10-3.6.amzn1
 python26-argparse           noarch 1.2.1-2.8.amzn1          amzn-main     72 k
     replacing  python-argparse.noarch 1.2.1-2.2.amzn1
 python26-boto               noarch 2.38.0-1.7.amzn1         amzn-main    2.1 M
     replacing  python-boto.noarch 2.32.1-1.0.amzn1
 python26-botocore           noarch 1.3.1-1.38.amzn1         amzn-updates 2.2 M
     replacing  python-botocore.noarch 0.64.0-1.0.amzn1
 python26-chardet            noarch 2.0.1-7.7.amzn1          amzn-main    377 k
     replacing  python-chardet.noarch 2.0.1-7.2.amzn1
 python26-cheetah            x86_64 2.4.4-1.10.amzn1         amzn-main    502 k
     replacing  python-cheetah.x86_64 2.4.1-1.7.amzn1
 python26-colorama           noarch 0.2.5-1.7.amzn1          amzn-main     23 k
     replacing  python-colorama.noarch 0.2.5-1.4.amzn1
 python26-configobj          noarch 4.7.2-7.15.amzn1         amzn-main    157 k
     replacing  python-configobj.noarch 4.7.2-7.11.amzn1
 python26-crypto             x86_64 2.6.1-1.12.amzn1         amzn-main    697 k
     replacing  python-crypto.x86_64 2.6.1-1.7.amzn1
 python26-daemon             noarch 1.5.2-1.5.amzn1          amzn-main     33 k
     replacing  python-daemon.noarch 1.5.2-1.2.amzn1
 python26-dateutil           noarch 2.1-1.3.amzn1            amzn-main     92 k
     replacing  python-dateutil.noarch 2.1-1.0.amzn1
 python26-docutils           noarch 0.11-1.15.amzn1          amzn-main    1.9 M
     replacing  python-docutils.noarch 0.11-1.11.amzn1
 python26-imaging            x86_64 1.1.6-19.9.amzn1         amzn-main    428 k
     replacing  python-imaging.x86_64 1.1.6-19.6.amzn1
 python26-jmespath           noarch 0.7.1-1.9.amzn1          amzn-main     41 k
     replacing  python-jmespath.noarch 0.4.1-1.0.amzn1
 python26-kitchen            noarch 1.1.1-5.6.amzn1          amzn-main    352 k
     replacing  python-kitchen.noarch 1.1.1-5.2.amzn1
 python26-lockfile           noarch 0.8-3.5.amzn1            amzn-main     17 k
     replacing  python-lockfile.noarch 0.8-3.2.amzn1
 python26-markdown           noarch 2.4.1-1.7.amzn1          amzn-main    217 k
     replacing  python-markdown.noarch 2.4.1-1.3.amzn1
 python26-ordereddict        noarch 1.1-2.5.amzn1            amzn-main    7.5 k
     replacing  python-ordereddict.noarch 1.1-2.2.amzn1
 python26-paramiko           noarch 1.15.1-1.5.amzn1         amzn-main    1.3 M
     replacing  python-paramiko.noarch 1.7.5-2.1.4.amzn1
 python26-ply                noarch 3.4-3.12.amzn1           amzn-main    158 k
     replacing  python-ply.noarch 3.4-3.3.amzn1
 python26-pygments           noarch 1.4-4.11.amzn1           amzn-main    1.0 M
     replacing  python-pygments.noarch 1.4-4.8.amzn1
 python26-requests           noarch 1.2.3-5.10.amzn1         amzn-main     94 k
     replacing  python-requests.noarch 1.2.3-5.7.amzn1
 python26-rsa                noarch 3.1.2-4.8.amzn1          amzn-updates  73 k
     replacing  python-rsa.noarch 3.1.2-4.3.amzn1
 python26-simplejson         x86_64 3.6.5-1.12.amzn1         amzn-main    210 k
     replacing  python-simplejson.x86_64 3.5.3-1.7.amzn1
 python26-six                noarch 1.8.0-1.23.amzn1         amzn-main     31 k
     replacing  python-six.noarch 1.3.0-4.5.amzn1
 python26-urllib3            noarch 1.8.2-1.5.amzn1          amzn-main     98 k
     replacing  python-urllib3.noarch 1.8.2-1.2.amzn1
Updating:
 acl                         x86_64 2.2.49-6.11.amzn1        amzn-main     83 k
 at                          x86_64 3.1.10-44.13.amzn1       amzn-main     65 k
 attr                        x86_64 2.4.46-12.10.amzn1       amzn-main     67 k
 audit                       x86_64 2.4.1-5.27.amzn1         amzn-main    275 k
 audit-libs                  x86_64 2.4.1-5.27.amzn1         amzn-main     91 k
 aws-amitools-ec2            noarch 1.5.7-1.0.amzn1          amzn-main    104 k
 aws-apitools-common         noarch 1.1.0-1.9.amzn1          amzn-main    4.9 k
 aws-apitools-ec2            noarch 1.7.3.0-1.0.amzn1        amzn-main     15 M
 aws-apitools-rds            noarch 1.19.002-1.0.amzn1       amzn-main    6.5 M
 aws-cli                     noarch 1.9.1-1.29.amzn1         amzn-updates 794 k
 bash                        x86_64 4.2.46-12.34.amzn1       amzn-main    1.4 M
 binutils                    x86_64 2.23.52.0.1-30.64.amzn1  amzn-main    6.7 M
 ca-certificates             noarch 2015.2.4-65.0.1.14.amzn1 amzn-updates 1.3 M
 cloud-init                  noarch 0.7.6-2.10.amzn1         amzn-main    421 k
 coreutils                   x86_64 8.22-11.39.amzn1         amzn-main    5.6 M
 cracklib                    x86_64 2.8.16-4.14.amzn1        amzn-main     76 k
 cracklib-dicts              x86_64 2.8.16-4.14.amzn1        amzn-main    3.9 M
 cryptsetup                  x86_64 1.6.6-3.21.amzn1         amzn-main    122 k
 cryptsetup-libs             x86_64 1.6.6-3.21.amzn1         amzn-main    259 k
 dbus                        x86_64 1:1.6.12-8.27.amzn1      amzn-main    386 k
 dbus-libs                   x86_64 1:1.6.12-8.27.amzn1      amzn-main    152 k
 device-mapper               x86_64 1.02.93-3.26.amzn1       amzn-main    217 k
 device-mapper-event         x86_64 1.02.93-3.26.amzn1       amzn-main    160 k
 device-mapper-event-libs    x86_64 1.02.93-3.26.amzn1       amzn-main    153 k
 device-mapper-libs          x86_64 1.02.93-3.26.amzn1       amzn-main    271 k
 device-mapper-persistent-data
                             x86_64 0.3.2-1.7.amzn1          amzn-main    4.0 M
 dhclient                    x86_64 12:4.1.1-43.P1.21.amzn1  amzn-main    340 k
 dhcp-common                 x86_64 12:4.1.1-43.P1.21.amzn1  amzn-main    146 k
 diffutils                   x86_64 3.3-4.15.amzn1           amzn-main    430 k
 dracut                      noarch 004-336.28.amzn1         amzn-main    122 k
 e2fsprogs                   x86_64 1.42.12-4.40.amzn1       amzn-main    1.1 M
 e2fsprogs-libs              x86_64 1.42.12-4.40.amzn1       amzn-main    182 k
 ec2-net-utils               noarch 0.4-1.23.amzn1           amzn-main     11 k
 ec2-utils                   noarch 0.4-1.23.amzn1           amzn-main    7.7 k
 elfutils-libelf             x86_64 0.160-1.17.amzn1         amzn-main    325 k
 ethtool                     x86_64 2:3.15-2.27.amzn1        amzn-main    126 k
 file                        x86_64 5.22-4.31.amzn1          amzn-main     64 k
 file-libs                   x86_64 5.22-4.31.amzn1          amzn-main    520 k
 fontconfig                  x86_64 2.8.0-5.8.amzn1          amzn-main    206 k
 glib2                       x86_64 2.36.3-5.18.amzn1        amzn-main    3.2 M
 gmp                         x86_64 6.0.0-11.16.amzn1        amzn-main    310 k
 gnupg2                      x86_64 2.0.28-1.30.amzn1        amzn-main    2.6 M
 gpgme                       x86_64 1.4.3-5.15.amzn1         amzn-main    234 k
 grep                        x86_64 2.20-1.15.amzn1          amzn-updates 385 k
 grub                        x86_64 1:0.97-94.29.amzn1       amzn-main    1.1 M
 initscripts                 x86_64 9.03.40-2.31.amzn1       amzn-updates 1.7 M
 iproute                     x86_64 3.14.0-2.21.amzn1        amzn-main    624 k
 irqbalance                  x86_64 2:1.0.8-1.21.amzn1       amzn-updates  43 k
 javapackages-tools          noarch 0.9.1-1.5.amzn1          amzn-main     12 k
 kernel-tools                x86_64 4.1.13-18.26.amzn1       amzn-updates  96 k
 kmod                        x86_64 14-10.10.amzn1           amzn-main     80 k
 kmod-libs                   x86_64 14-10.10.amzn1           amzn-main     47 k
 krb5-libs                   x86_64 1.12.2-14.43.amzn1       amzn-main    964 k
 libX11                      x86_64 1.6.0-2.2.12.amzn1       amzn-main    748 k
 libX11-common               x86_64 1.6.0-2.2.12.amzn1       amzn-main    230 k
 libXext                     x86_64 1.3.2-2.1.10.amzn1       amzn-main     39 k
 libXi                       x86_64 1.7.2-2.2.9.amzn1        amzn-main     40 k
 libXrender                  x86_64 0.9.8-2.1.9.amzn1        amzn-main     26 k
 libXtst                     x86_64 1.2.2-2.1.9.amzn1        amzn-main     20 k
 libacl                      x86_64 2.2.49-6.11.amzn1        amzn-main     25 k
 libaio                      x86_64 0.3.109-12.8.amzn1       amzn-main     23 k
 libattr                     x86_64 2.4.46-12.10.amzn1       amzn-main     18 k
 libblkid                    x86_64 2.23.2-22.26.amzn1       amzn-main    170 k
 libcap-ng                   x86_64 0.7.3-5.13.amzn1         amzn-main     24 k
 libcom_err                  x86_64 1.42.12-4.40.amzn1       amzn-main     45 k
 libgcc48                    x86_64 4.8.3-9.109.amzn1        amzn-main    144 k
 libgcrypt                   x86_64 1.5.3-12.18.amzn1        amzn-main    289 k
 libjpeg-turbo               x86_64 1.2.90-5.14.amzn1        amzn-main    144 k
 libmount                    x86_64 2.23.2-22.26.amzn1       amzn-main    175 k
 libnih                      x86_64 1.0.1-7.8.amzn1          amzn-main    151 k
 libpng                      x86_64 2:1.2.49-1.13.amzn1      amzn-updates 263 k
 libpwquality                x86_64 1.2.3-4.8.amzn1          amzn-main     89 k
 libss                       x86_64 1.42.12-4.40.amzn1       amzn-main     50 k
 libstdc++48                 x86_64 4.8.3-9.109.amzn1        amzn-main    397 k
 libuuid                     x86_64 2.23.2-22.26.amzn1       amzn-main     73 k
 libxcb                      x86_64 1.8.1-1.18.amzn1         amzn-main    143 k
 libxslt                     x86_64 1.1.28-5.12.amzn1        amzn-main    257 k
 libyaml                     x86_64 0.1.6-6.7.amzn1          amzn-main     59 k
 lvm2                        x86_64 2.02.115-3.26.amzn1      amzn-main    945 k
 lvm2-libs                   x86_64 2.02.115-3.26.amzn1      amzn-main    1.0 M
 make                        x86_64 1:3.82-21.10.amzn1       amzn-main    512 k
 nano                        x86_64 2.3.1-10.16.amzn1        amzn-main    639 k
 nc                          x86_64 1.84-24.8.amzn1          amzn-main     60 k
 openssh                     x86_64 6.6.1p1-12.57.amzn1      amzn-main    549 k
 openssh-clients             x86_64 6.6.1p1-12.57.amzn1      amzn-main    1.0 M
 openssh-server              x86_64 6.6.1p1-12.57.amzn1      amzn-main    482 k
 pam                         x86_64 1.1.8-12.33.amzn1        amzn-main    807 k
 passwd                      x86_64 0.79-4.13.amzn1          amzn-main    117 k
 pcre                        x86_64 8.21-7.7.amzn1           amzn-main    254 k
 procps                      x86_64 3.2.8-30.14.amzn1        amzn-main    243 k
 python26-backports          x86_64 1.0-3.14.amzn1           amzn-main    5.2 k
 python26-backports-ssl_match_hostname
                             noarch 3.4.0.2-1.12.amzn1       amzn-main     12 k
 rng-tools                   x86_64 5-2.11.amzn1             amzn-main     35 k
 rsyslog                     x86_64 5.8.10-9.26.amzn1        amzn-main    774 k
 ruby20                      x86_64 2.0.0.647-1.28.amzn1     amzn-main     69 k
 ruby20-irb                  noarch 2.0.0.647-1.28.amzn1     amzn-main     89 k
 ruby20-libs                 x86_64 2.0.0.647-1.28.amzn1     amzn-main    3.7 M
 rubygem20-bigdecimal        x86_64 1.2.0-1.28.amzn1         amzn-main     79 k
 rubygem20-json              x86_64 1.8.2-1.39.amzn1         amzn-main     68 k
 rubygem20-psych             x86_64 2.0.0-1.28.amzn1         amzn-main     76 k
 rubygem20-rdoc              noarch 4.1.0-1.28.amzn1         amzn-main    574 k
 rubygems20                  noarch 2.0.14.1-1.28.amzn1      amzn-main    224 k
 sqlite                      x86_64 3.7.17-6.13.amzn1        amzn-main    412 k
 sudo                        x86_64 1.8.6p3-20.21.amzn1      amzn-updates 917 k
 system-release              noarch 2015.09-0.3              amzn-main     23 k
 time                        x86_64 1.7-38.9.amzn1           amzn-main     27 k
 tzdata                      noarch 2015g-1.35.amzn1         amzn-updates 740 k
 tzdata-java                 noarch 2015g-1.35.amzn1         amzn-updates 218 k
 unzip                       x86_64 6.0-2.9.amzn1            amzn-main    196 k
 update-motd                 noarch 1.0.1-3.0.amzn1          amzn-main    7.7 k
 util-linux                  x86_64 2.23.2-22.26.amzn1       amzn-main    2.9 M
 vim-common                  x86_64 2:7.4.891-1.34.amzn1     amzn-updates 8.6 M
 vim-enhanced                x86_64 2:7.4.891-1.34.amzn1     amzn-updates 1.1 M
 vim-filesystem              x86_64 2:7.4.891-1.34.amzn1     amzn-updates  11 k
 vim-minimal                 x86_64 2:7.4.891-1.34.amzn1     amzn-updates 471 k
 wget                        x86_64 1.16.1-3.18.amzn1        amzn-main    729 k
 zlib                        x86_64 1.2.8-7.18.amzn1         amzn-main     95 k
Installing for dependencies:
 libicu                      x86_64 50.1.2-11.12.amzn1       amzn-main    9.6 M
 libpsl                      x86_64 0.6.2-1.2.amzn1          amzn-main     52 k
 libverto                    x86_64 0.2.5-4.9.amzn1          amzn-main     16 k
 pinentry                    x86_64 0.7.6-6.11.amzn1         amzn-main     68 k
 python26-ecdsa              noarch 0.11-3.3.amzn1           amzn-main     77 k
 python26-pyasn1             noarch 0.1.7-2.9.amzn1          amzn-updates 112 k
 python27-PyYAML             x86_64 3.10-3.10.amzn1          amzn-main    186 k
 python27-babel              noarch 0.9.4-5.1.8.amzn1        amzn-main    1.8 M
 python27-botocore           noarch 1.3.1-1.38.amzn1         amzn-updates 2.2 M
 python27-colorama           noarch 0.2.5-1.7.amzn1          amzn-main     23 k
 python27-configobj          noarch 4.7.2-7.15.amzn1         amzn-main    157 k
 python27-dateutil           noarch 2.1-1.3.amzn1            amzn-main     92 k
 python27-docutils           noarch 0.11-1.15.amzn1          amzn-main    1.9 M
 python27-imaging            x86_64 1.1.6-19.9.amzn1         amzn-main    428 k
 python27-jinja2             noarch 2.7.2-2.15.amzn1         amzn-main    899 k
 python27-jmespath           noarch 0.7.1-1.9.amzn1          amzn-main     41 k
 python27-jsonpatch          noarch 1.2-2.5.amzn1            amzn-main     15 k
 python27-jsonpointer        noarch 1.0-3.4.amzn1            amzn-main    9.0 k
 python27-markupsafe         x86_64 0.11-4.6.amzn1           amzn-main     26 k
 python27-ply                noarch 3.4-3.12.amzn1           amzn-main    158 k
 python27-pyasn1             noarch 0.1.7-2.9.amzn1          amzn-updates 112 k
 python27-requests           noarch 1.2.3-5.10.amzn1         amzn-main     94 k
 python27-rsa                noarch 3.1.2-4.8.amzn1          amzn-updates  72 k
 python27-six                noarch 1.8.0-1.23.amzn1         amzn-main     31 k
 python27-urllib3            noarch 1.8.2-1.5.amzn1          amzn-main     98 k

Transaction Summary
================================================================================
Install   29 Packages (+25 Dependent packages)
Upgrade  117 Packages

Total download size: 142 M
Is this ok [y/d/N]: Exiting on user command
Your transaction was saved, rerun it with:
 yum load-transaction /tmp/yum_save_tx.2015-12-01.00-17.xL6JPH.yumtx
# Helper function
function error_exit {
    /opt/aws/bin/cfn-signal -e 1 -r "$1" --stack Foodies-master-zqy       --resource AppServer --region us-west-2
    exit 1
}
# Run cfn-init (see AWS::CloudFormation::Init)
/opt/aws/bin/cfn-init -s Foodies-master-zqy -r AppServer   --region us-west-2 || error_exit 'Failed to run cfn-init'
# Don't require tty to run sudo
sed -i 's/ requiretty/ !requiretty/' /etc/sudoers
function user_sudo {
    sudo -u ec2-user bash -lc "$*"
}
# Update alternatives
alternatives --set ruby /usr/bin/ruby2.1 || error_exit 'Failed ruby2.1 default'
# Install bundler only after the alternatives have been set.
gem install bundle || error_exit 'Failed to install bundle'
Successfully installed bundler-1.11.0.pre.1
Successfully installed bundle-0.0.1
Parsing documentation for bundle-0.0.1
Installing ri documentation for bundle-0.0.1
Parsing documentation for bundler-1.11.0.pre.1
Installing ri documentation for bundler-1.11.0.pre.1
Done installing documentation for bundle, bundler after 8 seconds
2 gems installed
# Update user's path if it hasn't been set already
echo "export PATH=/usr/local/bin:\$PATH" >> /home/ec2-user/.bashrc
# Change to the app directory
cd /home/ec2-user/app
# Add environment variables to ec2-user's .bashrc
export RAILS_ENV=production
echo "export RAILS_ENV=production" >> ../.bashrc
echo "export SECRET_KEY_BASE=b801783afb83bb8e614b32ccf6c05c855a927116d92062a75c6ffa61d58c58e62f13eb60cf1a31922c44b7e6a3e8f1809934a93llask938bl" >> ../.bashrc

# Redirect port 80 to port 3000 (ec2-user cannot bind port 80)
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000

# Run the app specific ec2 initialization
if [ -f .ec2_initialize ]; then
    sudo -u ec2-user bash -l .ec2_initialize     || error_exit 'Failed to run .ec2_initialize'
fi
Loaded plugins: priorities, update-motd, upgrade-helper
Resolving Dependencies
--> Running transaction check
---> Package patch.x86_64 0:2.7.1-8.9.amzn1 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package       Arch           Version                   Repository         Size
================================================================================
Installing:
 patch         x86_64         2.7.1-8.9.amzn1           amzn-main         113 k

Transaction Summary
================================================================================
Install  1 Package

Total download size: 113 k
Installed size: 203 k
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : patch-2.7.1-8.9.amzn1.x86_64                                 1/1 
  Verifying  : patch-2.7.1-8.9.amzn1.x86_64                                 1/1 

Installed:
  patch.x86_64 0:2.7.1-8.9.amzn1                                                

Complete!
Loaded plugins: priorities, update-motd, upgrade-helper
Existing lock /var/run/yum.pid: another copy is running as pid 2220.
Another app is currently holding the yum lock; waiting for it to exit...
  The other application is: yum
    Memory :  38 M RSS (253 MB VSZ)
    Started: Tue Dec  1 00:18:53 2015 - 00:01 ago
    State  : Running, pid: 2220
Resolving Dependencies
--> Running transaction check
---> Package sqlite-devel.x86_64 0:3.7.17-6.13.amzn1 will be installed
--> Processing Dependency: sqlite = 3.7.17-6.13.amzn1 for package: sqlite-devel-3.7.17-6.13.amzn1.x86_64
--> Running transaction check
---> Package sqlite.x86_64 0:3.7.17-4.11.amzn1 will be updated
---> Package sqlite.x86_64 0:3.7.17-6.13.amzn1 will be an update
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package            Arch         Version                  Repository       Size
================================================================================
Installing:
 sqlite-devel       x86_64       3.7.17-6.13.amzn1        amzn-main       111 k
Updating for dependencies:
 sqlite             x86_64       3.7.17-6.13.amzn1        amzn-main       412 k

Transaction Summary
================================================================================
Install  1 Package
Upgrade             ( 1 Dependent package)

Total download size: 523 k
Downloading packages:
--------------------------------------------------------------------------------
Total                                              7.7 MB/s | 523 kB  00:00     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Updating   : sqlite-3.7.17-6.13.amzn1.x86_64                              1/3 
  Installing : sqlite-devel-3.7.17-6.13.amzn1.x86_64                        2/3 
  Cleanup    : sqlite-3.7.17-4.11.amzn1.x86_64                              3/3 
  Verifying  : sqlite-3.7.17-6.13.amzn1.x86_64                              1/3 
  Verifying  : sqlite-devel-3.7.17-6.13.amzn1.x86_64                        2/3 
  Verifying  : sqlite-3.7.17-4.11.amzn1.x86_64                              3/3 

Installed:
  sqlite-devel.x86_64 0:3.7.17-6.13.amzn1                                       

Dependency Updated:
  sqlite.x86_64 0:3.7.17-6.13.amzn1                                             

Complete!
Loaded plugins: priorities, update-motd, upgrade-helper
Existing lock /var/run/yum.pid: another copy is running as pid 2247.
Another app is currently holding the yum lock; waiting for it to exit...
  The other application is: yum
    Memory :  37 M RSS (252 MB VSZ)
    Started: Tue Dec  1 00:18:58 2015 - 00:01 ago
    State  : Running, pid: 2247
Resolving Dependencies
--> Running transaction check
---> Package ImageMagick.x86_64 0:6.7.8.9-10.18.amzn1 will be installed
--> Processing Dependency: libtiff.so.5(LIBTIFF_4.0)(64bit) for package: ImageMagick-6.7.8.9-10.18.amzn1.x86_64
--> Processing Dependency: libgs.so.8()(64bit) for package: ImageMagick-6.7.8.9-10.18.amzn1.x86_64
--> Processing Dependency: libXt.so.6()(64bit) for package: ImageMagick-6.7.8.9-10.18.amzn1.x86_64
--> Processing Dependency: libltdl.so.7()(64bit) for package: ImageMagick-6.7.8.9-10.18.amzn1.x86_64
--> Processing Dependency: libtiff.so.5()(64bit) for package: ImageMagick-6.7.8.9-10.18.amzn1.x86_64
--> Processing Dependency: libwmflite-0.2.so.7()(64bit) for package: ImageMagick-6.7.8.9-10.18.amzn1.x86_64
--> Processing Dependency: libjasper.so.1()(64bit) for package: ImageMagick-6.7.8.9-10.18.amzn1.x86_64
--> Running transaction check
---> Package ghostscript.x86_64 0:8.70-19.23.amzn1 will be installed
--> Processing Dependency: urw-fonts >= 1.1 for package: ghostscript-8.70-19.23.amzn1.x86_64
--> Processing Dependency: ghostscript-fonts for package: ghostscript-8.70-19.23.amzn1.x86_64
--> Processing Dependency: libcairo.so.2()(64bit) for package: ghostscript-8.70-19.23.amzn1.x86_64
--> Processing Dependency: libcups.so.2()(64bit) for package: ghostscript-8.70-19.23.amzn1.x86_64
--> Processing Dependency: libcupsimage.so.2()(64bit) for package: ghostscript-8.70-19.23.amzn1.x86_64
---> Package jasper-libs.x86_64 0:1.900.1-16.9.amzn1 will be installed
---> Package libXt.x86_64 0:1.1.4-6.1.9.amzn1 will be installed
--> Processing Dependency: libX11 >= 1.5.99.902 for package: libXt-1.1.4-6.1.9.amzn1.x86_64
---> Package libtiff.x86_64 0:4.0.3-20.20.amzn1 will be installed
--> Processing Dependency: libjbig.so.2.0()(64bit) for package: libtiff-4.0.3-20.20.amzn1.x86_64
---> Package libtool-ltdl.x86_64 0:2.4.2-20.4.8.3.31.amzn1 will be installed
---> Package libwmf-lite.x86_64 0:0.2.8.4-41.11.amzn1 will be installed
--> Running transaction check
---> Package cairo.x86_64 0:1.12.14-6.8.amzn1 will be installed
--> Processing Dependency: libpixman-1.so.0()(64bit) for package: cairo-1.12.14-6.8.amzn1.x86_64
--> Processing Dependency: libGL.so.1()(64bit) for package: cairo-1.12.14-6.8.amzn1.x86_64
---> Package cups-libs.x86_64 1:1.4.2-67.21.amzn1 will be installed
--> Processing Dependency: libgnutls.so.26(GNUTLS_1_4)(64bit) for package: 1:cups-libs-1.4.2-67.21.amzn1.x86_64
--> Processing Dependency: libgnutls.so.26()(64bit) for package: 1:cups-libs-1.4.2-67.21.amzn1.x86_64
--> Processing Dependency: libavahi-client.so.3()(64bit) for package: 1:cups-libs-1.4.2-67.21.amzn1.x86_64
--> Processing Dependency: libavahi-common.so.3()(64bit) for package: 1:cups-libs-1.4.2-67.21.amzn1.x86_64
---> Package ghostscript-fonts.noarch 0:5.50-23.2.7.amzn1 will be installed
---> Package jbigkit-libs.x86_64 0:2.0-11.4.amzn1 will be installed
---> Package libX11.x86_64 0:1.5.0-4.10.amzn1 will be updated
---> Package libX11.x86_64 0:1.6.0-2.2.12.amzn1 will be an update
--> Processing Dependency: libX11-common = 1.6.0-2.2.12.amzn1 for package: libX11-1.6.0-2.2.12.amzn1.x86_64
---> Package urw-fonts.noarch 0:2.4-10.7.amzn1 will be installed
--> Running transaction check
---> Package avahi-libs.x86_64 0:0.6.25-12.17.amzn1 will be installed
---> Package gnutls.x86_64 0:2.8.5-18.14.amzn1 will be installed
---> Package libX11-common.x86_64 0:1.5.0-4.10.amzn1 will be updated
---> Package libX11-common.x86_64 0:1.6.0-2.2.12.amzn1 will be an update
---> Package mesa-libGL.x86_64 0:10.1.2-2.32.amzn1 will be installed
--> Processing Dependency: mesa-dri-drivers(x86-64) = 10.1.2-2.32.amzn1 for package: mesa-libGL-10.1.2-2.32.amzn1.x86_64
--> Processing Dependency: libdrm >= 2.4.24-1 for package: mesa-libGL-10.1.2-2.32.amzn1.x86_64
--> Processing Dependency: libXdamage.so.1()(64bit) for package: mesa-libGL-10.1.2-2.32.amzn1.x86_64
--> Processing Dependency: libXfixes.so.3()(64bit) for package: mesa-libGL-10.1.2-2.32.amzn1.x86_64
--> Processing Dependency: libXxf86vm.so.1()(64bit) for package: mesa-libGL-10.1.2-2.32.amzn1.x86_64
--> Processing Dependency: libdrm.so.2()(64bit) for package: mesa-libGL-10.1.2-2.32.amzn1.x86_64
--> Processing Dependency: libglapi.so.0()(64bit) for package: mesa-libGL-10.1.2-2.32.amzn1.x86_64
---> Package pixman.x86_64 0:0.32.4-4.11.amzn1 will be installed
--> Running transaction check
---> Package libXdamage.x86_64 0:1.1.3-4.7.amzn1 will be installed
---> Package libXfixes.x86_64 0:5.0.1-2.1.8.amzn1 will be installed
---> Package libXxf86vm.x86_64 0:1.1.3-2.1.9.amzn1 will be installed
---> Package libdrm.x86_64 0:2.4.52-4.12.amzn1 will be installed
--> Processing Dependency: libpciaccess.so.0()(64bit) for package: libdrm-2.4.52-4.12.amzn1.x86_64
---> Package mesa-dri-drivers.x86_64 0:10.1.2-2.32.amzn1 will be installed
--> Processing Dependency: mesa-dri1-drivers >= 7.11-6 for package: mesa-dri-drivers-10.1.2-2.32.amzn1.x86_64
--> Processing Dependency: mesa-dri-filesystem(x86-64) for package: mesa-dri-drivers-10.1.2-2.32.amzn1.x86_64
--> Running transaction check
---> Package libpciaccess.x86_64 0:0.13.1-4.1.11.amzn1 will be installed
---> Package mesa-dri-filesystem.x86_64 0:10.1.2-2.32.amzn1 will be installed
---> Package mesa-dri1-drivers.x86_64 0:7.11-8.7.amzn1 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package               Arch     Version                    Repository      Size
================================================================================
Installing:
 ImageMagick           x86_64   6.7.8.9-10.18.amzn1        amzn-updates   2.5 M
Installing for dependencies:
 avahi-libs            x86_64   0.6.25-12.17.amzn1         amzn-main       64 k
 cairo                 x86_64   1.12.14-6.8.amzn1          amzn-main      739 k
 cups-libs             x86_64   1:1.4.2-67.21.amzn1        amzn-main      364 k
 ghostscript           x86_64   8.70-19.23.amzn1           amzn-main      8.5 M
 ghostscript-fonts     noarch   5.50-23.2.7.amzn1          amzn-main      634 k
 gnutls                x86_64   2.8.5-18.14.amzn1          amzn-main      399 k
 jasper-libs           x86_64   1.900.1-16.9.amzn1         amzn-main      157 k
 jbigkit-libs          x86_64   2.0-11.4.amzn1             amzn-main       47 k
 libXdamage            x86_64   1.1.3-4.7.amzn1            amzn-main       19 k
 libXfixes             x86_64   5.0.1-2.1.8.amzn1          amzn-main       18 k
 libXt                 x86_64   1.1.4-6.1.9.amzn1          amzn-main      185 k
 libXxf86vm            x86_64   1.1.3-2.1.9.amzn1          amzn-main       17 k
 libdrm                x86_64   2.4.52-4.12.amzn1          amzn-main      140 k
 libpciaccess          x86_64   0.13.1-4.1.11.amzn1        amzn-main       26 k
 libtiff               x86_64   4.0.3-20.20.amzn1          amzn-main      434 k
 libtool-ltdl          x86_64   2.4.2-20.4.8.3.31.amzn1    amzn-main       51 k
 libwmf-lite           x86_64   0.2.8.4-41.11.amzn1        amzn-updates    69 k
 mesa-dri-drivers      x86_64   10.1.2-2.32.amzn1          amzn-main      9.4 M
 mesa-dri-filesystem   x86_64   10.1.2-2.32.amzn1          amzn-main       18 k
 mesa-dri1-drivers     x86_64   7.11-8.7.amzn1             amzn-main      4.4 M
 mesa-libGL            x86_64   10.1.2-2.32.amzn1          amzn-main      141 k
 pixman                x86_64   0.32.4-4.11.amzn1          amzn-main      283 k
 urw-fonts             noarch   2.4-10.7.amzn1             amzn-main      3.2 M
Updating for dependencies:
 libX11                x86_64   1.6.0-2.2.12.amzn1         amzn-main      748 k
 libX11-common         x86_64   1.6.0-2.2.12.amzn1         amzn-main      230 k

Transaction Summary
================================================================================
Install  1 Package  (+23 Dependent packages)
Upgrade             (  2 Dependent packages)

Total download size: 33 M
Downloading packages:
--------------------------------------------------------------------------------
Total                                               12 MB/s |  33 MB  00:02     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : mesa-dri-filesystem-10.1.2-2.32.amzn1.x86_64                1/28 
  Installing : jasper-libs-1.900.1-16.9.amzn1.x86_64                       2/28 
  Installing : libpciaccess-0.13.1-4.1.11.amzn1.x86_64                     3/28 
  Installing : libdrm-2.4.52-4.12.amzn1.x86_64                             4/28 
  Installing : ghostscript-fonts-5.50-23.2.7.amzn1.noarch                  5/28 
  Installing : gnutls-2.8.5-18.14.amzn1.x86_64                             6/28 
  Installing : avahi-libs-0.6.25-12.17.amzn1.x86_64                        7/28 
  Installing : urw-fonts-2.4-10.7.amzn1.noarch                             8/28 
  Installing : libtool-ltdl-2.4.2-20.4.8.3.31.amzn1.x86_64                 9/28 
  Installing : pixman-0.32.4-4.11.amzn1.x86_64                            10/28 
  Updating   : libX11-common-1.6.0-2.2.12.amzn1.x86_64                    11/28 
  Updating   : libX11-1.6.0-2.2.12.amzn1.x86_64                           12/28 
  Installing : libXt-1.1.4-6.1.9.amzn1.x86_64                             13/28 
  Installing : libXfixes-5.0.1-2.1.8.amzn1.x86_64                         14/28 
  Installing : libXdamage-1.1.3-4.7.amzn1.x86_64                          15/28 
  Installing : libXxf86vm-1.1.3-2.1.9.amzn1.x86_64                        16/28 
  Installing : mesa-dri-drivers-10.1.2-2.32.amzn1.x86_64                  17/28 
  Installing : mesa-libGL-10.1.2-2.32.amzn1.x86_64                        18/28 
  Installing : mesa-dri1-drivers-7.11-8.7.amzn1.x86_64                    19/28 
  Installing : cairo-1.12.14-6.8.amzn1.x86_64                             20/28 
  Installing : jbigkit-libs-2.0-11.4.amzn1.x86_64                         21/28 
  Installing : libtiff-4.0.3-20.20.amzn1.x86_64                           22/28 
  Installing : 1:cups-libs-1.4.2-67.21.amzn1.x86_64                       23/28 
  Installing : ghostscript-8.70-19.23.amzn1.x86_64                        24/28 
  Installing : libwmf-lite-0.2.8.4-41.11.amzn1.x86_64                     25/28 
  Installing : ImageMagick-6.7.8.9-10.18.amzn1.x86_64                     26/28 
  Cleanup    : libX11-1.5.0-4.10.amzn1.x86_64                             27/28 
  Cleanup    : libX11-common-1.5.0-4.10.amzn1.x86_64                      28/28 
  Verifying  : 1:cups-libs-1.4.2-67.21.amzn1.x86_64                        1/28 
  Verifying  : libXt-1.1.4-6.1.9.amzn1.x86_64                              2/28 
  Verifying  : libwmf-lite-0.2.8.4-41.11.amzn1.x86_64                      3/28 
  Verifying  : jasper-libs-1.900.1-16.9.amzn1.x86_64                       4/28 
  Verifying  : libdrm-2.4.52-4.12.amzn1.x86_64                             5/28 
  Verifying  : libX11-1.6.0-2.2.12.amzn1.x86_64                            6/28 
  Verifying  : jbigkit-libs-2.0-11.4.amzn1.x86_64                          7/28 
  Verifying  : cairo-1.12.14-6.8.amzn1.x86_64                              8/28 
  Verifying  : libtiff-4.0.3-20.20.amzn1.x86_64                            9/28 
  Verifying  : mesa-dri-filesystem-10.1.2-2.32.amzn1.x86_64               10/28 
  Verifying  : libX11-common-1.6.0-2.2.12.amzn1.x86_64                    11/28 
  Verifying  : pixman-0.32.4-4.11.amzn1.x86_64                            12/28 
  Verifying  : libtool-ltdl-2.4.2-20.4.8.3.31.amzn1.x86_64                13/28 
  Verifying  : mesa-dri1-drivers-7.11-8.7.amzn1.x86_64                    14/28 
  Verifying  : libXdamage-1.1.3-4.7.amzn1.x86_64                          15/28 
  Verifying  : urw-fonts-2.4-10.7.amzn1.noarch                            16/28 
  Verifying  : mesa-dri-drivers-10.1.2-2.32.amzn1.x86_64                  17/28 
  Verifying  : avahi-libs-0.6.25-12.17.amzn1.x86_64                       18/28 
  Verifying  : gnutls-2.8.5-18.14.amzn1.x86_64                            19/28 
  Verifying  : libXfixes-5.0.1-2.1.8.amzn1.x86_64                         20/28 
  Verifying  : ghostscript-fonts-5.50-23.2.7.amzn1.noarch                 21/28 
  Verifying  : ImageMagick-6.7.8.9-10.18.amzn1.x86_64                     22/28 
  Verifying  : ghostscript-8.70-19.23.amzn1.x86_64                        23/28 
  Verifying  : libXxf86vm-1.1.3-2.1.9.amzn1.x86_64                        24/28 
  Verifying  : mesa-libGL-10.1.2-2.32.amzn1.x86_64                        25/28 
  Verifying  : libpciaccess-0.13.1-4.1.11.amzn1.x86_64                    26/28 
  Verifying  : libX11-common-1.5.0-4.10.amzn1.x86_64                      27/28 
  Verifying  : libX11-1.5.0-4.10.amzn1.x86_64                             28/28 

Installed:
  ImageMagick.x86_64 0:6.7.8.9-10.18.amzn1                                      

Dependency Installed:
  avahi-libs.x86_64 0:0.6.25-12.17.amzn1                                        
  cairo.x86_64 0:1.12.14-6.8.amzn1                                              
  cups-libs.x86_64 1:1.4.2-67.21.amzn1                                          
  ghostscript.x86_64 0:8.70-19.23.amzn1                                         
  ghostscript-fonts.noarch 0:5.50-23.2.7.amzn1                                  
  gnutls.x86_64 0:2.8.5-18.14.amzn1                                             
  jasper-libs.x86_64 0:1.900.1-16.9.amzn1                                       
  jbigkit-libs.x86_64 0:2.0-11.4.amzn1                                          
  libXdamage.x86_64 0:1.1.3-4.7.amzn1                                           
  libXfixes.x86_64 0:5.0.1-2.1.8.amzn1                                          
  libXt.x86_64 0:1.1.4-6.1.9.amzn1                                              
  libXxf86vm.x86_64 0:1.1.3-2.1.9.amzn1                                         
  libdrm.x86_64 0:2.4.52-4.12.amzn1                                             
  libpciaccess.x86_64 0:0.13.1-4.1.11.amzn1                                     
  libtiff.x86_64 0:4.0.3-20.20.amzn1                                            
  libtool-ltdl.x86_64 0:2.4.2-20.4.8.3.31.amzn1                                 
  libwmf-lite.x86_64 0:0.2.8.4-41.11.amzn1                                      
  mesa-dri-drivers.x86_64 0:10.1.2-2.32.amzn1                                   
  mesa-dri-filesystem.x86_64 0:10.1.2-2.32.amzn1                                
  mesa-dri1-drivers.x86_64 0:7.11-8.7.amzn1                                     
  mesa-libGL.x86_64 0:10.1.2-2.32.amzn1                                         
  pixman.x86_64 0:0.32.4-4.11.amzn1                                             
  urw-fonts.noarch 0:2.4-10.7.amzn1                                             

Dependency Updated:
  libX11.x86_64 0:1.6.0-2.2.12.amzn1  libX11-common.x86_64 0:1.6.0-2.2.12.amzn1 

Complete!

# Add gems needed on production
echo -e "
gem 'therubyracer', platforms: :ruby " >> Gemfile
echo -e "
gem 'mysql2', '~> 0.3.13', platforms: :ruby " >> Gemfile
echo -e "
gem 'therubyrhino', platforms: :jruby " >> Gemfile
echo -e "
gem 'activerecord-jdbc-adapter', platforms: :jruby " >> Gemfile
echo -e "
gem 'multi_json'" >> Gemfile

# Run the remaining commands as the ec2-user in the app directory
user_sudo bundle install --without test development || error_exit 'Failed to install bundle'
Fetching gem metadata from https://rubygems.org/............
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
Resolving dependencies.......
Installing rake 10.4.2
Installing CFPropertyList 2.3.1
Installing i18n 0.7.0
Installing json 1.8.3 with native extensions
Installing minitest 5.8.2
Installing thread_safe 0.3.5
Installing builder 3.2.2
Installing erubis 2.7.0
Installing mini_portile 0.6.2
Installing rack 1.6.4
Installing mime-types 2.6.2
Installing arel 6.0.3
Installing execjs 2.6.0
Installing uuidtools 2.1.4
Installing bcrypt 3.1.10 with native extensions
Installing sass 3.4.19
Using bundler 1.11.0.pre.1
Installing coffee-script-source 1.9.1.1
Installing thor 0.19.1
Installing orm_adapter 0.5.0
Installing excon 0.45.3
Installing formatador 0.2.5
Installing net-ssh 2.9.2
Installing multi_json 1.11.2
Installing ipaddress 0.8.0
Installing inflecto 0.0.2
Installing libv8 3.16.14.13
Installing mysql2 0.3.20 with native extensions
Installing nested_form 0.3.2
Installing newrelic_rpm 3.14.0.305
Installing ref 2.0.0
Installing tilt 2.0.1
Installing sqlite3 1.3.11 with native extensions
Installing fission 0.5.0
Installing faker 1.5.0
Installing rdoc 4.2.0
Installing tzinfo 1.2.2
Installing nokogiri 1.6.6.2 with native extensions
Installing rack-test 0.6.3
Installing warden 1.2.3
Installing sprockets 3.4.0
Installing mail 2.6.3
Installing autoprefixer-rails 6.0.3
Installing uglifier 2.7.2
Installing coffee-script 2.4.1
Installing net-scp 1.2.1
Installing therubyracer 0.12.2 with native extensions
Installing sdoc 0.4.1
Installing activesupport 4.2.4
Installing loofah 2.0.3
Installing aws-sdk 1.34.0
Installing bootstrap-sass 3.3.5.1
Installing fog-core 1.30.0
Installing rails-deprecated_sanitizer 1.0.3
Installing globalid 0.3.6
Installing activemodel 4.2.4
Installing climate_control 0.0.3
Installing jbuilder 2.3.2
Installing rails-html-sanitizer 1.0.2
Installing fog-xml 0.1.2
Installing fog-json 1.0.1
Installing fog-local 0.2.1
Installing fog-vmfusion 0.1.0
Installing rails-dom-testing 1.0.7
Installing activejob 4.2.4
Installing activerecord 4.2.4
Installing cocaine 0.5.7
Installing fog-atmos 0.1.0
Installing fog-ecloud 0.1.1
Installing fog-profitbricks 0.0.2
Installing fog-terremark 0.1.0
Installing fog-voxel 0.1.0
Installing fog-aws 0.3.0
Installing fog-brightbox 0.7.1
Installing fog-google 0.0.5
Installing fog-powerdns 0.1.1
Installing fog-radosgw 0.0.4
Installing fog-riakcs 0.1.0
Installing fog-sakuracloud 1.0.1
Installing fog-serverlove 0.1.2
Installing fog-softlayer 0.4.6
Installing fog-storm_on_demand 0.1.1
Installing actionview 4.2.4
Installing acts-as-taggable-on 3.5.0
Installing paperclip 4.2.1
Installing fog 1.30.0
Installing actionpack 4.2.4
Installing actionmailer 4.2.4
Installing railties 4.2.4
Installing sprockets-rails 2.3.3
Installing simple_form 3.2.0
Installing coffee-rails 4.1.0
Installing responders 2.1.0
Installing jquery-rails 4.0.5
Installing rails 4.2.4
Installing sass-rails 5.0.4
Installing turbolinks 2.5.3
Installing devise 3.5.2
Installing jquery-turbolinks 2.1.0
Bundle complete! 28 Gemfile dependencies, 99 gems now installed.
Gems in the groups test and development were not installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
Post-install message from rdoc:
Depending on your version of ruby, you may need to install ruby rdoc/ri data:

<= 1.8.6 : unsupported
 = 1.8.7 : gem install rdoc-data; rdoc-data --install
 = 1.9.1 : gem install rdoc-data; rdoc-data --install
>= 1.9.2 : nothing to do! Yay!
Post-install message from acts-as-taggable-on:
When upgrading

Re-run the migrations generator

    rake acts_as_taggable_on_engine:install:migrations

This will create any new migrations and skip existing ones
Version 3.5.0 has a migration for mysql adapter
# Create the database and run the migrations (try up to 10x)
loop=10
while [ $loop -gt 0 ]; do
  user_sudo rake db:create db:migrate
  if [ $? -eq 0 ]; then
    loop=-1
  else
    sleep 6
    loop=$(expr $loop - 1)
  fi
done
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:6: warning: already initialized constant Psych::ClassLoader::BIG_DECIMAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:6: warning: previous definition of BIG_DECIMAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:7: warning: already initialized constant Psych::ClassLoader::COMPLEX
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:7: warning: previous definition of COMPLEX was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:8: warning: already initialized constant Psych::ClassLoader::DATE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:8: warning: previous definition of DATE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:9: warning: already initialized constant Psych::ClassLoader::DATE_TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:9: warning: previous definition of DATE_TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:10: warning: already initialized constant Psych::ClassLoader::EXCEPTION
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:10: warning: previous definition of EXCEPTION was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:11: warning: already initialized constant Psych::ClassLoader::OBJECT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:11: warning: previous definition of OBJECT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:12: warning: already initialized constant Psych::ClassLoader::PSYCH_OMAP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:12: warning: previous definition of PSYCH_OMAP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:13: warning: already initialized constant Psych::ClassLoader::PSYCH_SET
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:13: warning: previous definition of PSYCH_SET was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:14: warning: already initialized constant Psych::ClassLoader::RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:14: warning: previous definition of RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:15: warning: already initialized constant Psych::ClassLoader::RATIONAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:15: warning: previous definition of RATIONAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:16: warning: already initialized constant Psych::ClassLoader::REGEXP
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:16: warning: previous definition of REGEXP was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:17: warning: already initialized constant Psych::ClassLoader::STRUCT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:17: warning: previous definition of STRUCT was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:18: warning: already initialized constant Psych::ClassLoader::SYMBOL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:18: warning: previous definition of SYMBOL was here
/usr/share/ruby/vendor_ruby/2.1/psych/class_loader.rb:64: warning: already initialized constant Psych::ClassLoader::CACHE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/class_loader.rb:64: warning: previous definition of CACHE was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:8: warning: already initialized constant Psych::ScalarScanner::TIME
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:8: warning: previous definition of TIME was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:11: warning: already initialized constant Psych::ScalarScanner::FLOAT
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:11: warning: previous definition of FLOAT was here
/usr/share/ruby/vendor_ruby/2.1/psych/scalar_scanner.rb:17: warning: already initialized constant Psych::ScalarScanner::INTEGER
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/scalar_scanner.rb:17: warning: previous definition of INTEGER was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:12: warning: already initialized constant Psych::Nodes::Stream::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:12: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:15: warning: already initialized constant Psych::Nodes::Stream::UTF8
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:15: warning: previous definition of UTF8 was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:18: warning: already initialized constant Psych::Nodes::Stream::UTF16LE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:18: warning: previous definition of UTF16LE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/stream.rb:21: warning: already initialized constant Psych::Nodes::Stream::UTF16BE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/stream.rb:21: warning: previous definition of UTF16BE was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:42: warning: already initialized constant Psych::Nodes::Sequence::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:42: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:45: warning: already initialized constant Psych::Nodes::Sequence::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:45: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/sequence.rb:48: warning: already initialized constant Psych::Nodes::Sequence::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/sequence.rb:48: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:9: warning: already initialized constant Psych::Nodes::Scalar::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:9: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:12: warning: already initialized constant Psych::Nodes::Scalar::PLAIN
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:12: warning: previous definition of PLAIN was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:15: warning: already initialized constant Psych::Nodes::Scalar::SINGLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:15: warning: previous definition of SINGLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:18: warning: already initialized constant Psych::Nodes::Scalar::DOUBLE_QUOTED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:18: warning: previous definition of DOUBLE_QUOTED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:21: warning: already initialized constant Psych::Nodes::Scalar::LITERAL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:21: warning: previous definition of LITERAL was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/scalar.rb:24: warning: already initialized constant Psych::Nodes::Scalar::FOLDED
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/scalar.rb:24: warning: previous definition of FOLDED was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:16: warning: already initialized constant Psych::Nodes::Mapping::ANY
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:16: warning: previous definition of ANY was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:19: warning: already initialized constant Psych::Nodes::Mapping::BLOCK
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:19: warning: previous definition of BLOCK was here
/usr/share/ruby/vendor_ruby/2.1/psych/nodes/mapping.rb:22: warning: already initialized constant Psych::Nodes::Mapping::FLOW
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/nodes/mapping.rb:22: warning: previous definition of FLOW was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/visitor.rb:10: warning: already initialized constant Psych::Visitors::Visitor::DISPATCH
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/visitor.rb:10: warning: previous definition of DISPATCH was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:26: warning: already initialized constant Psych::Handler::OPTIONS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:26: warning: previous definition of OPTIONS was here
/usr/share/ruby/vendor_ruby/2.1/psych/handler.rb:29: warning: already initialized constant Psych::Handler::EVENTS
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/handler.rb:29: warning: previous definition of EVENTS was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:386: warning: already initialized constant Psych::Visitors::YAMLTree::NULL
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:386: warning: previous definition of NULL was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:387: warning: already initialized constant Psych::Visitors::YAMLTree::BINARY_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:387: warning: previous definition of BINARY_RANGE was here
/usr/share/ruby/vendor_ruby/2.1/psych/visitors/yaml_tree.rb:388: warning: already initialized constant Psych::Visitors::YAMLTree::WS_RANGE
/usr/share/ruby/gems/2.1/gems/psych-2.0.5/lib/psych/visitors/yaml_tree.rb:388: warning: previous definition of WS_RANGE was here
rake aborted!
Bundler::GemRequireError: There was an error while trying to load the gem 'faker'.
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:80:in `rescue in block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:76:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
TypeError: superclass mismatch for class Mark
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `block in require'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/ec2-user/.gem/ruby/2.1/gems/activesupport-4.2.4/lib/active_support/dependencies.rb:274:in `require'
/home/ec2-user/.gem/ruby/2.1/gems/faker-1.5.0/lib/faker.rb:5:in `<top (required)>'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:77:in `block (2 levels) in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:72:in `block in require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `each'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler/runtime.rb:61:in `require'
/usr/local/share/ruby/gems/2.1/gems/bundler-1.11.0.pre.1/lib/bundler.rb:99:in `require'
/home/ec2-user/app/config/application.rb:7:in `<top (required)>'
/home/ec2-user/app/Rakefile:4:in `<top (required)>'
(See full trace by running task with --trace)
expr $loop - 1)
expr $loop - 1
if [ $loop -eq 0 ]; then
  error_exit 'Failed to execute database migration'
fi
Dec 01 00:24:18 cloud-init[1659]: util.py[WARNING]: Failed running /var/lib/cloud/instance/scripts/part-001 [1]
Dec 01 00:24:18 cloud-init[1659]: cc_scripts_user.py[WARNING]: Failed to run module scripts-user (scripts in /var/lib/cloud/instance/scripts)
Dec 01 00:24:18 cloud-init[1659]: util.py[WARNING]: Running scripts-user (<module 'cloudinit.config.cc_scripts_user' from '/usr/lib/python2.6/site-packages/cloudinit/config/cc_scripts_user.pyc'>) failed
Cloud-init v. 0.7.2 finished at Tue, 01 Dec 2015 00:24:18 +0000. Datasource DataSourceEc2.  Up 531.54 seconds
ci-info: +Authorized keys from /home/ec2-user/.ssh/authorized_keys for user ec2-user+

ci-info:  Keytype                 Fingerprint (md5)                 Options  Comment 

ci-info:  ssh-rsa  a7:0c:b2:53:ea:32:26:10:19:f5:37:4b:30:45:d1:b9     -     Foodies 

ec2: 
ec2: #############################################################
ec2: -----BEGIN SSH HOST KEY FINGERPRINTS-----
ec2: 1024 81:e5:5b:6e:91:12:bd:1f:e0:f6:cd:12:e4:06:da:1a  root@ip-172-31-46-5 (DSA)
ec2: 256 4b:fa:3b:1d:05:1a:2b:b6:f6:b4:53:cf:e2:4d:4a:e8  root@ip-172-31-46-5 (ECDSA)
ec2: 2048 b3:08:ba:a5:6a:1a:a8:d3:f0:bd:ba:94:41:3b:fc:65   (RSA1)
ec2: 2048 0b:db:0f:10:58:26:73:ce:62:97:70:8b:81:76:44:10  root@ip-172-31-46-5 (RSA)
ec2: -----END SSH HOST KEY FINGERPRINTS-----
ec2: #############################################################
-----BEGIN SSH HOST KEY KEYS-----
ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBOi8gf/JEdX36r+KS1c5oZVmxK+wSkQZKJhSYeopPz5R1lBTAflGouHMlEEbjniCZwXgB4SYwIBKlb2fY6VpJbc= root@ip-172-31-46-5
2048 65537 28154622625339124142811987625848339564362575850385185379524826479404730342377339177240503659084514647019917818757536858787431517783882534572926225435767451695591803331720858014020047466112275920213789063106652873442904899784319412850944516022083993497431038170819719214705991803520751288438213159137268899879925885294719255322684070849559314549062113593531653588343944413823671705312704141716712697643679766839244604870822327978070669201466714072300387289243895987050353657332266139813038586257372711141239806729014588547105482054596228225737777062520333156380071241010923618464492535260348757754074537317548331337819 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDhSErcia2j+HmQrSLoOTylt5d25bll3dCznxAPsz6vHifJuHSdr58vVv/y3MyjNqmaFutQVFPQQ5Q6AMNSOwn4vkhGSR0l+gCV78Gq5+Uun+xE8pfc67gPkNnI8QWMjCdmb6MluqinBQVVJnZ5OedIXoRu/Ha3HUneX8nfDuLl5fm3q3eIp1oYLa3xcaoKkc4gSZKcEIJW2KpHAnyQGelvudPFJgBpofA7YhrTWVpphx1oGk/Mss1amlsDa6pJucwUvQolXb/xMtW8vCkT0KOQbJ5nWq/9H1S775ckmauTUuoZLlkxVXX3uv+mTMhd6lqt/0ud0EQgHlEU21Nwwa9F root@ip-172-31-46-5
-----END SSH HOST KEY KEYS-----
```