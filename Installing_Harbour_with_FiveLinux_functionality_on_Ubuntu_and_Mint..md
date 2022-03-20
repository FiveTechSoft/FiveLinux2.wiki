*  **Download [this script](https://github.com/FiveTechSoft/fivelinux/blob/c17f853d092b1fb597ae8b843c5c1fa75187680b/packages/InstallationOfHarbourUsingBatchArchiving.sh) and run it first.**

*  **Environment variables**:
    *  ~$ _sudo apt install gedit -y_
    *  ~$ _gedit .bashrc_
      * **Add the following lines to the end of the file**:
        * _export HB_PATH=/usr/src/harbour_
        * _export HB_ARCHITECTURE=linux_
        * _export HB_COMPILER=gcc_
        * _export HB_GT_LIB=gtcrs_
        * _export HB_MULTI_GT=yes_
        * _export HB_PREF=hb_
        * _export HB_BIN_INSTALL=$HB_PATH/bin_
        * _export HB_LIB_INSTALL=$HB_PATH/lib_
        * _export HB_INC_INSTALL=$HB_PATH/include_
        * _export PATH=$HB_PATH/bin:$PATH_
        * _export HB_BUILD_CONTRIBS_
    * ~$ source .bashrc
    * ~$ sudo mkdir /usr/local/share/doc
    * ~$ sudo mkdir /usr/local/share/doc/harbour
    * Download [this compressed zip file](https://drive.google.com/file/d/1EFRRAuVGpWjcTKFoAVq6au7lbuJmYmwm/view?usp=sharing) and **save it to the root of the user account** ( ~$ ).
      * Unzip **it to the root** of the user account ( ~$ ).
      * Enter the new folder ' InstallHarbourWithDebFile 'and open a terminal; then type the same as in the following image:
        * ![image](https://user-images.githubusercontent.com/91391996/158236653-696e5897-d73b-46c1-96dc-d4597be9d3c2.png)
      * The installation process will begin. Wait until it finishes with the following image:
        * ![image](https://user-images.githubusercontent.com/91391996/158238399-b0171e68-6bb3-46e9-b626-b6ece14169be.png)

 


