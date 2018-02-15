### Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:   

*  RHEL 6.9 has `5.3.3-49`
*  RHEL (7.1, 7.2, 7.3, 7.4) has `5.4.16-42`
*  SLES 11 SP4 has `5.3.17`
*  Ubuntu (16.04) has `v7.0.22`
*  Ubuntu (17.10) has `v7.1.11`

The instructions provided below specify the steps to build PHP v7.2.1 on Linux on IBM Z for the following distributions: 

*	RHEL (6.9, 7.1, 7.2, 7.3, 7.4)  
*	SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)  
*	Ubuntu (16.04, 17.10)

_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing PHP
#### 1) Install dependencies
	
* RHEL 6.9
   ```
     sudo yum install autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdbi libjpeg-turbo-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openldap-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel unixODBC-devel vim wget tar
    ```
   
* RHEL (7.1, 7.2, 7.3, 7.4)
   ```
     sudo yum install autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-devel libjpeg-devel openldap-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel unixODBC-devel vim wget
    ```
   
* SLES 11 SP4
   ```
     sudo zypper install autoconf automake bzip2 cyrus-sasl-devel flex freetype2-devel gawk gcc gcc-c++ gdbm-devel git gmp-devel groff libbz2-devel libdb-4_5-devel libjpeg-devel libpng-devel libxml2-devel libxslt-devel make pkg-config pcre-devel readline-devel tar unixODBC-devel vim wget xorg-x11-libXpm-devel xz zlib-devel network-autoconfig sysconfig tar
    ```
   
* SLES (12, 12 SP1, 12 SP2, 12 SP3)
   ```
     sudo zypper install autoconf automake flex bison bzip2 cyrus-sasl-devel freetype2-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-4_8-devel libcurl-devel libjpeg62-devel libmysqlclient-devel libopenssl-devel libpng16-compat-devel libpng16-devel libpq5 libtool libxml2-devel libXpm-devel libxslt-devel make net-snmp-devel openldap2-devel pcre-devel pkg-config postgresql94-devel readline-devel unixODBC-devel vim wget
    ```

* Ubuntu (16.04, 17.10)
   ```
     sudo apt-get update && \
     sudo apt-get install autoconf automake bison flex gcc git libbz2-dev libcurl4-gnutls-dev libdb-dev libfreetype6-dev libgdbm-dev libgmp3-dev libjpeg-dev libldap2-dev libmysqlclient-dev libpcre3-dev libpng-dev libpq-dev libreadline-dev libsasl2-dev libsnmp-dev libssl-dev libtool-bin libxml2-dev libxpm-dev libxslt1-dev libzip-dev make openssl pkg-config re2c snmp-mibs-downloader unixodbc-dev vim
    ```
   	
