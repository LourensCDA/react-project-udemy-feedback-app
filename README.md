# Feedback app (React Front to Back 2022)

The feedback app from Brad Traversy's Udemy course "React Front to Back 2022". You rate a service from 1 to 10 and write a short review. The app lists every review, shows how many there are and the average rating, and lets you edit or delete each one.

## What it uses

- React 17, with the Context API holding the feedback state (`src/context/FeedbackContext.js`)
- React Router 6: the main page and an About page
- json-server as a pretend REST API, with the data in `db.json` on port 5000
- Framer Motion for the list animations, and react-icons
- A Postman collection for trying the API: `feedback-app.postman_collection.json`

## Run it

```bash
npm install
npm run dev
```

`npm run dev` starts the API on port 5000 and the app on http://localhost:3000 together. To start them separately, use `npm run server` and `npm start`.
