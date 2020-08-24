When developing a PWA on the superscreen.github.io domain, please conform to this checklist.

**Note:** A lot of these requirements are met if you create your app repository using the [react-app-template](https://github.com/superscreenpi/react-app-template/generate).

## Tech

1. Use the `-app` prefix on your repository
2. Make sure your manifest/PWA is correctly configured:
   - `package.json` `name` is `@superscreenpi/<repo name>`
   - `package.json` `homepage` is `https://superscreenpi.github.com/<repo name>`
   - `package.json` `description` is set.
   - `index.html` `<title>` is defaulted to a sensible value.
   - `index.html` `description` is set.
   - `manifest.json` `name` is set.
3. Make sure your redux state is persisted to localStorage.
4. All code is formatted and linked using our standard configuration.


## Features

1. Use `@superscreenpi/uikit` for a unified look-and-feel as well as dark-mode support.
2. If your app requires online connectivity it should notify the user when there is no online connectivity.


**Finally:** When your app is done, add it to [superscreenpi/launcher](https://github.com/superscreenpi/react-app-template/generate).