* Build Additional Dependencies (SLES 11 SP4 only)
   
   	* Libtool 2.4.6
   		
   		```
   		cd /<source_root> 
   		wget http://ftpmirror.gnu.org/libtool/libtool-2.4.6.tar.gz
		tar -xvf libtool-2.4.6.tar.gz
		cd libtool-2.4.6
		./configure --prefix=/usr/local && make
		sudo make install
   		```
   	
   	* Bison-2.7.1
   		
   		```
   		cd /<source_root> 
   		wget http://ftp.gnu.org/gnu/bison/bison-2.7.1.tar.gz
		tar zxf bison-2.7.1.tar.gz
		cd bison-2.7.1
		./configure --prefix=/usr/local && make
		sudo make install
   		```
		
	* CMake 3.7.2 
   		
   		```
   		cd /<source_root>
		wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
		tar xzf cmake-3.7.2.tar.gz
		cd cmake-3.7.2
		./configure --prefix=/usr/local
		make && sudo make install
		```	
   	
   	* Openssl-fips 2.0.13
   		
   		```
   		cd /<source_root> 
		wget https://www.openssl.org/source/old/fips/openssl-fips-2.0.13.tar.gz
		tar zxf openssl-fips-2.0.13.tar.gz
		cd openssl-fips-2.0.13
		./config no-asm && make
		sudo make install
   		```
   	
   	* Openssl 1.0.2j
   		
   		```
   		cd /<source_root> 
		wget https://www.openssl.org/source/old/1.0.2/openssl-1.0.2j.tar.gz
		tar zxf openssl-1.0.2j.tar.gz
		cd openssl-1.0.2j
		./config fips --prefix=/usr/local --openssldir=/usr/local/etc shared zlib
		make depend && make
		sudo make install
   		```
   	
   	* Openldap2 2.4.41
   		
   		```
   		cd /<source_root> 
		wget http://www.openldap.org/software/download/OpenLDAP/openldap-release/openldap-2.4.41.tgz
		tar zxf openldap-2.4.41.tgz
		cd openldap-2.4.41
		./configure --prefix=/usr/local --sysconfdir=/usr/local/etc --disable-slapd
		make depend && make
		sudo make install
   		```
   	
   	* Curl 7.52.1
   		
   		```
   		cd /<source_root> 
		git clone https://github.com/curl/curl.git
		cd curl
		git checkout curl-7_52_1
		./buildconf 
		./configure --prefix=/usr/local --with-ssl
		make && sudo make install
   		```
   	
   	* Net-snmp 5.7.3
   		
   		```
   		cd /<source_root> 
		wget https://sourceforge.net/projects/net-snmp/files/net-snmp/5.7.3/net-snmp-5.7.3.tar.gz
		tar zxf net-snmp-5.7.3.tar.gz
		cd net-snmp-5.7.3
		./configure --prefix=/usr/local --with-perl-modules --disable-agent --with-default-snmp-version="3" --with-sys-contact="@@no.where" --with-sys-location="Unknown" --with-logfile="/var/log/snmpd.log" --with-persistent-directory="/var/net-snmp"
		make && sudo make install
   		```
   	
   	* Posgresql 9.4.11
   		
   		```
   		cd /<source_root>
		wget https://ftp.postgresql.org/pub/source/v9.4.11/postgresql-9.4.11.tar.gz
		tar zxf postgresql-9.4.11.tar.gz
		cd postgresql-9.4.11
		./configure --prefix=/usr/local --enable-thread-safety
		make && sudo make install
   		```
   	
   	* Mysqlclient 5.6.38
   		
   		```
   		cd /<source_root> 
		wget http://ftp.kaist.ac.kr/mysql/Downloads/MySQL-5.6/mysql-5.6.38.tar.gz
		tar zxf mysql-5.6.38.tar.gz
		cd mysql-5.6.38
		cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DINSTALL_INCLUDEDIR=/usr/local/include/mysql -DSYSCONFDIR=/usr/local/etc/mysql -DWITHOUT_SERVER=ON -DWITH_SSL=system
		make && sudo make install
   		```

* Build `autoconf v2.69` (SLES 11 SP4 & RHEL 6.9 only)

```shell
        wget https://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz
        tar xvf autoconf-2.69.tar.gz
        cd autoconf-2.69
        ./configure
        make && sudo make install
```
#### 2) Get the source code

```
cd /<source_root>
git clone https://github.com/php/php-src.git
cd php-src
git checkout tags/php-7.2.1
```
#####  Applying following patch 
Update `ext/mbstring/oniguruma/src/regint.h`

