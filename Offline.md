The goal: Nice UX workflow for offline universal apps. 

THIS IS DRAFT

- App is fully usable offline showing cached data, command actions must ask user for online or can be queued (for pushes like new todo item etc.) to be synced later easily when the app is online
- App distinguishes between no net and no auth
- When app is going to be online, Firebase should update all waiting queries, and we can enforce component rerendering via queryFirebase key
- Este app uses localStorage / AsyncStorage so we can store anything locally
- Login should be lazy for apps like eshops (we don't need user profile) and eager for personal apps (we need user profile)
- Failed Firebase async actions can be detected via higher order reducer
- Firebase 3 authentication no longer persists the access token, Este app persists it instead. https://firebase.google.com/support/guides/firebase-web#get_the_access_token_numbered
- users/viewer is persisted in storage as well, so when the app is loaded offline, the viewer is loaded
- online / offline status is stored in app state
- offline firebase query does nothing (by Firebase design)
- app watches net status, when online, try to auth, if no auth yet, hmm...
- unauth firebase query dispatches FIREBASE_PERMISSION_DENIED
  - if offline, do nothing
  - when online, redirect to login
  - the problem is, what should happen when the user runs the app offline, then online will auth user, view should be automatically updated, rerender all? only component? use queryFirebase key? hmm!
- offline firebase command shows friendly alert "No net"
- unauth firebase command redirects to login

Happy day offline scenario

- User runs native Este app offline
- The app shows logged in state and all data from local storage
- Firebase queries do nothing when offline
- User tap some button firing Firebase command
  - when offline, a friendly alert is shown "You must be logged in"
  - when a command fails with "FIREBASE_PERMISSION_DENIED", the user is redirected to a login
- Once the device is online, the locally stored token is used to auth user

Issues

- Postpone rendering until auth is finished? I don't think we need it. The worst what can happen is the user is redirected, with fields no data will be lost.
