*  **Environment variables**:
    *  ~$ _sudo apt install gedit -y_
    *  ~$ _gedit .bashrc_
      * **Add the following lines to the end of the file**:
        * _export HB_PATH=/home/afs3/harbour_ # replace afs3 with your user name.
        * _export HB_ARCHITECTURE=linux_
        * _export HB_COMPILER=gcc_
        * _export HB_GT_LIB=gtcrs_
        * _export HB_MULTI_GT=yes_
        * _export HB_PREF=hb_
        * _export HB_BIN_INSTALL=$HB_PATH/bin_
        * _export HB_LIB_INSTALL=$HB_PATH/lib_
        * _export HB_INC_INSTALL=$HB_PATH/include_
        * _export PATH=$HB_PATH/bin:$PATH_
    * ~$ source .bashrc
    * ~$ sudo mkdir /usr/local/share/doc
    * ~$ sudo mkdir /usr/local/share/doc/harbour
    * Download <a href="https://github.com/FiveTechSoft/fivelinux/raw/master/packages/runThisFileForInstallation.sh">this file</a> and **save it to the root of the user account** ( ~$ ).
      * Type the same as in the following image:
        * ![image](https://user-images.githubusercontent.com/91391996/159515547-8e0a4923-ace4-4113-b248-0c3e776831a2.png)
      * The installation process will begin. Wait until it finishes with the following image:
        * ![image](https://user-images.githubusercontent.com/91391996/158238399-b0171e68-6bb3-46e9-b626-b6ece14169be.png)

 <a href="https://github.com/FiveTechSoft/fivelinux/raw/master/packages/runThisFileForInstallation.sh"></a>


