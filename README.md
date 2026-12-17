# Snitap

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-snitap-frontend/)

## About

A roller-skate product page uses moving type, layered photography, and a lifestyle gallery to introduce the brand.

## Screenshots across devices

![Snitap · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Snitap · Tablet](./docs/screenshots/tablet.jpg) | ![Snitap · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`index.html`](./index.html) | Organizes the product introduction, scrolling banner, and photo gallery. |
| [`styles`](./styles) | CSS controls the composition, transitions, and keyframe animations. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-snitap-frontend/blob/5ea4722581c77498e262803aeeae92d9e3263e38/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Watch the rotating hero text, then scroll to the photo gallery and hover over a photo.
