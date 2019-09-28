# Frontend Routes
**flack** is a slack-like web app intended to improve communication between coworkers and teams.
* Root
  * App
    * Channel Header (Top)
    * NavBar (side)
    * (main component renders here)

The following routes will render main components:
* /
  * Splash
* /signin
  * SessionForm
* /signup
  * SessionForm
* /channels/:id
  * Channel landing page
  * Message Form
* /dm/:id
  * Direct Message landing page
  * Message Form
* /user/:id
  * User profile information
  * Message Form



