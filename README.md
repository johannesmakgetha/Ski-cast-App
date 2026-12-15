# Ski-cast app

A weather application built with **Python** and **Flet**, with a
**FastAPI** backend that retrieves weather information from the
**OpenWeatherMap API**.

> **App link:** [Download Ski-cast](https://drive.google.com/file/d/1LoxduhmG6SzOjWYqSp5FwlrgOkRivWGb/view?usp=sharing)

### App Preview

Get a glimpse of Ski-cast App.

<p align="center">
  <img src="assets/screenshots/slide-1.png" width="30%" />
  <img src="assets/screenshots/slide-2.png" width="30%" />
  <img src="assets/screenshots/slide-3.png" width="30%" />
</p>

### App Documentation

For more information about Ski-cast, including its features, development status, limitations and testing instructions, please read:

[Ski-cast – App Overview & Testing Guide](Ski-cast_README.md)

---

## Features

-   View current weather information.
-   View a 3-hour forecast.
-   View a daily forecast.
-   Search for weather by city.
-   Save and reuse a default location.

## Technology Stack

-   **Python** --- application development.
-   **Flet** --- user interface and Android app build.
-   **FastAPI** --- backend API.
-   **OpenWeatherMap API** --- weather data provider.
-   **Render** --- backend hosting.

## Running the App

Install the project's dependencies in your Python environment, then run
the Flet app from the project directory:

> ### App Documentation
> For more information about Ski-cast, including its features, development status, limitations and testing instructions, please read:
>
> [Ski-cast – App Overview & Testing Guide](Ski-cast_README.md)



## Run the app

### uv

Run as a desktop app:

```bash
uv run flet run
```

Run as a web app:

```bash
uv run flet run --web
```

For more details on running the app, refer to the [Getting Started Guide](https://flet.dev/docs/).

## Build the app

### Android

```bash
flet build apk -v
```

For more details on building and signing `.apk` or `.aab`, refer to the [Android Packaging Guide](https://flet.dev/docs/publish/android/).

### iOS

```bash
flet build ipa -v
```

For more details on building and signing `.ipa`, refer to the [iOS Packaging Guide](https://flet.dev/docs/publish/ios/).

### macOS

```bash
flet build macos -v
```

For more details on building macOS package, refer to the [macOS Packaging Guide](https://flet.dev/docs/publish/macos/).

### Linux

```bash
flet build linux -v
```

For more details on building Linux package, refer to the [Linux Packaging Guide](https://flet.dev/docs/publish/linux/).

### Windows

```bash
flet build windows -v
```

For more details on building Windows package, refer to the [Windows Packaging Guide](https://flet.dev/docs/publish/windows/).

### Web

```bash
flet build web -v
```

For more details on building Web app, refer to the [Web Packaging Guide](https://flet.dev/docs/publish/web/).
