Components structure:
- `Root`
  - `App`
     - `SideBar`
     - `NavBar`
     - (main component)

Routes and main component structure:
-   `/`
    -   `Index`
-   `/login`
    -   `SessionForm`
-   `/signup`
    -   `SessionForm`
-   `/users/:userId`
    -   `ProfileComponent`
    -   `VideoIndex`
        -   `VideoIndexItem`
-   `/videos/new`
    -   `VideoForm`
-   `/videos/:videoId`
    -   `VideoShow`
    -   `CommentIndex`
         -   `CommentIndexItem`
-   `/videos/:videoId/edit`
    -   `VideoForm`