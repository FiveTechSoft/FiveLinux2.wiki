* **Video explaining how to install Harbour on** [Ubuntu and Mint](https://drive.google.com/file/d/11MqcY6BsM_IGJAA1wf9s3GnJeElcXKc_/view).

* **Download the binary '.deb' file from** [here](https://drive.google.com/file/d/1iXusQLHQ-tPq72DkpN-ToBvbPC5JfMyn/view?usp=sharing):

* **How to build. Detailed installation process**:
  *  ~$ _sudo apt update_
  *  ~$ _sudo apt install gcc_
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
     *    ~$ _HB_INSTALL_PREFIX=/home/userName/harbour/tests/_
     *    ~$ _export HB_INSTALL_PREFIX_
     *    ~$ _PATH=$PATH:$HB_INSTALL_PREFIX/bin_
     *    ~$ _export PATH_
     *    ~$ _LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HB_INSTALL_PREFIX/bin_
     *    ~$ _export LD_LIBRARY_PATH_
       *  **Environment variables**:
          *  ~$ _gedit .bashrc_
             *  **Add the following lines to the hidden 'bashrc' file**:
                 * _export HB_PATH=/usr/src/harbour_
                 * _export HB_ARCHITECTURE=linux_
                 * _export HB_COMPILER=gcc_
                 * _export HB_GT_LIB=gtcrs_
                 * _export HB_MULTI_GT=yes_
                 * _export HB_PREF=hb_
                 * _export HB_BIN_INSTALL=$HB_PATH/bin_
                 * _export HB_LIB_INSTALL=$HB_PATH/lib_
                 * _export HB_INC_INSTALL=$HB_PATH/incl_ude_
                 * _export PATH=$HB_PATH/bin:$PATH_
  *  **Create the following symbolic links**:
     *    ~$ _mv harbour-core harbour_
     *    ~$ _cd harbour/lib_
     *    ~/harbour/lib$ _ln -s libharbour.so.3.2.0 libharbour.so_
     *    ~/harbour/lib$ _ln -s libharbour.so.3.2.0 libharbour.so.3.2_
  *  **Do the following**:
     *    ~/harbour/lib$ _cd .._
     *    ~/harbour$ _sudo make install_
     *    ~/harbour$ _harbour -build_

![image](https://user-images.githubusercontent.com/91391996/155883772-a89010d3-2100-44d1-94b6-20e309912931.png)
