# TAJJJR

The official web application for **TAJJJR** — a Nairobi-based collective of six engineers and designers turning bold concepts into working products through rapid weekend builds.

Built as a single-page application (SPA) with **React 19**, **Vite 7**, **React Router 7**, and **Tailwind CSS 4**, featuring a dark-mode aesthetic (`#050505`) accented with neon lime (`#CFFF24` / `#C7F246`).

---

## Features

- **Landing Page (`/`)**: Full-screen animated hero with particle and conical light-beam effects, horizontal snap-scroll project showcase carousel, recent insights blog preview, and an interactive contact section.
- **Projects Catalog (`/projects`)**: Responsive grid of featured technical builds with `IntersectionObserver`-powered infinite scrolling.
- **Blog / Knowledge Base (`/blog`)**: Article listing page with category badges, reading time metadata, and infinite-scroll pagination.
- **Our Story (`/our-story`)**: Narrative overview of TAJJJR's journey rendered as an alternating vertical roadmap timeline alongside an infinite-looping founder carousel.
- **Contact Form (`/contact` & `#contact`)**: Serverless contact form integrated with the [Web3Forms API](https://web3forms.com/) with loading, success, and error states.
- **Dynamic Error Boundary**: Route-level error handling using React Router's `useRouteError` to display HTTP status codes and recovery navigation.

---

## Tech Stack

| Category | Technology |
| --- | --- |
| **UI Library** | React 19 (`react`, `react-dom`) with TypeScript (`.ts` / `.tsx`) |
| **Build Tool** | Vite 7 (`@vitejs/plugin-react`) |
| **Routing** | React Router v7 (`createBrowserRouter`, `RouterProvider`) |
| **Styling** | Tailwind CSS v4 (`@tailwindcss/vite`), custom animations, Inter font |
| **Icons** | `lucide-react` + custom inline SVGs |
| **Form Handling** | Web3Forms REST API (`https://api.web3forms.com/submit`) |
| **Linting** | ESLint 9 (flat config with `react-hooks` and `react-refresh`) |

---

## Architecture

### High-Level Overview

```mermaid
flowchart TD
    HTML["index.html (#root)"] --> Main["src/main.tsx (RouterProvider)"]
    Main --> Router["src/router.tsx (createBrowserRouter)"]
    Router -->|errorElement| Error["Error.tsx"]
    Router -->|Root Layout| App["src/App.tsx (Scroll State + Shell)"]

    App --> Navbar["Navbar.tsx"]
    App --> Outlet["Outlet (Active Route)"]
    App --> Footer["Footer.tsx"]

    Outlet --> Home["/ : Hero + ProjectsSection + BlogSection + ContactSection"]
    Outlet --> Projects["/projects : AllProjectsPage"]
    Outlet --> Blog["/blog : AllPostsPage"]
    Outlet --> Story["/our-story : OurStory"]
    Outlet --> Contact["/contact : ContactSection"]

    Projects --> ProjectsData["src/data/projects.tsx"]
    Story --> ConstantsData["src/data/constants.ts"]
    Contact --> Web3Forms["Web3Forms API"]
```

### Routing Table

Routes are defined centrally in `src/router.tsx` with `App` as the root layout wrapper and `Error` as the root `errorElement`:

| Path | Component(s) | Description |
| --- | --- | --- |
| `/` | `Hero`, `ProjectsSection`, `BlogSection`, `ContactSection` | Main landing page |
| `/projects` | `AllProjectsPage` | Infinite-scrolling grid of all projects |
| `/blog` | `AllPostsPage` | Infinite-scrolling knowledge base / blog listing |
| `/our-story` | `OurStory` | Story intro, 3-stage roadmap timeline, and team carousel |
| `/contact` | `ContactSection` | Dedicated contact page |
| `*` (unmatched / errors) | `Error` | Dynamic error boundary displaying status code and title |

> **Note:** A detail route for individual articles (`/blog/:postId`) is planned and currently commented out in `src/router.tsx`.

### Project Structure

```text
tajjj/
├── index.html                   # HTML shell, Google Fonts (Inter), Tailwind theme/keyframes
├── package.json                 # Dependencies and npm scripts
├── vite.config.ts               # Vite config with React and Tailwind v4 plugins
├── eslint.config.js             # ESLint 9 flat configuration
├── types.ts                     # Shared TypeScript interfaces & error types
├── .env.example                 # Template for required environment variables
├── public/
│   └── founder_images/          # Static portrait assets for the six founders
└── src/
    ├── main.tsx                 # React root mounting RouterProvider
    ├── router.tsx               # Client-side route definitions
    ├── App.tsx                  # Global layout shell (Navbar, Outlet, Footer, scroll listener)
    ├── index.css                # Tailwind import, base typography, custom scrollbar
    ├── App.css                  # Root container dimensions
    ├── data/
    │   ├── constants.ts         # STORY_STAGES timeline copy & TEAM_MEMBERS roster
    │   └── projects.tsx         # Project interface and static project catalog
    └── components/
        ├── Navbar.tsx           # Fixed 3-column nav that morphs into a pill on scroll + mobile drawer
        ├── Footer.tsx           # Brand summary, navigation links, social links
        ├── Hero.tsx             # Landing hero with value proposition and CTAs
        ├── BackgroundEffects.tsx# Randomized twinkling particle field + radial/conic glow beams
        ├── Button.tsx           # Reusable primary/secondary pill button with arrow icon
        ├── ProjectsSection.tsx  # Landing horizontal snap-scroll carousel (first 5 projects)
        ├── AllProjectsPage.tsx  # Full projects grid with IntersectionObserver infinite scroll
        ├── ProjectCard.tsx      # Project card with gradient header, icon badge, and metadata
        ├── BlogSection.tsx      # Landing 3-column recent insights preview
        ├── AllPostsPage.tsx     # Full blog grid with IntersectionObserver infinite scroll
        ├── PostCard.tsx         # Individual blog post card (navigates to /blog/:id)
        ├── BlogHeader.tsx       # Reusable sticky blog header with search bar
        ├── BlogIntro.tsx        # Reusable blog page heading block
        ├── InfiniteScrollLoader.tsx # Animated loading dots / end-of-content sentinel
        ├── OurStory.tsx         # Composes StoryIntro, RoadmapItem list, and TeamCarousel
        ├── StoryIntro.tsx       # Our Story page hero header
        ├── RoadmapItem.tsx      # Alternating left/right timeline stage with central connector
        ├── TeamCarousel.tsx     # Seamless auto-scrolling horizontal founder showcase
        ├── ContactSection.tsx   # Contact details, social icons, and Web3Forms submission form
        └── Error.tsx            # Route/application error boundary display
```

### Key Architectural Patterns

- **Layout Shell & Scroll-Aware Navigation**: `src/App.tsx` attaches a window `scroll` listener with a `75px` threshold (`SCROLL_THRESHOLD`) and passes `scrolled` to `Navbar`, transitioning it from a full-width transparent bar to a centered, rounded glassmorphic header.
- **Data & Types Layer**: Shared domain interfaces (`StoryStage`, `TeamMember`, `ContactFormData`, `ErrorConfig`, `ErrorType`) live in root `types.ts`, while static content lives in `src/data/constants.ts` and `src/data/projects.tsx`.
- **Client-Side Infinite Scroll**: Both `AllProjectsPage` and `AllPostsPage` use a ref sentinel observed by the browser `IntersectionObserver` API to incrementally load batches of 9 items on scroll.
- **Styling & Theme**: Uses Tailwind CSS v4 via `@tailwindcss/vite` (`src/index.css`) alongside custom theme tokens and keyframe animations (`float`, `twinkle`, `beam`, `scroll`) configured in `index.html`.
- **Contact Form Integration**: `ContactSection.tsx` submits form data as JSON directly to `https://api.web3forms.com/submit` using `import.meta.env.VITE_WEB3FORMS_ACCESS_KEY` — no custom backend server is required.

---

## Getting Started

### Prerequisites

- **Node.js** `v18+` (Node `v20+` recommended for Vite 7 and React 19)
- **npm** (bundled with Node.js)

### 1. Clone the Repository

```bash
git clone git@github.com:tajjjjr/tajjj.git
cd tajjj
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy the example environment file and add your [Web3Forms](https://web3forms.com/) access key so the contact form can deliver submissions:

```bash
cp .env.example .env
```

Update `.env`:

```env
VITE_WEB3FORMS_ACCESS_KEY=your_web3forms_access_key_here
```

> **Note:** Without a valid `VITE_WEB3FORMS_ACCESS_KEY`, the site will still run locally, but submitting the contact form will return an error from the Web3Forms API.

### 4. Start the Development Server

```bash
npm run dev
```

Vite will start the local dev server with Hot Module Replacement (HMR), typically at `http://localhost:5173`.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server with HMR. |
| `npm run build` | Builds the production bundle into `dist/`. |
| `npm run preview` | Serves the `dist/` production build locally for verification. |
| `npm run lint` | Runs ESLint across the repository using `eslint.config.js`. |

---

## Development Notes

- **Mock & Static Data**: The projects catalog (`src/data/projects.tsx`) and blog posts (`BlogSection.tsx`, `AllPostsPage.tsx`) currently use client-side static/generated data with simulated async pagination delays.
- **Work in Progress**:
  - `index.html` currently references `/src/main.jsx` while the entry file is `src/main.tsx`.
  - `src/router.tsx` includes an import for `SinglePostPage` (with the `/blog/:postId` route currently commented out) awaiting implementation.
  - `eslint.config.js` currently targets `**/*.{js,jsx}` files; extending it with TypeScript ESLint rules is recommended as the codebase grows.
