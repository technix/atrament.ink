---
sidebar_position: 10
---


# Publishing

Atrament project can be published as a single HTML file, a progressive web application, or as a standalone executable for desktop.

## Single file

To export a game as a single HTML file (similar to Inky web export or Twine export), run this command in the terminal:

```bash
npm run build-singlefile
```

The resulting web page files will be in the `build/singlefile` folder.

:::tip
Single-file build uses only system fonts to reduce output file size. If you want to include all fonts from the `resources/fonts` folder, use the `npm run build-singlefile -- -- --embed-fonts` command to build the game.
:::


## Web application

To export a game as a [progressive web application](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps), run this command in the terminal:

```bash
npm run build-web
```

The resulting web application files will be in the `build/web` folder. 

To preview your application, run this command in the terminal:
```bash
npm run preview
``` 
The app will be available at http://localhost:4173/.

## Desktop executables

:::info
Atrament uses [NeutralinoJS](https://neutralino.js.org/) to create executables for desktop OSes.
:::


To build standalone executables for Windows, Linux, and macOS, run this command in the terminal:

```
npm run build-standalone
```

:::warning
On first run, this command downloads NeutralinoJS build toolchain, so an internet connection is required.
:::


Executable files for all platforms will be in the `build/standalone` folder. The build also creates ZIP archives for each platform.


## Android

:::warning
Atrament uses [Docker](https://www.docker.com/) for Android build. [Install Docker](https://www.docker.com/get-started/) for your platform before proceeding.
:::

Before building an Android application, add this configuration section to the `atrament.config.json` and edit it:

```
"platform": {
  "android": {
    "id": "game.application.id",
    "name": "Game Name",
    "description": "Game Description",
    "version": "1.0.0",
    "author": "Your Name",
    "email": "your.email@example.com",
    "website": "https://your.website/"
  }
}
```
| Attribute | Required | Description |
| :-------- | :------- | :---------- |
| `id` | ✓ | Application identifier in a reverse-DNS format. |
| `name` | ✓ | Application display name. |
| `description` | ✓ | Application description. |
| `version` | ✓ | Version number in major-minor-patch notation. |
| `author` | ✓ | Author name or organization. |
| `email` | ✓ | Email of the author. |
| `website` | ✓ | Website of the author. |
| `orientation` | | Sets default screen orientation. Can be `default`, `portrait`, or `landscape`. |
| `debug` | | If set to `true`, debug version of the application will be built. |
| `icon` | | Sets icon for the application. Path to file should be relative to the web app folder. Default value is `pwa-512x512.png` |
| `splash-icon` | | Sets icon for the splash screen. Path to file should be relative to the web app folder. If not set, value from the `icon` parameter is used. |
| `text-zoom` | | Sets text zoom percent value for Cordova webview. If set to `auto`, system-wide text zoom is used. Default value is `100`. |

When the configuration is set, start Docker and run this command in the terminal:

```
npm run build-android
```

:::warning
Android build requires internet access to download [atrament-android-builder](https://hub.docker.com/r/frenzytechnix/atrament-android-builder) Docker image (on first start) and Android build toolchain.
:::

Standalone APK package and Play Market AAB bundle will be in the `build/android` folder.

:::warning
Signing keystore for your app `atrament_app.keystore` is stored in the `build/.cache_android_build` folder. Do not remove this folder if you intend to update the app on Play Store!
:::