```diff
@@ -528,7 +528,7 @@ typedef int AbsAddrType;
 typedef int LengthType;
 typedef int RepeatNumType;
 typedef int MemNumType;
-typedef short int StateCheckNumType;
+typedef int StateCheckNumType;
 typedef void* PointerType;
```
Update `ext/pcntl/pcntl.c`
```diff
@@ -775,7 +775,7 @@ PHP_FUNCTION(pcntl_wifexited)
               return;
        }

-       if (WIFEXITED(status_word))
+       if (WIFEXITED((int)status_word))
                RETURN_TRUE;
 #endif
        RETURN_FALSE;
@@ -793,7 +793,7 @@ PHP_FUNCTION(pcntl_wifstopped)
               return;
        }

-       if (WIFSTOPPED(status_word))
+       if (WIFSTOPPED((int)status_word))
                RETURN_TRUE;
 #endif
        RETURN_FALSE;
@@ -811,7 +811,7 @@ PHP_FUNCTION(pcntl_wifsignaled)
               return;
        }

-       if (WIFSIGNALED(status_word))
+       if (WIFSIGNALED((int)status_word))
                RETURN_TRUE;
 #endif
        RETURN_FALSE;
@@ -828,7 +828,7 @@ PHP_FUNCTION(pcntl_wifcontinued)
               return;
        }

-       if (WIFCONTINUED(status_word))
+       if (WIFCONTINUED((int)status_word))
                RETURN_TRUE;
 #endif
        RETURN_FALSE;
@@ -846,8 +846,7 @@ PHP_FUNCTION(pcntl_wexitstatus)
        if (zend_parse_parameters(ZEND_NUM_ARGS(), "l", &status_word) == FAILURE) {
               return;
        }
-
-       RETURN_LONG(WEXITSTATUS(status_word));
+       RETURN_LONG(WEXITSTATUS((int)status_word));
 #else
        RETURN_FALSE;
 #endif
@@ -865,7 +864,7 @@ PHP_FUNCTION(pcntl_wtermsig)
               return;
        }

-       RETURN_LONG(WTERMSIG(status_word));
+       RETURN_LONG(WTERMSIG((int)status_word));
 #else
        RETURN_FALSE;
 #endif
@@ -883,7 +882,7 @@ PHP_FUNCTION(pcntl_wstopsig)
               return;
        }

-       RETURN_LONG(WSTOPSIG(status_word));
+       RETURN_LONG(WSTOPSIG((int)status_word));
 #else
        RETURN_FALSE;
 #endif
```
Update `ext/standard/streamsfuncs.c`
```diff
@@ -1627,7 +1627,7 @@ PHP_FUNCTION(stream_isatty)
 {
        zval *zsrc;
        php_stream *stream;
-       zend_long fileno;
+       php_socket_t fileno;

        ZEND_PARSE_PARAMETERS_START(1, 1)
```
Update `main/php_globals.h`
```diff
@@ -106,7 +106,7 @@ struct _php_core_globals {
        HashTable rfc1867_protected_variables;

        short connection_status;
-       short ignore_user_abort;
+       zend_bool ignore_user_abort;

        unsigned char header_is_being_sent;
```


#### 3) Symlink LDAP libraries and GMP header

* RHEL (6.9, 7.1, 7.2, 7.3, 7.4) 
   
    ```
    sudo ln -sf /usr/lib64/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib64/liblber.so /usr/lib/liblber.so
    sudo ln -sf /usr/include/gmp-s390x.h /usr/include/gmp.h
    ``` 

* SLES (12, 12 SP1, 12 SP2, 12 SP3)
   
    ```
    sudo ln -sf /usr/lib64/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib64/liblber.so /usr/lib/liblber.so
    ``` 

* Ubuntu (16.04, 17.10)
   
    ```
    sudo ln -sf /usr/lib/s390x-linux-gnu/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib/s390x-linux-gnu/liblber.so /usr/lib/liblber.so
    sudo ln -sf /usr/include/s390x-linux-gnu/gmp.h /usr/include/gmp.h
    ```

#### 4) Build PHP

