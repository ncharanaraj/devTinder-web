# DevTinder · React client

[![DevTinder](https://raw.githubusercontent.com/ncharanaraj/ncharanaraj/main/DevTinder.png)](https://devtinder.website/)

[Live demo](https://devtinder.website/) · Sign in to browse profiles, connect and chat.

This React and Redux Toolkit client is the frontend of a MERN project. The [Node.js API](https://github.com/ncharanaraj/devTinder-Backend) handles persistence and real-time messaging.

## Run locally

1. Start the [backend](https://github.com/ncharanaraj/devTinder-Backend#local-setup) on port 3000.
2. With a current Node.js LTS release and npm installed, run the following in this directory.

```sh
npm ci
npm run dev
```

Open http://localhost:5173. Use this exact hostname and port because the API allows that development origin. If Vite selects a different port, free port 5173 and restart it.

## Follow a feature through the code

| Workflow | Starting point |
| --- | --- |
| Browse profiles | [Feed](src/components/Feed.jsx) and [user cards](src/components/UserCard.jsx) |
| Review requests | [Requests](src/components/Requests.jsx) and [request state](src/utils/requestSlice.js) |
| Chat | [Chat view](src/components/Chat.jsx) and [Socket.IO connection](src/utils/socket.js) |

[Redux Toolkit](src/utils/appStore.js) separates user, feed, connection and request state. [API configuration](src/utils/constants.js) selects the local server on localhost. A deployed host must proxy `/api` and support Socket.IO at `/api/socket.io`.

## Checks

Run `npm run lint` and `npm run build`. For an end-to-end check, use two local test accounts. Send a connection request, accept it from the second account and exchange chat messages. Refresh both sessions to check persistence.
