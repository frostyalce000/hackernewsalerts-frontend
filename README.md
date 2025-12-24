# Hacker News Alerts Frontend

The frontend for [hackernewsalerts.com](https://hackernewsalerts.com) - a web application that helps Hacker News users stay updated on their activity.

## Overview

Hacker News Alerts is a service that notifies users when they receive engagement on Hacker News. The frontend provides two main features:

1. **Email Alerts**: Sign up to receive email notifications when someone replies to your comments or posts on Hacker News
2. **Web Interface**: View all comments and replies you've received in the past 24 hours without providing your email

## Features

- ✅ Email notifications for Hacker News replies and post comments
- ✅ Email verification system for secure signups
- ✅ Web-based viewer for recent comments and replies (no email required)
- ✅ Username validation against Hacker News
- ✅ Shareable URLs for viewing specific user alerts
- ✅ Blog section with MDX support
- ✅ Responsive design with Tailwind CSS
- ✅ SEO optimized with sitemap generation

## Tech Stack

- **[Astro](https://astro.build/)** - Static site generator and web framework
- **[React](https://react.dev/)** - UI library for interactive components
- **[Nano Stores](https://github.com/nanostores/nanostores)** - State management for sharing state between React islands
- **[Tailwind CSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe JavaScript
- **[MDX](https://mdxjs.com/)** - Markdown with JSX support for blog posts

## Architecture

This project uses Astro's **islands architecture** pattern:

- **Static by default**: Most of the site is server-rendered HTML for optimal performance
- **React Islands**: Interactive components are hydrated as React islands using `client:load` or `client:only` directives
- **State Management**: Nano Stores is used to share state between React islands (e.g., username from URL parameters)
- **API Integration**: 
  - Backend API handles email signups and verification
  - HNRSS reverse proxy provides Hacker News data (comments, replies, submissions)

### Component Architecture

- **Astro Components** (`.astro`): Server-rendered, static components
- **React Components** (`.tsx`): Interactive client-side components
  - `SetAlert.tsx` - Email signup form
  - `ViewAlertsContainer.tsx` - Displays comments and replies
  - `UsernameInUrlNotifier.tsx` - Syncs username from URL to store
  - `Copy.tsx` - Copy-to-clipboard functionality

## Project Structure

```
hackernewsalerts-frontend/
├── public/                 # Static assets
│   ├── favicon.svg
│   ├── meta.png           # Open Graph image
│   └── robots.txt
├── src/
│   ├── components/        # React and Astro components
│   │   ├── SetAlert.tsx   # Email signup form
│   │   ├── ViewAlertsContainer.tsx  # Main alerts viewer
│   │   ├── ViewAlert.tsx  # Individual alert display
│   │   ├── hnApi.ts       # HNRSS API client
│   │   ├── hnUsernameExists.ts  # Username validation
│   │   └── ...
│   ├── content/           # MDX blog posts
│   │   └── blog/
│   ├── pages/             # Astro pages (routes)
│   │   ├── index.astro    # Landing page
│   │   ├── view-comments-replies.astro  # Alerts viewer page
│   │   └── blog/          # Blog routes
│   ├── styles/
│   │   └── global.css     # Global styles
│   ├── consts.ts          # Global constants
│   ├── types.d.ts         # TypeScript type definitions
│   └── env.d.ts           # Environment type definitions
├── astro.config.mjs       # Astro configuration
├── tailwind.config.mjs    # Tailwind CSS configuration
├── tsconfig.json          # TypeScript configuration
└── package.json
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/frostyalce000/hackernewsalerts-frontend.git
cd hackernewsalerts-frontend
```

2. Install dependencies:
```bash
npm install
```

### Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Backend API endpoint for email signups
PUBLIC_API_ENDPOINT=https://api.hackernewsalerts.com

# HNRSS reverse proxy endpoint for fetching Hacker News data
PUBLIC_HNRSS_REVERSE_PROXY=https://your-hnrss-proxy.com
```

**Note**: You'll need to set up a reverse proxy for HNRSS as mentioned in the architecture section. The frontend calls HNRSS endpoints through this proxy to fetch:
- User submissions (`/submitted.jsonfeed?id={username}`)
- Comment replies (`/replies.jsonfeed?id={username}`)
- Post comments (`/item.jsonfeed?id={postId}`)

### Development

Start the development server:

```bash
npm run dev
```

The site will be available at `http://localhost:4321`

### Building for Production

Build the static site:

```bash
npm run build
```

The output will be in the `./dist/` directory.

### Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

## Available Scripts

| Command           | Action                                       |
| :---------------- | :------------------------------------------- |
| `npm install`     | Installs dependencies                        |
| `npm run dev`     | Starts local dev server at `localhost:4321`  |
| `npm run start`   | Alias for `npm run dev`                      |
| `npm run build`   | Build your production site to `./dist/`      |
| `npm run preview` | Preview your build locally, before deploying |
| `npm run astro`   | Run Astro CLI commands                       |

## API Integration

### Backend API

The frontend communicates with the backend API for:

- **Email Signup**: `POST /signup` - Creates a new alert subscription
- **Email Verification**: `POST /verify/{verificationCode}` - Verifies email address

See the [backend repository](https://github.com/frostyalce000/hackernewsalerts-backend) for more details.

### HNRSS Integration

The frontend fetches Hacker News data through a reverse proxy to HNRSS:

- **User Submissions**: Fetches posts submitted by a user
- **Comment Replies**: Fetches replies to a user's comments
- **Post Comments**: Fetches comments on a user's posts

The data is filtered to show only:
- Items from the past 24 hours
- Items not authored by the user themselves
- Posts that are less than 14 days old (for comments)

## Key Features Explained

### Email Signup Flow

1. User enters Hacker News username and email
2. Frontend validates username exists on Hacker News
3. Backend creates subscription and sends verification email
4. User clicks verification link
5. Email is verified and alerts begin

### View Alerts Flow

1. User enters Hacker News username (or via URL parameter)
2. Frontend fetches user's recent posts (last 14 days)
3. For each post, fetches comments from the past 24 hours
4. Fetches comment replies from the past 24 hours
5. Displays all results grouped by type

### State Management

Nano Stores is used to share the username between components:
- `UsernameInUrlNotifier` reads username from URL and updates the store
- `ViewAlertsContainer` subscribes to the store and fetches data when username changes

## Deployment

This is a static site that can be deployed to any static hosting service:

- **Vercel**: Connect your GitHub repository
- **Netlify**: Connect your GitHub repository
- **Cloudflare Pages**: Connect your GitHub repository
- **GitHub Pages**: Use GitHub Actions to build and deploy

Make sure to set the environment variables in your hosting platform's settings.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Related Projects

- [Backend Repository](https://github.com/frostyalce000/hackernewsalerts-backend) - The backend API for email signups and notifications
- [HNRSS](https://hnrss.github.io/) - Hacker News RSS feeds service

## License

See the [LICENSE](LICENSE) file for details.
