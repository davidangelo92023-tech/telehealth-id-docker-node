# Telemedicine Patient Identity Verification Linux Docker Node.js, a small integration example

Confirm a patient is the person they claim to be before a virtual consultation starts.

This repository shows one way to add telemedicine patient identity verification to a Linux Docker (Node.js) project with FaceOnLive.

## What's inside

```
telehealth-id-docker-node/
├── README.md
├── .gitignore
├── server.js
├── package.json
├── Dockerfile
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## What you need

- Docker
- Node.js LTS
- The FaceOnLive liveness package or image

## Key features

- Patient identity check before video visits
- Matching against the ID document or insurance card
- Protecting patient records from impersonation
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux), written in JavaScript
- Includes a browser capture page in `frontend/` and a backend in JavaScript

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Getting started

1. Download the SDK files from [Face-Liveness-Detection-SDK-Linux releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
4. Start the on-premise SDK service on port 8093, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Pass the license key as an environment variable at run time, never bake it into the image.

## Where this fits

Before a consultation the clinician needs confidence that the patient is who they say they are. Keep patient images out of logs and limit who can read the result.

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux docs.
