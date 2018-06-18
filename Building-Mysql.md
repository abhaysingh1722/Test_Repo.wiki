## Building MySQL

Below versions of MySQL are available in respective distributions at the time creation of these build instructions:

*    Ubuntu (16.04, 18.04) has `5.7.22`  
*    SLES 11 SP4 has `5.5.59`
*    RHEL 6.9 has `5.1.73`

The instructions provided below specify the steps to build MySQL version 8.0.11 on Linux on IBM Z for the following distributions:
*	RHEL (6.9, 7.3, 7.4, 7.5)
*	SLES (11 SP4, 12 SP2, 12 SP3)
*   Ubuntu (16.04, 18.04)

More information on MySQL is available at https://www.mysql.com and the source code can be downloaded from https://github.com/mysql/mysql-server.git.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building MySQL

### Obtain pre-built dependencies

* RHEL 6.9
  ```shell
  sudo yum install git gcc gcc-c++ make cmake bison ncurses-devel util-linux tar zip wget zlib-devel bzip2.s390x libtool.s390x
  ```

* RHEL (7.3, 7.4, 7.5)
  ```shell
  sudo yum install git gcc gcc-c++ make cmake bison ncurses-devel perl-Data-Dumper curl wget hostname
  ```

* SLES 11 SP4 - _(Additional support packages are needed to update cmake)_
  ```shell
  sudo zypper install git gcc5 gcc5-c++ make cmake bison ncurses-devel util-linux tar zip wget glibc-devel-32bit zlib-devel cpp gawk wget-openssl1 curl-openssl1
  sudo ln -s /usr/bin/gcc-5 /usr/bin/gcc
  sudo ln -s /usr/bin/g++-5 /usr/bin/g++
  sudo ln -s /usr/bin/gcc /usr/bin/cc
  ```

* SLES (12 SP2, 12 SP3)
  ```shell
  sudo zypper install git gcc gcc-c++ make cmake bison ncurses-devel wget tar net-tools
  ```

* Ubuntu (16.04, 18.04)
  ```shell
  sudo apt-get install -y git make cmake gcc g++ libncurses5-dev bison openssl libssl-dev
  ```  
  
  
### Dependency Build - GCC 4.8.2 and cmake 3.3.0  

#### Install GCC 4.8.2 by building from source. (Required on RHEL 6.9 only)

* Download the GCC source code, then extract it.

  ```shell
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
  bunzip2  gcc-4.8.2.tar.bz2
  tar xvf gcc-4.8.2.tar
  ```

* Download the prerequisites needed for GCC.

    ```shell
    cd gcc-4.8.2/
    ./contrib/download_prerequisites
    mkdir build
    cd build
    ```

* Configure the Makefile. Then Make and Install the utility.

  ```shell
  ../configure --disable-multilib --disable-checking --enable-languages=c,c++ --enable-multiarch --enable-shared --enable-threads=posix --without-included-gettext --with-system-zlib --prefix=/opt/gcc4.8
  make
  sudo make install
  ```

* Set the environment variable.

  ```shell
  export PATH=/opt/gcc4.8/bin:$PATH
  export LD_LIBRARY_PATH=/opt/gcc4.8/lib64/
  ```

* Confirm the version of `GCC`

  ```shell
  gcc --version
  ```

  
####  Build OpenSSL (For Rhel and Sles Only)
  ```shell
	cd /source_root/
	git clone git://github.com/openssl/openssl.git
	cd openssl
	git checkout OpenSSL_1_0_2l	 
	./config --prefix=/usr --openssldir=/usr/local/openssl shared
	make
	sudo make install
  ```
  
  
  
#### Update cmake to version 3.3.0 by building from source. (Required on SLES 11 SP4 only)

* _[Optional]_ Check the version of any existing `cmake` executable.

  ```shell
  which cmake
  $(which cmake) --version
  ```
  _**Note:** A `cmake` at version 2.6.3 or later should be usable without upgrade._

* Download the cmake source code, then extract it

  ```shell
  cd /<source_root>/
  wget http://www.cmake.org/files/v3.3/cmake-3.3.0.tar.gz
  tar xzf cmake-3.3.0.tar.gz
  ```

* Bootstrap to configure the Makefile. Then Make and Install the utility

  ```shell
  cd cmake-3.3.0
  ./bootstrap --prefix=/usr
  gmake
  sudo gmake install
  ```
  _**Note:** To place `cmake` in the standard SLES location use `./bootstrap --prefix=/usr`._

* Confirm the location and version of the upgraded `cmake`

  ```shell
  which cmake
  $(which cmake) --version
  ```

### Product Build - MySQL

#### 1. Download the MySQL source code from Github

```shell
cd /<source_root>/
git clone git://github.com/mysql/mysql-server.git
```

#### 2. Move into the ` mysql-server` sub-directory, and checkout 5.7.22

```shell
cd mysql-server
git branch
git checkout tags/mysql-8.0.11
```

#### 3. Configure and Build the MySQL

* RHEL 6.9

  ```shell
  cmake -DCMAKE_C_COMPILER=/opt/gcc4.8/bin/gcc -DCMAKE_CXX_COMPILER=/opt/gcc4.8/bin/g++ -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  gmake
  ```

* RHEL (7.3, 7.4, 7.5)

  ```shell
  cmake . -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  gmake
  ```

* SLES 11 SP4

  ```shell
  wget --no-check-certificate https://superb-sea2.dl.sourceforge.net/project/boost/boost/1.59.0/boost_1_59_0.tar.gz
  tar xzf boost_1_59_0.tar.gz
  cmake -DCMAKE_C_COMPILER=/usr/bin/cc -DCMAKE_CXX_COMPILER=/usr/bin/g++ -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  gmake
  ```

* SLES (12 SP2, 12 SP3)

  ```shell
  wget http://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.tar.gz
  tar xzf boost_1_59_0.tar.gz
  cmake . -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  gmake
  ```
  
* Ubuntu (16.04, 18.04)

  ```shell
  cmake . -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  make 
  ```  
  

#### 4. _[Optional]_ Run unit tests

The testing should take only a few seconds.

* RHEL (6.9, 7.3, 7.4, 7.5) and SLES (11 SP4, 12 SP2, 12 SP3)

  ```shell
  gmake test
  ```

* Ubuntu (16.04, 18.04)

  ```shell
  make test
  ```
  
  
#### 5. Install MySQL into the standard location

* RHEL (7.3, 7.4, 7.5) and SLES (11 SP4, 12 SP2, 12 SP3)

  ```shell
  sudo gmake install
  ```

* RHEL 6.9

  ```shell
  sudo gmake install -e LD_LIBRARY_PATH=/opt/gcc4.8/lib64/
  ```

* Ubuntu (16.04, 18.04)

  ```shell
  sudo make install
  ```  
  
  
### _[Optional]_ Post installation Setup and Testing

  Refer http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html for the post installation Setup and Testing steps.

### _[Optional]_ Clean up

Remove the ` /<source_root>/` directory to tidy up.

```shell
cd /<source_root>/
cd ..
sudo rm -rf /<source_root>/
```

### References:

https://bugs.mysql.com/bug.php?id=72752 - Explanation of the cmake upgrade for SLES 11.

http://www.mysql.com - MySQL Homepage with definitive Information and Documentation and configuration for non-test environments.
