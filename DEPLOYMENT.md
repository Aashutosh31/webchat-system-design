# WebChat Deployment Overview

The React web client and the Android app are released independently and share one Node.js API. The web client sends HTTP requests through its same-origin `/api` route, while Android calls the API directly. Both clients connect directly to the shared Socket.IO service for real-time chat and presence.

The API uses MongoDB for persistent application data and Redis for presence, caching, and coordination across Socket.IO instances. For voice rooms, the API authorizes access and the clients connect to LiveKit to send and receive audio over WebRTC.

Deployment configuration lives in the private WebChat application repository.

## Showcase and downloads

- [Web demo](https://webchat.qzz.io)
- [Download the Android APK](https://github.com/Aashutosh31/webchat-system-design/releases/latest/download/webchat.apk) or [view the latest release](https://github.com/Aashutosh31/webchat-system-design/releases/latest)
- [System architecture](./ARCHITECTURE.md) and [Android design](./MOBILE.md)

To preview the showcase site locally, run the following commands from the root of this repository.

```sh
cd site
npm ci
npm run dev
```
