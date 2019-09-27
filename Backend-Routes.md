# Backend Routes
**flack** is a slack-like web app intended to improve communication between coworkers and teams.

## HTML
* ``` GET / StaticPagesController#root ```

## API Endpoints
### ``` users ```
* ``` POST /api/users ``` - #create new user
* ``` PATCH /api/user/:id ``` - #update user
* ``` DELETE /api/user/:id ``` - #destroy user
* ``` GET /api/user/:id ``` - #show user profile
### ``` session ```
* ``` POST /api/session ``` - #create session(log-in)
* ``` DELETE /api/session ``` - #destroy session(log-out)
### ``` messages ```
* ``` POST /api/workspaces/channels/messages ``` - #create message
* ``` GET /api/workspaces/channels/messages/:id ``` - #show message
* ``` PATCH /api/workspaces/channels/messages/:id ``` - #update message
* ``` DELETE /api/workspaces/messages/:id ``` - #destroy message
### ``` channels ```
* ``` POST /api/workspaces/channels ``` - #create channel
* ``` GET /api/workspaces/channels/:id ``` - #show channel
* ``` DELETE /api/workspaces/channels ``` - #destroy channel
### ``` workspaces ```
* ``` POST /api/workspaces ``` - #create workspace
* ``` GET /api/workspaces ``` - #show workspace
* ``` DELETE /api/workspaces ``` - #destroy workspace