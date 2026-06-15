# Movie Reviews App

> Discover movies, save favorites, and explore film details in a clean React app.

![Screenshot](./public/screenshot.png)

**Live:** https://moviereviews-ait.herokuapp.com/
**Status:** Production

## Why this project

This app exists to help movie fans browse film recommendations and manage a personal watchlist. It is targeted at casual viewers who want a lightweight movie discovery experience with favorites, search, and detail pages, without needing a heavy streaming service interface.

## Tech stack

- React 18
- Create React App
- Firebase Web SDK v9
- React Router v6
- Recoil for state management
- Bootstrap 5 for responsive layout
- Recoil Persist for local storage persistence

## Key technical decisions

- Used React Router v6 for declarative page navigation and detail routing.
- Kept global state in Recoil to share movie lists, favorites, and auth state cleanly across pages.
- Integrated Firebase for user sign-in/sign-up flows and persisted favorites data.
- Built with Create React App to simplify the development and deployment pipeline for a small production app.

## Getting started

```bash
npm install
npm run dev
```

Available scripts:

- `npm run dev` — starts the development server
- `npm run build` — builds the production bundle
- `npm start` — serves the built app from the `build` folder

## Project structure

```
public/
  index.html            # SPA entrypoint
  manifest.json         # PWA metadata
  robots.txt            # crawler rules
src/
  App.js               # main application layout and routes
  App.css              # shared app styles
  index.js             # app bootstrap
  config/
    FirebaseConfig.js   # Firebase initialization
  components/
    Footer.js          # page footer
    Header.js          # top navigation
    LeftNav.js         # sidebar filters/nav
    Rating.js           # reusable rating display
    RightNav.js         # cart/favorite panel
    SearchBar.js        # search input component
  pages/
    Cart.js            # user cart page
    Cinema.js          # cinema-themed page
    Details.js         # movie detail page
    Experiences.js     # experience-focused page
    Home.js            # landing page
    Movies.js          # movie browse page
    Profile.js         # user profile page
    Signin.js          # sign-in screen
    Signout.js         # sign-out screen
    Signup.js         # sign-up screen
  states/
    movies.js          # Recoil state for movies and favorites
```

## What I learned

- How to structure a small React SPA with reusable components and page routing.
- How to wire Firebase auth into a React app and keep user state in sync.
- How to use Recoil to manage cross-page state without prop drilling.
- Practical tradeoffs around using Create React App for fast builds versus customizing bundling.

## What I’d improve next

- Replace Create React App with Vite for faster local startup and smaller dev tooling overhead.
- Add automated tests for critical pages and auth flows.
- Improve accessibility and keyboard navigation across the app.
- Add real API data for movie listings instead of static JSON files.

## Credits

- Built with React, Firebase, Recoil, and Bootstrap.
- Inspired by simple movie browsing and review apps.
- Screenshots and mock content created during project development.
