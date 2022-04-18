Continuing the project structure of the previous example with a single '.prg' file, we extend the explanation for more than one programme file:

* ![image](https://user-images.githubusercontent.com/91391996/163672814-88810178-af2f-4c80-9f8f-0f73d64e003e.png) **HBp** _(Harbour Projects)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672814-88810178-af2f-4c80-9f8f-0f73d64e003e.png) **DB** _(Databases)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672837-902075c6-06be-48ba-be22-b959e02676f3.png) **SF** _(Standard Functions)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672866-84e94c94-6d5b-4314-9bf1-d7816340ee01.png) **BF** _(Binary files)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672870-b3765795-f9fe-49f9-912a-b6201d0b9dfd.png) **Lb** _(Libraries)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672877-c9a27e59-2c26-49d5-bfde-0bfa3f606dc9.png) **NameProject1** _(Project 1)_

  * ![image](https://user-images.githubusercontent.com/91391996/163672877-c9a27e59-2c26-49d5-bfde-0bfa3f606dc9.png) **NameProject2** _(Project 2)_
    * Creating code in the **_Project2Prg1.prg_** source file:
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
    * Creating code in the **_Project2Prg2.prg_** source file:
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
    * (Not completed. To be continued...)