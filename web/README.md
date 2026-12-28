# A/C Remote — web control panel

A [Web Bluetooth](https://developer.mozilla.org/docs/Web/API/Web_Bluetooth_API)
control panel for broadcast BLE air conditioners. Runs entirely in the browser, talks straight to the
AC over BLE — no cloud, no server.

- **Elm** owns the UI and the connection state machine (`src/Main.elm`), the
  wire codec (`src/Codec.elm`) and the unit's on/off state (`src/Power.elm`),
  all pure. Both match their Python counterparts in the Home Assistant
  integration, and `elm-test` checks them against the same cases: the golden
  frames in [`../proto/vectors.json`](../proto/vectors.json), the torn status
  frames the unit really sends, and the power draws it really reports.
- **Plain JS** owns only the transport (`js/ble.js`): Web Bluetooth and the
  persisted device registry. Frames arrive from Elm ready to write, and
  notifications go back undecoded.

Works in Chrome / Edge / Chromium on desktop and Android, over HTTPS, with the
device in Bluetooth range. iOS Safari and Firefox have no Web Bluetooth.

## Build

```
npm install
npm run build     # -> dist/  (elm make + esbuild)
npm test          # the codec suite (elm-test)
```

GitHub Actions runs this (`npm ci`, `npm test`, `npm run build`, output `dist/`)
on every push to `main` and deploys it to GitHub Pages. Nothing is committed but source.

Note: `elm@0.19.2-0` is a real npm release that downloads the 0.19.2 binary on
install; locally you can also build with `nix shell nixpkgs#elmPackages.elm
nixpkgs#esbuild`.
