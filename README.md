# Chat App

Real-time chat rooms in the browser. Create a room, share its link, and everyone who opens it can chat live. Built as the final project for a web development course.

## Features

- Create named chat rooms from the start page and see the list of open rooms
- Live messaging with Socket.IO: messages appear instantly for everyone in the room
- Join and leave notices when someone enters or leaves a room
- Each room is separate: messages only reach people in the same room

## Tech stack

| Part | Technology |
| --- | --- |
| Server | Node.js, Express |
| Real-time messaging | Socket.IO |
| Pages | EJS templates, HTML, CSS |
| Client | Plain JavaScript |

## Run it locally

You need [Node.js](https://nodejs.org/) installed.

```bash
git clone https://github.com/RohanRM05/chatapp.git
cd chatapp
npm install
npm start
```

Open http://localhost:3000, create a room, then open the same room in a second browser tab to chat with yourself. Use `npm run devStart` to restart the server automatically when you change the code.

The server uses the `PORT` environment variable if it is set, which is what most hosting services (for example Render) expect.

## How it works

- `server.js` serves the pages, keeps the list of rooms in memory and relays messages between users with Socket.IO.
- `public/script.js` runs in the browser: it asks for your name, joins the room and shows incoming messages.
- `views/` holds the start page (room list) and the chat room page.

Rooms and messages live only in memory, so they disappear when the server restarts. Nothing is saved to a database.
