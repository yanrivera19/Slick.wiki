## Frontend Routes

__NOTE:__ For now, just showing main components for each route

+ `/`
  + `HomePage`
    + `NavBar`
+ `/signin`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/client/:clientId`
  + `Welcome`
    + `NavBar`
+ `/client/:clientId/get-started/landing`
  + `CreateNewWorkspaceLanding`
+ `/client/:clientId/set-team-name`
  + `CreateNewWorkspace`
+ `/client/:clientId/:workspaceId`
  + `Workspace`
    + `SideBar`
+ `/client/:clientId/:workspaceId/:channelId`
  + `Chat`
    + `TextBox`
+ `/client/:clientId/:workspaceId/:conversationId`
  + `Chat`
    + `TextBox`