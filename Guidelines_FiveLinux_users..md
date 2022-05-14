###### (Return to [xBase commands](https://github.com/FiveTechSoft/fivelinux/wiki/xBase_commands.#xBase) page.)
***
## <a name="linkuno"></a>Window_management.
#### DEFINE WINDOW: 
* Creates a window of a certain size (width by height in pixels), with title and options menu. This window will be created, but not activated. The created object has been placed in the variable _oWnd_.

     ![image](https://user-images.githubusercontent.com/91391996/164947684-1c83a445-aaf1-4d2e-8804-3e6aae7ff5bb.png)

#### ACTIVATE WINDOW:
* Activates the _oWnd_ object. It not only activates the window but also tells it to be maximised or not, depending on whether the **MAXIMIZED** option is declared. Between definition and activation, the object can be modified so that, at the time of activation, it starts with the changed values.

    ![image](https://user-images.githubusercontent.com/91391996/168420481-64dbf93b-2608-4e6e-9b1d-86b6b8e7b111.png)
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
## <a name="linktres"></a>Control management.
#### DEFINE BUTTONBAR: 
* Defines a button bar in a window. The constructed element will be the container for the buttons and can be placed on any of the four sides of the window or even form a floating box with the buttons inside. A button bar must have at least one button for it to be practical, but it can be designed without any, as the bar only serves as a container. All ACTION functions, etc. must be on each specific button. As a clause proper to a button within a button bar, there is GROUP, which indicates that it must be separated a little from the preceding button.

    ![image](https://user-images.githubusercontent.com/91391996/168389662-90be8ed1-4a51-400e-b49b-aab7672c41ab.png)

#### DEFINE BUTTON: 
* Define the buttons in the button bar.

    ![image](https://user-images.githubusercontent.com/91391996/168395887-a94a2e94-6cff-4101-b0c8-a82ce60c4cc2.png)

    **Example 1:**
    _The button bar at the bottom of the window without menu, with literals in the description of each button._
    ```
    #include "FiveLinux.ch"

     PROCEDURE Main()
         ButtonBar()

     FUNCTION ButtonBar()
         LOCAL oDlg, oBar
         LOCAL; 
           cTitle   := "Button bar",;
           cAdd     := "Add record",;
           cDelete  := "Delete record",;
           cModify  := "Modifyrecord",;
           cButton1 := "Add",;
           cButton2 := "Delete",;
           cButton3 := "Modify",;
           cButton4 := "Exit",;
           cInfo1   := "Registration has been completed",;
           cInfo2   := "Record has been deleted",;
           cInfo3   := "The register has been modified"

         DEFINE DIALOG oDlg TITLE cTitle SIZE 640, 480
           DEFINE BUTTONBAR oBar OF oDlg
             DEFINE BUTTON;
               LABEL cAdd;
               IMAGE cButton1 OF oBar;
               ACTION MsgInfo( cInfo1 )

             DEFINE BUTTON;
               LABEL cDelete;
               IMAGE cButton2 OF oBar;
               ACTION MsgInfo( cInfo2 )

             DEFINE BUTTON;
               LABEL cModify;
               IMAGE cButton3 OF oBar;
               ACTION MsgInfo( cInfo3 )

             DEFINE BUTTON;
               IMAGE cButton4 OF oBar;
               GROUP ACTION oDlg:End()
         ACTIVATE DIALOG oDlg CENTERED
     RETURN nil
![image](https://user-images.githubusercontent.com/91391996/168398899-322a03b8-9753-4bef-9dfd-10e10860ed96.png)

fasfdasdfa
