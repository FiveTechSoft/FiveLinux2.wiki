### < Under construction as of 26/02/2022 >

* **Video explaining how to install Harbour on** [Ubuntu and Mint](https://drive.google.com/file/d/11MqcY6BsM_IGJAA1wf9s3GnJeElcXKc_/view).
* **Detailed installation process**:
  *  1 -> ~$ _sudo apt update_
  *  2 -> ~$ _sudo apt install git_
  *  3 -> ~$ _git clone https://github.com/harbour/core.git harbour-core_
  *  4 -> **Base packages to build/package/test/use Harbour**:
     *    4.1 -> ~$ _sudo apt install libc6-deb_ 
     *    4.2 -> ~$ _sudo apt-get install bash git gcc binutils fakeroot debhelper valgrind upx uncrustify_
  *  5 -> **Packages to compile certain contribs and optional Harbour features**:
     *    5.1  -> ~$ _sudo apt-get install libncurses-dev_
     *    5.2  -> ~$ _sudo apt-get install libslang2-dev OR_
     *    5.3  -> ~$ _sudo apt-get install libslang1-dev_
     *    5.4  -> ~$ _sudo apt-get install libx11-dev_
     *    5.5  -> ~$ _sudo apt-get install libgpm-dev OR_
     *    5.6  -> ~$ _sudo apt-get install libgpmg1-dev_
     *    5.7  -> ~$ _sudo apt-get install liballegro4.2-dev_
     *    5.8  -> ~$ _sudo apt-get install libcairo2-dev_
     *    5.9  -> ~$ _sudo apt-get install libcups2-dev_
     *    5.10 -> ~$ _sudo apt-get install libcurl4-openssl-dev OR_
     *    5.11 -> ~$ _sudo apt-get install libcurl4-gnutls-dev_
     *    5.12 -> ~$ _sudo apt-get install firebird2.1-dev OR_
     *    5.13 -> ~$ _sudo apt-get install libfirebird2.0-dev_
     *    5.14 -> ~$ _sudo apt-get install libfreeimage-dev_
     *    5.15 -> ~$ _sudo apt-get install libgd2-xpm-dev OR_
     *    5.16 -> ~$ _sudo apt-get install libgd-xpm-dev_
     *    5.17 -> ~$ _sudo apt-get install libgs-dev_
     *    5.18 -> ~$ _sudo apt-get install libmagic-dev_
     *    5.19 -> ~$ _sudo apt-get install libmysqlclient15-dev_
     *    5.20 -> ~$ _sudo apt-get install unixodbc-dev_
     *    5.21 -> ~$ _sudo apt-get install libpq-dev_
     *    5.22 -> ~$ _sudo apt-get install libqt5-dev_
  *  6 -> **To override locally hosted sources**:
     *    6.1 -> ~$ _sudo apt-get install libbz2-dev_
     *    6.2 -> ~$ _sudo apt-get install zlib1g-dev_
     *    6.3 -> ~$ _sudo apt-get install libpcre3-dev_
     *    6.4 -> ~$ _sudo apt-get install libsqlite3-dev_
     *    6.5 -> ~$ _sudo apt-get install libexpat1-dev_
  * TO BE CONTINUED...