#### a. Without mcrypt and intl extensions:

  * CLI and CGI SAPIs only

   	```
   	cd /<source_root>/php-src
   	./buildconf --force
   	./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
	make clean
	make -j$(cat /proc/cpuinfo | grep processor | wc -l)
	```

  * CLI, CGI SAPIs, and Apache HTTP Server

	##### Install Apache with development headers

 	* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
    
    	```
    	sudo yum install httpd httpd-devel
    	```
   
 	* SLES 11 SP4 (Build Apache HTTP Server 2.4.25)
    
    	```
    	sudo zypper install libexpat-devel
    	cd /<source_root>
		wget http://archive.apache.org/dist/httpd/httpd-2.4.25.tar.gz
		tar zxf httpd-2.4.25.tar.gz
		cd httpd-2.4.25/srclib
		git clone https://github.com/apache/apr.git
		cd apr
		./buildconf
		./configure --prefix=/usr/local
		make && sudo make install
		cd /<source_root>/httpd-2.4.25
		./buildconf
		./configure --prefix=/usr/local --enable-authnz-fcgi --enable-mods-shared="all cgi" --enable-mpms-shared=all --with-ssl
		make && sudo make install
		sudo chown -R wwwrun:www /srv/www
   	 	```
 	
 	* SLES (12, 12 SP1, 12 SP2, 12 SP3)
    
    	```
    	sudo zypper install apache2 apache2-devel which w3m
   	 	```
   
 	* Ubuntu (16.04,  17.10)
    
    	```
    	sudo apt-get install apache2 apache2-dev
    	```
		
    ##### Build with apxs2

 	_**Note:**_ In the ./configure command below, replace `<user>` with _**apache**_ for RHEL (6.9, 7.1, 7.2, 7.3, 7.4) or with _**www-data**_ for SLES (12, 12 SP1, 12 SP2, 12 SP3) and Ubuntu (16.04,  17.10)

 	* RHEL (6.9, 7.1, 7.2, 7.3, 7.4) and Ubuntu (16.04,  17.10)
   		
   		```
   		cd /<source_root>/php-src
   		./buildconf --force
   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
   		```
	
 	* SLES 11 SP4
   		
   		```
   		cd /<source_root>/php-src
   		./buildconf --force
 		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2=/usr/local/bin/apxs --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=www --with-fpm-user=wwwrun --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
   		```
 	
 	* SLES (12, 12 SP1, 12 SP2, 12 SP3)
   		
   		```
   		cd /<source_root>/php-src
   		./buildconf --force
   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2=/usr/bin/apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
   		```
	
	* All Distributions
 	
 		```
   		make clean
   		make -j$(cat /proc/cpuinfo | grep processor | wc -l)
   		```

#### b. With mcrypt and intl extensions (certain distributions may require to download and install third parties source packages as well as rpm packages from fedora repositories)
   	
* Install extensions dependencies

   	* RHEL (7.1, 7.2, 7.3, 7.4)
   	
   		```
		sudo yum install libicu-devel
   		```
		
   	* SLES 11 SP4
   	
   		```
		cd /<source_root>
   		wget http://sourceforge.net/projects/mcrypt/files/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz
   		tar -xzvf libmcrypt-2.5.8.tar.gz
   		cd libmcrypt-2.5.8
   		./configure
   		make && sudo make install
   		```
   	
   	* SLES (12, 12 SP1, 12 SP2, 12 SP3)
   	
   		```
		sudo zypper install libicu-devel
   		```
	
	* Ubuntu (16.04,  17.10)
   	
   		```
   		sudo apt-get install libicu-dev libmcrypt-dev
   		```	

* Install libmcrypt and libmcrypt-devel (RHEL (6.9, 7.1, 7.2, 7.3,7.4) and SLES (12, 12 SP1, 12 SP2, 12 SP3) only)
   
   	```
	cd /<source_root>
   	wget ftp://rpmfind.net/linux/fedora-secondary/releases/25/Everything/s390x/os/Packages/l/libmcrypt-2.5.8-18.fc24.s390x.rpm
   	wget ftp://rpmfind.net/linux/fedora-secondary/releases/25/Everything/s390x/os/Packages/l/libmcrypt-devel-2.5.8-18.fc24.s390x.rpm
   	sudo rpm -ivh libmcrypt-2.5.8-18.fc24.s390x.rpm
   	sudo rpm -ivh libmcrypt-devel-2.5.8-18.fc24.s390x.rpm
   	```
		
* Build ICU (RHEL 6.9 and SLES 11 SP4 only)
   
   	```
   	cd /<source_root>
	wget http://download.icu-project.org/files/icu4c/58.2/icu4c-58_2-src.tgz
	tar zxf icu4c-58_2-src.tgz
	cd icu/source
	./configure --prefix=/usr/local && make
	sudo make install
   	```
   
