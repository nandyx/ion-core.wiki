# Splash screen & App Icon Config

## Pre requisits
1. install `cordova-res` NPM dependency:

```
$ npm i -g cordova-res
```

2. Add splash screen and app icon images into `/resources` found in root folder

![](https://i.imgur.com/THimI6C.png)

## iOS configuration

### Generate icons and splash screens

1.  To generate icons and splash screens for iOS in Capacitor, run:

```
$ cordova-res ios --skip-config --copy
```
> results:

![](https://i.imgur.com/6XLJ3Va.png)


2. You can check the images generated from the xcode project, inside **Assets.xcassets**:

![](https://i.imgur.com/u7lCp41.png)


## Android configuration

### Generate splash screens


1.  To generate splash screens for Android in Capacitor, run:

```
$ cordova-res android --skip-config --copy --type splash
```

> In cordova-res version 0.15.3, there is a problem generating the app icon. For now only the spash Screens can be generated.


### Generate icons

1. Open your project in Android studio.
```
npx cap open android
```
2. To generate a new set of icons, you should right-click on the res folder and go to New > Image Asset.
![](https://i.imgur.com/9Ymx547.png)
    
3. All you need to do is select the Image option and then select your icon (which should be at least 1024×1024 pixels). Once you have chosen your icon, click Next and then Finish.

![](https://i.imgur.com/TaAKbBk.png)

##  Splash screen setup in code

1. Inside `capacitor.config.json` you must remove all Splash screen configuration.

2. In `app.component` add the basic logic to show/hide the splash screen:

```typescript=
import { Component } from '@angular/core';
import { Plugins, Capacitor } from '@capacitor/core';
import { Platform } from '@ionic/angular';
// eslint-disable-next-line @typescript-eslint/naming-convention
const { SplashScreen } = Plugins;

@Component({
  selector: 'app-root',
  templateUrl: 'app.component.html',
  styleUrls: ['app.component.scss'],
})
export class AppComponent {
  constructor(private platform: Platform) {
    if (Capacitor.isNative) {
      SplashScreen.show({
        autoHide: false,
        fadeOutDuration: 500,
      });
      this.platform.ready().then(() => {
        SplashScreen.hide();
      });
    }
  }
}

```

