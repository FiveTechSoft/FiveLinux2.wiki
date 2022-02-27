### < Under construction as of 26/02/2022 >

* **Video explaining how to install Harbour on** [Ubuntu and Mint](https://drive.google.com/file/d/11MqcY6BsM_IGJAA1wf9s3GnJeElcXKc_/view).
* **How to build. Detailed installation process**:
  *  ~$ _sudo apt update_
  *  ~$ _sudo apt install gcc_
  *  ~$ _sudo apt install git_
  *  ~$ _sudo apt install mc_
  *  ~$ _sudo apt install git_
  *  ~$ _git clone https://github.com/harbour/core.git harbour-core_
  *  **Base packages to build/package/test/use Harbour**:
     *    ~$ _sudo apt install libc6-deb_ 
     *    ~$ _sudo apt-get install bash git gcc binutils fakeroot debhelper valgrind upx uncrustify_
  *  **Packages to compile certain contribs and optional Harbour features**:
     *    ~$ _sudo apt-get install libncurses-dev_
     *    ~$ _sudo apt-get install libslang2-dev OR_
     *    ~$ _sudo apt-get install libslang1-dev_
     *    ~$ _sudo apt-get install libx11-dev_
     *    ~$ _sudo apt-get install libgpm-dev OR_
     *    ~$ _sudo apt-get install libgpmg1-dev_
     *    ~$ _sudo apt-get install liballegro4.2-dev_
     *    ~$ _sudo apt-get install libcairo2-dev_
     *    ~$ _sudo apt-get install libcups2-dev_
     *    ~$ _sudo apt-get install libcurl4-openssl-dev OR_
     *    ~$ _sudo apt-get install libcurl4-gnutls-dev_
     *    ~$ _sudo apt-get install firebird2.1-dev OR_
     *    ~$ _sudo apt-get install libfirebird2.0-dev_
     *    ~$ _sudo apt-get install libfreeimage-dev_
     *    ~$ _sudo apt-get install libgd2-xpm-dev OR_
     *    ~$ _sudo apt-get install libgd-xpm-dev_
     *    ~$ _sudo apt-get install libgs-dev_
     *    ~$ _sudo apt-get install libmagic-dev_
     *    ~$ _sudo apt-get install libmysqlclient15-dev_
     *    ~$ _sudo apt-get install unixodbc-dev_
     *    ~$ _sudo apt-get install libpq-dev_
     *    ~$ _sudo apt-get install libqt5-dev_
  *  **To override locally hosted sources**:
     *    ~$ _sudo apt-get install libbz2-dev_
     *    ~$ _sudo apt-get install zlib1g-dev_
     *    ~$ _sudo apt-get install libpcre3-dev_
     *    ~$ _sudo apt-get install libsqlite3-dev_
     *    ~$ _sudo apt-get install libexpat1-dev_
  *  **Harbour paths**:
     *    ~$ HB_INSTALL_PREFIX=/home/userName/harbour/tests/
     *    ~$ export HB_INSTALL_PREFIX
     *    ~$ PATH=$PATH:$HB_INSTALL_PREFIX/bin
     *    ~$ export PATH
     *    ~$ LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HB_INSTALL_PREFIX/bin
     *    ~$ export LD_LIBRARY_PATH
       *  **Environment variables**:
          *  ~$ gedit .bashrc
             *  **Add the following lines to the hidden 'bashrc' file**:
                 * export HB_PATH=/usr/src/harbour
                 * export HB_ARCHITECTURE=linux
                 * export HB_COMPILER=gcc
                 * export HB_GT_LIB=gtcrs
                 * export HB_MULTI_GT=yes
                 * export HB_PREF=hb
                 * export HB_BIN_INSTALL=$HB_PATH/bin
                 * export HB_LIB_INSTALL=$HB_PATH/lib
                 * export HB_INC_INSTALL=$HB_PATH/include
                 * export PATH=$HB_PATH/bin:$PATH
  *  **Create the following symbolic links**:
     *    ~$ cd harbour/lib
     *    ~/harbour/lib$ 

  * TO BE CONTINUED...