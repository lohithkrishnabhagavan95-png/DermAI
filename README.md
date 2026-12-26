# DermAI

A student web app that suggests a skin lesion type from a photo, saves the result to your profile, and gives a doctor view for looking up patients and sharing PDF reports.

> **This is a demo, not medical advice.** Results can be wrong. See a dermatologist about any skin concern.

## What it does

- Upload or drop a photo and get the closest of five lesion types: actinic keratosis, benign keratosis, melanoma, melanocytic nevi or basal cell carcinoma
- Read a short description, symptoms and prevention advice for each type
- Sign up and look back at past results
- Search patients and upload or remove PDF reports in the doctor view (`/doctorpanel`)

## Built with

React, Vite, Tailwind CSS, Node.js, Express, MongoDB and an image model made with Google Teachable Machine, which runs in the browser with TensorFlow.js.

## Run it

You need Node.js and MongoDB running on `127.0.0.1:27017`.

```sh
npm install
node src/Server/server.js
```

In a second terminal:

```sh
npm run dev
```

Open http://localhost:5173.

## Known limits

Run this on your own computer only, and do not use real patient data.

- Passwords are stored as plain text
- The doctor view and the API do not check who is logged in
- Uploaded photos and reports are not encrypted
- The model's accuracy has not been measured on a separate test set