* Build with the extensions
		
	* CLI and CGI SAPIs only
		
		```
   		cd /<source_root>/php-src
   		./buildconf --force
   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mcrypt --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
   		make clean
   		make -j$(cat /proc/cpuinfo | grep processor | wc -l)
   		```
		
	* CLI, CGI SAPIs, and Apache HTTP Server

	 	##### Install Apache with development headers

	 	* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
	    
	    	```
	    	sudo yum install httpd httpd-devel
	    	```
   
	 	* SLES 11 SP4 (Build Apache HTTP Server 2.4.25)
    
    		```
    		sudo zypper install libexpat-devel
    		cd /<source_root>
			wget http://archive.apache.org/dist/httpd/httpd-2.4.25.tar.gz
			tar zxf httpd-2.4.25.tar.gz
			cd httpd-2.4.25/srclib
			git clone https://github.com/apache/apr.git
			cd apr
			./buildconf
			./configure --prefix=/usr/local
			make && sudo make install
			cd /<source_root>/httpd-2.4.25
			./buildconf
			./configure --prefix=/usr/local --enable-authnz-fcgi --enable-mods-shared="all cgi" --enable-mpms-shared=all --with-ssl
			make && sudo make install
			sudo chown -R wwwrun:www /srv/www
   	 		```
	 	
	 	* SLES (12, 12 SP1, 12 SP2, 12 SP3)
	    
	    	```
	    	sudo zypper install apache2 apache2-devel which w3m
	    	```
   
	 	* Ubuntu (16.04,  17.10)
	    
	    	```
	    	sudo apt-get install apache2 apache2-dev
	    	```
			
		##### Build with apxs2

	 	_**Note:**_ In the ./configure command below, replace `<user>` with _**apache**_ for RHEL (6.9, 7.1, 7.2, 7.3, 7.4) or with _**www-data**_ for SLES (12, 12 SP1, 12 SP2, 12 SP3) and Ubuntu (16.04,  17.10)

		* RHEL (6.9, 7.1, 7.2, 7.3, 7.4) and Ubuntu (16.04,  17.10)
	   		
	   		```
	   		cd /<source_root>/php-src
	   		./buildconf --force
	   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mcrypt --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
	   		```
		
	 	* SLES 11 SP4
	   		
	   		```
	   		cd /<source_root>/php-src
	   		./buildconf --force
	   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2=/usr/local/bin/apxs --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=www --with-fpm-user=wwwrun --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mcrypt --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
	   		```
	 	
	 	* SLES (12, 12 SP1, 12 SP2, 12 SP3)
	   		
	   		```
	   		cd /<source_root>/php-src
	   		./buildconf --force
	   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp --enable-gd-native-ttf --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2=/usr/bin/apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mcrypt --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
	   		```
		
		* All Distributions
	 	
	 		```
	   		make clean
	   		make -j$(cat /proc/cpuinfo | grep processor | wc -l)
	   		```

#### 5) Run test cases (Optional)

```
make test
```

_**Note:**_ _There are  test case failures, most of which are also observed on Intel x86 platform.  There may be a few cases of `socket send/receive message` having different test results than the expected, but the function works well. These failures can be ignored._
	

#### 6) Install PHP

```
sudo make install
sudo install -m644 php.ini-production /usr/local/etc/php.ini
sudo sed -i 's@php/includes"@&\ninclude_path = ".:/usr/local/lib/php"@' /usr/local/etc/php.ini
```

#### 7) Verify install success
   
```
php -v
```


## Step 2: Configure PHP
#### 1) PHP-FPM
   	
* Modify the file /usr/local/etc/php-fpm.conf.default to set php-fpm pid:

     ```diff
     @@ -14,7 +14,7 @@
     ; Pid file
     ; Note: the default prefix is @EXPANDED_LOCALSTATEDIR@
     ; Default Value: none
     - ;pid = run/php-fpm.pid
     + pid = run/php-fpm.pid

     ; Error log file
     ; If it's set to "syslog", log is sent to syslogd instead of being written
     ```
   
