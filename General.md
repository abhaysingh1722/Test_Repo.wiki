## Building Ansible

Below versions of Ansible are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu (16.04, 18.04) has ` 2.6.1`

Latest Ubuntu(16.04, 18.04) builds are available in a PPA [here](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu).  

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) version 2.6.1 on Linux on IBM Z for the following distributions:
* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP3)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Ansible

#### 1.1) Install dependencies  

* RHEL (6.9)

   ```shell
    sudo yum install -y git wget tar svn bzip2 unzip gcc make which autoconf net-tools ssh python-setuptools sqlite-devel openldap-devel libxslt-devel openssl-devel libffi-devel openssl systemd-devel systemd ncurses-devel bzip2-devel  zlib zlib-devel systemd-devel patch xz
   ```

* RHEL (7.3, 7.4, 7.5)

   ```shell
    sudo yum install -y git wget tar svn bzip2 unzip gcc python-devel make which autoconf net-tools ssh python-setuptools python-lxml python-ldap sqlite-devel openldap-devel libxslt-devel openssl-devel libffi-devel openssl systemd-devel python-memcached systemd ncurses-devel bzip2-devel  zlib zlib-devel systemd-devel patch systemd-python.s390x patch libxml2-python.s390x
   ```
   
* SLES (12 SP3)
   ```shell
    sudo zypper install -y git tar bzip2 unzip python-devel make which autoconf net-tools wget python-setuptools python-lxml python-ldap libxslt-devel gcc openssl libopenssl-devel libffi-devel python-xml patch ncurses ncurses-devel
   ```

* SLES (11 SP4)
   ```shell
    sudo zypper install -y git tar bzip2 unzip make autoconf net-tools wget wget-openssl1 curl-openssl1 libxslt-devel gcc openssl libopenssl-devel libffi-devel patch ncurses ncurses-devel xz python-setuptools awk automake libtool
   ```
	*  Build OpenSSL
       ```bash	
		cd /source_root/
		git clone git://github.com/openssl/openssl.git
		cd openssl
		git checkout OpenSSL_1_0_2l	 
		./config --prefix=/usr --openssldir=/usr/local/openssl shared
		make
		sudo make install
         ```
    *  Build curl
       ```bash	
		cd /source_root/
		git clone git://github.com/curl/curl.git
		cd curl
		git checkout curl-7_52_1
		./buildconf 
		./configure --prefix=/usr/local --with-ssl --disable-shared
		make && sudo make install
		export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib64
		export PATH=/usr/local/bin:$PATH
         ```
    *  Generate ca-bundle.crt for curl
       ```bash	
		echo insecure >> $HOME/.curlrc
		wget https://raw.githubusercontent.com/curl/curl/curl-7_53_0/lib/mk-ca-bundle.pl
		perl mk-ca-bundle.pl -k
		export SSL_CERT_FILE=`pwd`/ca-bundle.crt
		rm  $HOME/.curlrc
         ```
  	*  Set the Environment variables
	   ```bash
	    export LDFLAGS="-L/usr/local/lib/"
        export LD_LIBRARY_PATH="/usr/local/lib/"
        export CPPFLAGS="-I/usr/local/include -I/usr/local/include/openssl"
		 ```
		 
*  Install Python (RHEL and SLES)
   
    Python >2.6 is required for build and tests. But upgrading Python on RHEL breaks system tools like yum. So we will install Python from source in `/usr/local`. Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).
    After installing Python in /usr/local, set the newly installed Python as default.
   
    ```
    export PATH=/usr/local/bin:$PATH
    sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python 10
    sudo /usr/sbin/update-alternatives --display python
    python -V
    ``` 
	

#### 1.2) In order to install certain Python modules for Ansible later on, *pip* is required:
   
* RHEL 
   ```bash
    sudo env PATH=$PATH python -m ensurepip
    sudo env PATH=$PATH pip install --upgrade pip
   ```	        

* SLES 
   ```shell   
    sudo python -m ensurepip
    sudo python -m pip install --upgrade pip
   ```   
		
## Step 2: Installation

#### 2.1) Run this command

* RHEL and SLES

   ```shell 
      sudo env PATH=$PATH pip install ansible
   ```


## References
https://github.com/ansible/ansible

https://pypi.org/project/ansible/