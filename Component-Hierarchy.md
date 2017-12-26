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
    * SessionContainer + SessionButtons
    * State: session
    * Note: All other components are rendered inside of MainPage

## NewUser/Session
* NewUser/Session
  * Components
    * SessionContainer
    * State: Session
    * Note: Only if no current user

## SideNav
* SideNav
  * Components:
      * NotesContainer, Notes Buttons
      * State: NoteBooks, Notes, Tags
      * Note: All other components are rendered inside of MainPage



## Note
* Current Note
  * Components:
    * Note Container
    * Note Buttons
    
    *Note: Rich Text Editor


## NoteBooks
* Notebooks
  * Components:
    * NoteBooks Container
    * Notebooks Buttons

    *Note: Modal

## Tags
* Tags
  * Components: 
    * Tags Conatiner 
    * Tags Button

    *Note: Modal

