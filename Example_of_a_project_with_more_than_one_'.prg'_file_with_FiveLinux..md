Continuing the project structure of the previous example with a single '.prg' file, we extend the explanation for more than one programme file:

* ![image](https://user-images.githubusercontent.com/91391996/163672814-88810178-af2f-4c80-9f8f-0f73d64e003e.png) **HBp** _(Harbour Projects)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672814-88810178-af2f-4c80-9f8f-0f73d64e003e.png) **DB** _(Databases)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672837-902075c6-06be-48ba-be22-b959e02676f3.png) **SF** _(Standard Functions)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672866-84e94c94-6d5b-4314-9bf1-d7816340ee01.png) **BF** _(Binary files)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672870-b3765795-f9fe-49f9-912a-b6201d0b9dfd.png) **Lb** _(Libraries)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672877-c9a27e59-2c26-49d5-bfde-0bfa3f606dc9.png) **NameProject1** _(Project 1)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672877-c9a27e59-2c26-49d5-bfde-0bfa3f606dc9.png) **NameProject2** _(Project 2)_
    * Creating code in the _Project2_1.prg_ source file:
      ```
      #include "FiveLinux.ch"

      PROCEDURE Main()

          LOCAL oWindow
          LOCAL cTitle := "FiveLinux"
          LOCAL nWidth := 640, nHeight := 480

          DEFINE WINDOW oWindow;
            TITLE cTitle;
            MENU  MenuConstruction();
            SIZE  nWidth, nHeight
          ACTIVATE WINDOW oWindow;

      RETURN
    * Creating code in the _Project2_2.prg_ source file:
      ```
      #include "FiveLinux.ch"

      FUNCTION MenuConstruction()

          LOCAL oMenu

          MENU oMenu
              MENUITEM "One"
                  MENU
                      MENUITEM "One->one"
                          MENU
                              MENUITEM "One->one->1"
                              MENUITEM "One->one->2"
                              SEPARATOR
                              MENUITEM "One->one->3"
                          ENDMENU
                      MENUITEM "One->two"
                  ENDMENU
                      MENUITEM "Two"   ACTION MsgInfo( "Two" )
                      MENUITEM "Three" ACTION MsgInfo( "Three" )
          ENDMENU

      RETURN oMenu
    * By creating code in batch file '_buildProject2.sh_' and then, it **MUST BE SAVED** in '_~/HBp/NameProject2_':
      ```
      #!/bin/bash
      ###################################################################################
      # ---------------------------------------------------------------------------------
      # Note:
      # -----
      #   Add as many files[x]='ProgramName' as there are in the project, where x, are
      #   the elements of the array files, and ProgramName, the name of the prg file, 
      #   but without extension.
      # ---------------------------------------------------------------------------------
      files[0]='Project2_1' # without extension.
      files[1]='Project2_2' # without extension.

      extension='.prg'
      pathSamplesFiveLinux=~/fivelinux/samples
      pathBinaryProyect=~/HBp/BF
      pathSourceProyect=~/HBp/NameProject2
      workFile=prgFiles.txt
      ###################################################################################
      cont=0
      for i in "${files[@]}"
          do
              prgFile="$i$extension"
              cp $prgFile $pathSamplesFiveLinux/$prgFile
              echo $i >> $pathSamplesFiveLinux/$workFile
              let "cont++"
          done
      ###################################################################################
      cd $pathSamplesFiveLinux
      source buildProject2FLH.sh
      ###################################################################################
      cd $pathBinaryProyect
      ./"${files[0]}"
      cd $pathSourceProyect
    * Creating code in batch file '_buildProject2FLH.sh_' and then, it **MUST BE SAVED** to '_~/fivelinux/samples_'.
      ```
      #!/bin/bash
      ###################################################################################
      clear

      pathBinaryProyect=~/HBp/BF
      pathSamplesFiveLinux=~/fivelinux/samples
      workFile=prgFiles.txt
      cont=0

      while IFS= read -r line
          do
              files[cont]="$line"
              let "cont++"
              done < $workFile
              rm $workFile
      ###################################################################################
      echo 
      echo Compiling files .prg...
      echo

      for i in "${files[@]}"
         do
             ./../../harbour/bin/linux/gcc/harbour $i -n -I./../include \
             -I./../../harbour/include
         done
      ###################################################################################
      echo 
      echo Compiling C modules...
      for i in "${files[@]}"
          do
              gcc $i.c -c -I./../include \
                -I./../../harbour/include `pkg-config --cflags gtk+-2.0`
      done
      ###################################################################################
      echo 
      echo Linking...
      # ---------------------------------------------------------------------------------
      # Note:
      # -----
      #   Add as many ("${files[x]}".o -o"${files[0]}") as there are program files (.prg)
      #   exist in the project, where x, are the elements of the array files.
      # --------------------------------------------------------------------------------- 
      gcc "${files[0]}".o -o"${files[0]}"                                               \
          "${files[1]}".o -o"${files[0]}"                                               \
          -L./../lib                                                                    \
          -L./../../harbour/lib/linux/gcc `pkg-config --libs libgnomeprintui-2.2`       \
          -Wl,--start-group                                                             \
            -lfive                                                                      \
            -lfivec                                                                     \
            -lhbcommon                                                                  \
            -lhbvm                                                                      \
            -lhbrtl                                                                     \
            -lhbrdd                                                                     \
            -lhbmacro                                                                   \
            -lhblang                                                                    \
            -lhbcpage                                                                   \
            -lhbpp                                                                      \
            -lhbcplr                                                                    \
            -lrddntx                                                                    \
            -lrddcdx                                                                    \
            -lrddfpt                                                                    \
            -lhbsix                                                                     \
            -lhbusrrdd                                                                  \
            -lhbct                                                                      \
            -lgttrm                                                                     \
            -lhbdebug                                                                   \
            -lm                                                                         \
            -lncurses                                                                   \
            -lgpm `pkg-config --libs gtk+-2.0` `pkg-config --libs libglade-2.0`         \
         -Wl,--end-group
      ###################################################################################
      flag=1
      for i in "${files[@]}"
          do
              if [ $flag -eq 1 ]
               then
                   mv $pathSamplesFiveLinux/$i $pathBinaryProyect/$i
              fi
              flag=2 
              rm $i.c
              rm $i.o
              rm $i.prg
          done
      ###################################################################################
      echo 
      echo Done!
    * From '_~/HBp/NameProject2_' type according to the following image:
      * ![image](https://user-images.githubusercontent.com/91391996/164550403-e24b90f2-7f87-420a-81b7-c5f9b045c007.png)

      ![image](https://user-images.githubusercontent.com/91391996/164551527-aa1216df-810c-4b86-8d2a-46cdc81b43e6.png)


