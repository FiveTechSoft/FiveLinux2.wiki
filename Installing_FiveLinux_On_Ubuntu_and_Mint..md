* **Video explaining how to [install FiveLinux](https://drive.google.com/file/d/16Q3PI51ugQv-owrm6DmwJ8PUSyIQgAVH/view?usp=sharing) if the Harbour language has been installed by compiling it.**
* **Detailed installation process**:
   *  ~$ _sudo apt update_
   *  ~$ _sudo apt upgrade_
   *  ~$ _sudo apt update_
   *  ~$ _sudo apt install libgtk2.0-dev_
   *  ~$ _sudo apt install libgtk-3-dev_
   *  ~$ _sudo apt install glade_
   *  ~$ _sudo apt install libglade2-0_
   *  ~$ _sudo apt install libglade2-dev_
   *  ~$  _git clone https://github.com/FiveTechSoft/fivelinux.git_
   *  ~$ **Download and install in the order set out in each '.deb' file within the zip file [FiveLinuxLibrariesDEB](https://github.com/FiveTechSoft/fivelinux/raw/master/packages/FiveLinuxLibrariesDEB.zip)**
   *  ~$ _sudo apt update_
   *  **Option 1: if the Harbour language has been installed by compiling it:**
       * ~$ _cd fivelinux_
       * ~/fivelinux$ _make_
       * ~/fivelinux$ _sudo apt update_
       * ~/fivelinux$ _cd samples_
       * ~/fivelinux/samples$ _./build.sh tutor01_
       * ![image](https://user-images.githubusercontent.com/91391996/156025327-30d7c648-0bbc-42aa-9e03-138e68125846.png)
  *  **Option 2: if the Harbour language was installed via '.deb' file:**
       * (The next under construction. NOT YET USED!).
         * ~$ _cd fivelinux_
         * ~/fivelinux$ _mv Makefile MakefileSOURCE_
         * ~/fivelinux$ _mv MakefileDEB Makefile_
         * ~/fivelinux$ _make_
         * ~/fivelinux$ _sudo apt install gpm_
         * ~/fivelinux$ _sudo cp /usr/lib/gpm/* /usr/lib/harbour/_
         * ~/fivelinux$ _sudo apt update_
         * ~/fivelinux$ _cd samples_
         * ~/fivelinux/samples$ _mv build.sh buildSOURCE.sh_
         * ~/fivelinux/samples$ _mv buildDEB.sh build.sh_
       
