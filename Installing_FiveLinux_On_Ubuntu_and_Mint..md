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
   *  ~$ _cd fivelinux_
   *  **Option 1: if the Harbour language has been installed by compiling it:**
       * ~/fivelinux$ _make_
       *  ~$ _sudo apt update_
       *  ~/fivelinux$ _cd samples_
       *  ~/fivelinux/samples$ _./build.sh tutor01_
       * ![image](https://user-images.githubusercontent.com/91391996/156025327-30d7c648-0bbc-42aa-9e03-138e68125846.png)
  *  **Option 2: if the Harbour language was installed via '.deb' file:**
     * ~/fivelinux/samples$ _mv build.sh buildSOURCE.sh_
     * ~/fivelinux/samples$ _mv buildDEB.sh build.sh_
     * (Under construction. NOT YET USED!).
