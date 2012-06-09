DevTools Autosave 1.2 requires [Autosave Server](https://github.com/NV/chrome-devtools-autosave-server/) version 1.x.

## routes.js

Routes.js has caused a lot of [confusion](https://github.com/NV/chrome-devtools-autosave/issues/7). Now you can set up a "Save to" path in the extension’s options:

![Chrome DevTools Autosave Options UI](https://lh6.googleusercontent.com/DA5oo80MQuRWLSim_0WmJfoMf060ZtkC1ITt4-cnesq3lMKO00bdL6yG1xUN548f82WeRn8WHw=s640-h400-e365)

routes.js still works in Autosave Server 1.0 but it may be removed in the future. Note that using routes.js  [ignores "Save to" entirely](https://github.com/NV/chrome-devtools-autosave-server/blob/f2a8d5a777eaa708ede11d080c7d6659e606ed83/index.js#L63-99).