* Execute the following commands:

	```bash
  	sudo mv /usr/local/etc/php-fpm.conf.default /usr/local/etc/php-fpm.conf
  	sudo mv /usr/local/etc/php-fpm.d/www.conf.default /usr/local/etc/php-fpm.d/www.conf
  	```

   * RHEL 6.9 and SLES 11 SP4

     * Modify the file /<source_root>/php-src/sapi/fpm/init.d.php-fpm.in to set php-fpm service environment variables:
			
		```diff
		@@ -10,12 +10,12 @@
		 # Description:       starts the PHP FastCGI Process Manager daemon
		 ### END INIT INFO
 
		- prefix=@prefix@
		- exec_prefix=@exec_prefix@
		+ prefix=/usr/local
		+ exec_prefix=/usr/local
 
		- php_fpm_BIN=@sbindir@/php-fpm
		- php_fpm_CONF=@sysconfdir@/php-fpm.conf
		- php_fpm_PID=@localstatedir@/run/php-fpm.pid
		+ php_fpm_BIN=/usr/local/sbin/php-fpm
		+ php_fpm_CONF=/usr/local/etc/php-fpm.conf
		+ php_fpm_PID=/var/run/php-fpm.pid
		```

     * Execute the following commands:

    	```
   		sudo cp /<source_root>/php-src/sapi/fpm/init.d.php-fpm.in /etc/init.d/php-fpm
		sudo chmod 755 /etc/init.d/php-fpm
    	```
		
		* RHEL 6.9
    		
    		```
   			sudo chkconfig --levels 235 php-fpm on
    		```
		
		* SLES 11 SP4
    		
    		```
   			sudo chkconfig php-fpm on
    		```
		
		* RHEL 6.9 and SLES 11 SP4
    	
    		```
   			sudo /etc/init.d/php-fpm start
    		```
   
   * RHEL (7.1, 7.2, 7.3, 7.4), SLES (12, 12 SP1, 12 SP2, 12 SP3), and Ubuntu (16.04,  17.10)
	
      * Modify the file /<source_root>/php-src/sapi/fpm/php-fpm.service.in to set php-fpm service environment variables:
		
		```diff
		@@ -7,9 +7,9 @@ Description=The PHP FastCGI Process Manager
		 After=network.target
 
		 [Service]
		- Type=@php_fpm_systemd@
		- PIDFile=@EXPANDED_LOCALSTATEDIR@/run/php-fpm.pid
		- ExecStart=@EXPANDED_SBINDIR@/php-fpm --nodaemonize --fpm-config @EXPANDED_SYSCONFDIR@/php-fpm.conf
		+ Type=simple
		+ PIDFile=/var/run/php-fpm.pid
		+ ExecStart=/usr/local/sbin/php-fpm --nodaemonize --fpm-config /usr/local/etc/php-fpm.conf
		 ExecReload=/bin/kill -USR2 $MAINPID
		 PrivateTmp=true  
	
     * Execute the following commands:

		* RHEL (7.1, 7.2, 7.3, 7.4) and Ubuntu (16.04, 17.10)
   			
   			```
   			sudo cp /<source_root>/php-src/sapi/fpm/php-fpm.service.in /lib/systemd/system/php-fpm.service
   			```
		
		* SLES (12, 12 SP1, 12 SP2, 12 SP3)
   			
   			```
   			sudo cp /<source_root>/php-src/sapi/fpm/php-fpm.service.in /usr/lib/systemd/system/php-fpm.service
   			```
		
		* RHEL (7.1, 7.2, 7.3, 7.4), SLES (12, 12 SP1, 12 SP2, 12 SP3), and Ubuntu (16.04, 17.10)
   		
   			```
   	 		sudo systemctl enable php-fpm.service
   			sudo systemctl daemon-reload
   			sudo systemctl start php-fpm.service
   			```
	
#### 2) Zend OPcache
	
* Modify the file /usr/local/etc/php.ini to enable Zend OPcache:
   	
     ```diff
     @@ -1780,6 +1780,7 @@ ldap.max_links = -1
     [opcache]
     ; Determines if Zend OPCache is enabled
     ;opcache.enable=1
     + zend_extension=opcache.so
 
     ; Determines if Zend OPCache is enabled for the CLI version of PHP
     ;opcache.enable_cli=1
     ```		
   	
   _**Note:**_ Execute the command _**php -v**_ to notice the message **with Zend OPcache v7.2.1**


#### 3) Apache if built with PHP
   
   * RHEL (6.9, 7.1, 7.2, 7.3, 7.4) and Ubuntu (16.04, 17.10)

     * Open the file /etc/httpd/conf/httpd.conf on RHEL (6.9, 7.1, 7.2, 7.3, 7.4) or the file /etc/apache2/apache2.conf on Ubuntu (16.04, 17.10) and add the following lines:
   
   		```
   		<FilesMatch \.php$>
   			SetHandler application/x-httpd-php
   		</FilesMatch>
   		```

     * Execute the following commands:

		* RHEL 6.9
		
			```
			sudo service httpd restart
			```
		
		* RHEL (7.1, 7.2, 7.3, 7.4)
   		
   			```
   			sudo systemctl restart httpd
   			```
	
		* Ubuntu (16.04, 17.10)
   		
   			```
   			sudo a2dismod mpm_event
   			sudo a2enmod mpm_prefork
   			sudo systemctl restart apache2
   	 		```
   
   * SLES 11 SP4
   
     * Modify the file /usr/local/conf/httpd.conf as follow:
   	
	    ```diff
	    @@ -145,8 +145,8 @@ LoadModule version_module modules/mod_version.so
         #LoadModule lbmethod_bytraffic_module modules/mod_lbmethod_bytraffic.so
         #LoadModule lbmethod_bybusyness_module modules/mod_lbmethod_bybusyness.so
         #LoadModule lbmethod_heartbeat_module modules/mod_lbmethod_heartbeat.so
        - LoadModule mpm_event_module modules/mod_mpm_event.so
        - #LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
        + #LoadModule mpm_event_module modules/mod_mpm_event.so
        + LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
         #LoadModule mpm_worker_module modules/mod_mpm_worker.so
         LoadModule unixd_module modules/mod_unixd.so
         #LoadModule heartbeat_module modules/mod_heartbeat.so
        @@ -173,6 +173,9 @@ LoadModule dir_module modules/mod_dir.so
         LoadModule alias_module modules/mod_alias.so
         #LoadModule rewrite_module modules/mod_rewrite.so
         LoadModule php7_module        modules/libphp7.so
        + <FilesMatch \.php$>
        +    SetHandler application/x-httpd-php
        + </FilesMatch>
 
         <IfModule unixd_module>
         #
        @@ -183,8 +186,8 @@ LoadModule php7_module        modules/libphp7.so
         # It is usually good practice to create a dedicated user and group for
         # running httpd, as with most system services.
         #
        - User daemon
        - Group daemon
        + User wwwrun
        + Group www
 
         </IfModule>
 
        @@ -238,8 +241,8 @@ ServerAdmin you@example.com
         # documents. By default, all requests are taken from this directory, but
         # symbolic links and aliases may be used to point to other locations.
         #
        - DocumentRoot "/usr/local/htdocs"
        - <Directory "/usr/local/htdocs">
        + DocumentRoot "/srv/www/htdocs"
        + <Directory "/srv/www/htdocs">
         #
         # Possible values for the Options directive are "None", "All",
         # or any combination of:
	    ```
	
     * Execute the following command:
	
	    ```
		sudo /usr/local/bin/apachectl -k start
   	    ```
   
   * SLES (12, 12 SP1, 12 SP2, 12 SP3)

     * Open the file /etc/apache2/httpd.conf and add the following lines:
   
   		```
		LoadModule php7_module /usr/lib64/apache2/libphp7.so
   		<FilesMatch \.php$>
   			SetHandler application/x-httpd-php
   		</FilesMatch>
   	 	```

     * Execute the following commands:
	
	    ```
	    sudo a2enmod mpm_prefork
        sudo systemctl restart apache2
   	    ```
  

## Step 3: Verify if PHP works on Apache HTTP Server
   
* Create the file `info.php` inside the directory _**/var/www/html**_ for RHEL (6.9, 7.1, 7.2, 7.3, 7.4) and Ubuntu (16.04, 17.10) or inside the directory _**/srv/www/htdocs**_ for SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3) and add the following lines:
   
   	```
   	<?php
       phpinfo();
  	?>
   	```
   	
   * Execute the following commands:

     * RHEL 6.9
   	
   		```
   		sudo service httpd restart
   		```
	
     * RHEL (7.1, 7.2, 7.3, 7.4)
   	
   		```
   		sudo systemctl restart httpd
  		```
   
     * SLES 11 SP4
	
		```
		sudo /usr/local/bin/apachectl -k stop
		sudo /usr/local/bin/apachectl -k start
		```
   	
     * SLES (12, 12 SP1, 12 SP2, 12 SP3) and Ubuntu (16.04, 17.10)
   	
   		```
   		sudo systemctl restart apache2
  		```
	
   * Access http://IP-address/info.php to see PHP and Apache HTTP Server information


### References: 

  [PHP Website](https://www.php.net/)  	
  [PHP Wiki](https://wiki.php.net)  
  [PHP Source Code](https://github.com/php/php-src)