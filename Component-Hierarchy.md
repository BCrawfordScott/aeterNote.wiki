# Component Hierarchy

* Root
  * App
    * NavBar
      * SideNav
    * MainPage
      * NoteBooks
      * Note
    * Footer
      * Note: optional

## NavBar
* NavBar
  * Components:
    * SessionButtonsContainer + SessionButtons
    * State: session
    * Note: All other components are rendered inside of MainPage

## SideNav
*SideNav
  * Components:
      * NoteBooksButtons, Notes Buttons
      * State: NoteBooks, Notes
      * Note: All other components are rendered inside of MainPage

## NoteBooks
* Notebooks
  * Components:
    * NoteBooks Container
    * Notebooks Buttons

## Note
* Current Note
  * Components:
    * Note Container
    * Note Buttons
    * Note: Rich Text Editor
