# Profile React App

A small React app that fetches a list of users from the JSONPlaceholder API and shows each one as a profile card. A search box filters the cards by name as you type. It was built as a React class exercise.

## Features

- Fetches users from `http://jsonplaceholder.typicode.com/users` when the page loads.
- Shows a card per user with a placeholder photo (from picsum.photos), full name, username, email, phone and website.
- Live search: typing in the input filters users by name (case-insensitive).
- Styling with styled-components.

## Tech stack

- React 17 (Create React App, `react-scripts` 4)
- styled-components
- Fetch API

## Project structure

```
src/
  App.js                Search input and user list
  components/Users.js   Fetches and filters users
  components/User.jsx   Single profile card
  routes/api.js         API URL
  styles/               styled-components styles
```

## Getting started

Prerequisites: Node.js and Yarn (or npm).

```bash
yarn install
yarn start
```

The app runs at `http://localhost:3000`. An internet connection is needed to load the user data and images.
