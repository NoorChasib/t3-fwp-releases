# T3-FWP

T3-FWP is our team's unofficial build of [T3 Code](https://github.com/pingdotgg/t3code) for Apple silicon Macs. This page holds its releases. The app updates itself from here.

## Install it the first time

1. Open [the latest release](https://github.com/NoorChasib/t3-fwp-releases/releases/latest) and download `T3-FWP-<version>-arm64.dmg`. It runs on Apple silicon Macs (M1 or later) only.
2. Open the DMG and drag **T3-FWP** into **Applications**.
3. Eject the DMG and open T3-FWP from **Applications**. Updates only work for a copy in Applications; one opened from the DMG or from Downloads can't update itself.

The app is signed and notarized by Apple, so it opens like any other app.

## Updates

- T3-FWP checks this page 15 seconds after it starts, every hour while it runs, and when the Mac wakes, and shows when an update is available.
- To update now: in the menu bar, click **T3-FWP**, then **Check for Updates...**, then **Download**. When the download is done, open the same menu again (**T3-FWP**, **Check for Updates...**) and click **Restart**. Restarting stops any running tasks, so finish them first.
- You only get stable releases, and the app never installs an older version.
- Your settings, threads and sign-ins live outside the app, so updating or reinstalling keeps them.

## Which version you have

Open **Settings → About**. Versions look like `0.1.14-fwp.1.0`: the first part (`0.1.14`) is the T3 Code release it is based on, and `fwp.1.0` counts T3-FWP's own releases on top of it.

## Reinstall by hand (and if you are on 0.1.14-fwp.3)

Version `0.1.14-fwp.3` came out before the current numbering and sorts above the next releases, so that copy won't offer them. Reinstall once by hand; the same steps work any time an update won't install:

1. Quit T3-FWP.
2. Download the DMG from [the latest release](https://github.com/NoorChasib/t3-fwp-releases/releases/latest).
3. Open the DMG and drag **T3-FWP** into **Applications**. When asked, choose **Replace**.
4. Open T3-FWP from **Applications**.
5. Open **Settings → About** and check that the version matches the one you downloaded.

After that, updates arrive by themselves again.

## Something wrong?

Tell the person who shared T3-FWP with you, with the version from **Settings → About** and what you saw. A fix ships as the next release, and your app offers it within about an hour while it runs.
