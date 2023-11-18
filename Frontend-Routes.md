# Frontend Routes

* $TR!F3 has two main frontend route components App.jsx which is all routes to the homepage of $TR!F3 and the login and register pages, and CORE.jsx which routes to `_STRIFE_CORE_` which is all routes within the main app when logged in.

## Below is a list of all main components that run on these routes (note each main component are basically massive containers that house many components within them)

* There are currently 132+ individual components within $TR!F3 400 - 3000 lines of code each
* In $TR!F3-v1 - $TR!F3-v3 routes only ran through one component App.jsx and the following route:
  
  * `/`

    * `splash` (home page) when logged out.

    * `ModalManager` (a controller like component container that determines which modal to render does not render anything when hitting this route but instead renders a modal at this level in the react tree when a condition is met) when signed in. (this component usage is replaced entirely by `REACT_PORTAL` with the exception of the video calling component)

  * In $TR!F3-v4 and the in future $TR!F3-v5 and any other build from now on routes run from two components app.jsx for logged out routes and _CORE_.jsx for all routes for the app when logged in. As of $TR!F3-v4 the above route no longer routes to the `ModalManager` as its usage has been nearly replaced `ModalManager` restricts to only allowing one modal to be mounted at a time requiring other needed sub modals to be mounted via other means. Also the modal manager no longer renders modals at the `/` due to excessive needs to "reverse prop drill" props and is not a viable way to work with modals. A new Component called `REACT_PORTAL` which uses the react feature of the same name to render modals outside the main DOM and on any route outright replacing the `ModalManager` as of now the ModalManager exists as a rendering controller for the video calling component.

## App.jsx (refers to routes when logged out)

* `/`
  
  * `splash` (Home page)

* `/login`
  
  * `SessionForm` (login page)

* `/register`

  * `SessionForm` (signup page)

* `*`
  
  * refers to any other route when not logged in redirects to `/`

* `/$/`

  * `_STRIFE_CORE_` (`CORE.jsx`) (once logged in redirects to the main app).

## CORE.jsx (refers to all routes when logged in)

* `/$/`

  * not a route to a renderable component but enters  CORE.jsx which renders all the routes mentioned below and servers as the main hub for the routes. if the user is signed in it starts running the "CORE" which is the main Data layer level system that allow $TRIF3 its asynchronous functionality. Whatever actions that happen that would involve the current user is received by an external component called `_STRIFE_CORE_CABLE_` which is the apps main cable and handles all actions that are not related/ handled by cables running in dms or servers. This cable is a global one and can send live updates to a user to render on screen live anywhere in the app. (If a user logs out the Cable is "cut").

* `['/$/$T0R3/', '/$/$H0P/', "/$/guild-discovery/", "/$/channels/:serverId/"]`

  * `ServerNavBar` (any of these routes above renders the server nav bar which is the navigation bar with the server bubbles)

* `/$/channels/@me`
  
  * `HomePage` (this is the dashboard)

* `/$/channels/@me/:dmServerId`

  * `PROTECTED_DM_SERVER` (runs through a special component route which checks for the dm membership status of the user and boots them back to the intrusion loading screen if they are no longer a member) if a user is member of the dm server it will then render the main `dm_server` component which is all the components that make up a  dm server including the chatroom.

* `/$/channels/:serverId/:channelId?`

  * `PROTECTED_SERVER` (runs through a special component route which checks for the server membership status of the user and boots them back to the intrusion loading screen if they are no longer a member) if a user is member of the server it will then render the main `server` component which is the guild and all components including the chatroom that make up the guild.

* `/$/loading/`

  * `LoadingScreen`  (the loading screen when signing in or being redirect back to the dashboard for some unknown reason) when not at this route whenever refreshing the page the `refresh loading screen` is used. the loading screen returns the user to `/$/channels/@me`

* `/$/updating/`
  
  * `UpdatingLoadingScreen` (the update loading screen a user can appear here if they click the update icon from one of the header nav bars in the app.) Redirects to `$/channels/@me`.

* `/$/telefrag/`

  * `DeletedServerLoadingScreen` (a loading screen that a user is booted to if the dm or server (guild) they are in is being destroyed the server owner is usually booted to `/$/loading/` (LoadingScreen) instead after a few seconds all users are Redirected to `$/channels/@me`).

* `/$/$TR!F3-INTRUSION-PREVENTION/`
  
  * `IntrusionPreventionLoadingScreen` (a loading screen that a user is booted to if they enter a server or dm they do not or no longer have a membership to, if a user is kicked or banned from a dm or guild they are booted to this screen. Eventually after around 10 seconds the user is Redirected to `$/channels/@me`).

* `/$/$T0R3/`

  * `Nitro Store`  the nitro store page.

* `/$/$H0P/`

  * `Shop` the newly add shop page.

* `/$/guild-discovery/`

  * `Explore Servers` (Explore Guilds) an area to search, discovery and join new servers (guilds) around $TR!F3. (Demo and bot accounts have access to view private servers while normal accounts can only see public servers).

### Private routes (not attainable in production)

* `/$/test/`

  * `TestPageContainer` (this route not attainable in production it is a development sandbox to preview new components in development without needing to click a bunch of things).
