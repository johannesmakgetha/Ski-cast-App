# README Before Testing

## Ski-cast App - Testing Instructions
Before testing the app, please read these instructions.



## 1. How to Run the App for Testing

Please test the app using either of these commands:

``` bash
flet run
```

``` bash
flet run --recursive
```

**Please do not test it using:**

``` bash
flet run --android
```

The `--android` run command currently causes an error related to
`ft.RefreshIndicator` in the Flet mobile app. This issue does not occur
when the app is built as an Android APK. The `RefreshIndicator` works
correctly in the built APK.

## 2. App Link

**App link:** [Download Ski-cast](https://drive.google.com/file/d/1LoxduhmG6SzOjWYqSp5FwlrgOkRivWGb/view?usp=sharing)

## 3. Backend Loading Information

### Please Note: The Backend May Take a Moment to Wake Up

The app's backend is hosted online. When it is inactive for a while, the
hosting service may put it to sleep. The first request after this may
take longer than usual or fail.

If the app does not load, please try the following:

### Home Screen (Weather Display)

-   Pull down to refresh the weather.
-   Please try refreshing at least **4 times**, waiting for each loading
    attempt to finish before trying again.

### Search Page

-   Enter the city name and press **Search**.
-   If the search does not work, wait for the loading attempt to finish
    and press **Search** again.
-   Please try at least **3 times**.

Thank you for your patience and understanding!
