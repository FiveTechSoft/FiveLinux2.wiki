## Window_management.
###### (Return to [xBase commands](https://github.com/FiveTechSoft/fivelinux/wiki/xBase_commands.#xBase) page.)
***
#### <a name="linkuno"></a>DEFINE WINDOW: 
* Creates a window of a certain size (width by height in pixels), with title and options menu. This window will be created, but not activated. The created object has been placed in the variable _oWnd_.

     ![image](https://user-images.githubusercontent.com/91391996/164947684-1c83a445-aaf1-4d2e-8804-3e6aae7ff5bb.png)

#### ACTIVATE WINDOW:
* Activates the _oWnd_ object. It not only activates the window but also tells it to be maximised or not, depending on whether the **MAXIMIZED** option is declared. Between definition and activation, the object can be modified so that, at the time of activation, it starts with the changed values.

    ![image](https://user-images.githubusercontent.com/91391996/164947795-e5d19b11-7fa9-4f2b-9d22-80fcff5c1067.png)
    ```
    #include "FiveLinux.ch"

    PROCEDURE Main()
	
        LOCAL oWnd
        LOCAL cTitle := "FiveLinux"
        LOCAL nWidth  := 640, nHeight := 480

        DEFINE WINDOW oWnd;
          TITLE cTitle;
          MENU  BuildMenu();
          SIZE  nWidth,  nHeight
        ACTIVATE WINDOW oWnd CENTERED

    RETURN


    FUNCTION BuildMenu()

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
![image](https://user-images.githubusercontent.com/91391996/164975475-77d1c99c-2f37-4c52-8102-433e242af425.png)
***
###### (Return to [xBase commands](https://github.com/FiveTechSoft/fivelinux/wiki/xBase_commands.#xBase) page.)
***
## <a name="linkdos"></a>Dialog box management.
#### DEFINE DIALOG: 
* This window serves as a container for other elements; the minimise and maximise buttons are not present.
  
     ![image](https://user-images.githubusercontent.com/91391996/165064547-7f1bb684-7969-4ddb-9c48-d7ccb60c91f2.png)

#### ACTIVATE DIALOG: 
* Activates the _oDlg_ object.

     ![image](https://user-images.githubusercontent.com/91391996/165082877-bfd117eb-c0d0-44f4-9e97-39c64f923823.png)
     ```
     #include "FiveLinux.ch"

     PROCEDURE Main()
		
        LOCAL oDlg
        LOCAL cTitle := "FiveLinux"
        LOCAL nWidth := 1024, nHeight := 768

        DEFINE DIALOG oDlg;
          TITLE cTitle;
          SIZE  nWidth, nHeight

        ACTIVATE DIALOG oDlg;
          CENTER;

     RETURN   
![image](https://user-images.githubusercontent.com/91391996/165085046-10f8be37-b6e2-4a1e-b96d-d1e5c60116f4.png)
***
###### (Return to [xBase commands](https://github.com/FiveTechSoft/fivelinux/wiki/xBase_commands.#xBase) page.)
***
