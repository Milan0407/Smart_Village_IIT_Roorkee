# Smart Village Management Portal

CSIR-CBRI Smart Village Mission web platform for publishing public content, managing village data, and administering CMS-driven sections, media, news, events, success stories, development plans, schemes, surveys, and village-specific information.

The repository is a two-package JavaScript monorepo:

- `client`: React 19 + Vite single-page application
- `server`: Node.js + Express 5 REST API backed by MongoDB

## Table of Contents

- [Project Status](#project-status)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Main Features](#main-features)
- [Frontend Routes](#frontend-routes)
- [Backend API](#backend-api)
- [Data Models](#data-models)
- [Authentication and Security](#authentication-and-security)
- [Media Storage](#media-storage)
- [Environment Variables](#environment-variables)
- [Local Development](#local-development)
- [Seed Scripts](#seed-scripts)
- [Deployment](#deployment)
- [Useful Commands](#useful-commands)

## Project Status

The project currently includes:

- Public website with CMS-backed pages and sections
- Protected admin panel with new features
- JWT authentication with refresh tokens
- Role-based access control for admin APIs
- MongoDB/Mongoose data layer
- AWS S3 media upload and deletion
- Contact form email delivery through SMTP
- Survey upload/history/publication workflow
- Village micro-portals with events, maps, policies, self-help groups, development plans, and indicators
- EC2/Nginx/PM2 deployment guide in [deployment.md](deployment.md)
- Vercel SPA rewrite config for the frontend in [client/vercel.json](client/vercel.json)

## Architecture

```text
Client SPA
React 19, Vite, React Router, Tailwind CSS
    |
    | HTTP requests through service modules
    | JWT access token in Authorization header for admin routes
    v
Express API
/api router, middleware, feature modules, validation, services
    |
    +-- MongoDB via Mongoose
    +-- AWS S3 for uploaded media
    +-- SMTP via Nodemailer for contact email
```

Backend modules follow a controller/routes/service/validation pattern wherever the feature needs validation:

```text
server/src/modules/<feature>/
|-- <feature>.controller.js
|-- <feature>.routes.js
|-- <feature>.service.js
`-- <feature>.validation.js
```

Some modules also own their Mongoose model inside the module directory, such as `events`, `developmentPlan`, `policiesSchemes`, `selfHelpGroup`, and `villageLocation`.

## Technology Stack

### Client

| Package | Purpose |
|---|---|
| React 19 | UI framework |
| Vite 8 | Build tool and dev server |
| React Router DOM 7 | SPA routing |
| Tailwind CSS 4 | Styling |
| Axios | API requests |
| TanStack React Query | Data fetching/caching |
| React Hook Form | Admin form state |
| Zod | Client/admin validation schemas |
| TipTap | Rich text editing |
| Leaflet + React Leaflet | Village map views |
| Recharts | Indicator/data charts |
| Swiper and Embla Carousel | Sliders/carousels |
| Lucide React and React Icons | Icons |
| Yet Another React Lightbox | Gallery lightbox |

### Server

| Package | Purpose |
|---|---|
| Node.js | Runtime |
| Express 5 | REST API framework |
| Mongoose 9 | MongoDB ODM |
| MongoDB Atlas or local MongoDB | Database |
| jsonwebtoken | JWT access/refresh tokens |
| bcryptjs | Password hashing |
| Zod and Joi | Request validation |
| Multer | Multipart upload handling |
| AWS SDK S3 | Media storage |
| Nodemailer | SMTP email |
| Helmet | Security headers |
| CORS | Frontend/backend origin control |
| express-rate-limit | Public, admin, and auth rate limits |
| compression | Gzip compression |
| Winston and Morgan | Logging |
| Nodemon | Development server reload |

## Repository Structure

```text
Smart_Village/
|-- client/
|   |-- public/
|   |   |-- favicon.svg
|   |   |-- icons.svg
|   |   `-- lab-logos/
|   |-- src/
|   |   |-- admin/
|   |   |   |-- components/
|   |   |   |-- hooks/
|   |   |   |-- layouts/
|   |   |   |-- pages/
|   |   |   |-- routes/
|   |   |   |-- services/
|   |   |   |-- utils/
|   |   |   `-- validations/
|   |   |-- assets/
|   |   |-- components/common/
|   |   |-- hooks/
|   |   |-- layouts/
|   |   |-- lib/
|   |   |-- pages/
|   |   |-- routes/
|   |   |-- sections/
|   |   |-- services/
|   |   |-- utils/
|   |   |-- App.jsx
|   |   |-- index.css
|   |   `-- main.jsx
|   |-- index.html
|   |-- package.json
|   |-- vercel.json
|   `-- vite.config.js
|-- server/
|   |-- src/
|   |   |-- app.js
|   |   |-- server.js
|   |   |-- config/
|   |   |-- middleware/
|   |   |-- models/
|   |   |-- modules/
|   |   |-- processors/
|   |   |-- routes/
|   |   |-- scripts/
|   |   |-- services/
|   |   |-- shared/
|   |   `-- utils/
|   `-- package.json
|-- deployment.md
`-- README.md
```

## Main Features

### Public Website

- CMS-rendered home, about, mission/objectives, DG desk, director desk, CSIR labs, participating labs, contact, news, and success story pages
- Dynamic navigation and site settings
- News and announcement detail pages by slug
- Success story village grouping and story detail pages
- Public contact form with server-side email handling
- Lazy-loaded route bundles for faster initial loading

### Village Portal

Each village has a portal mounted at `/village/:slug`.

| Route | Purpose |
|---|---|
| `/village/:slug` | Village information, highlights, gallery, and contact sections |
| `/village/:slug/development-plan` | Development plan list |
| `/village/:slug/development-plan/:id` | Development plan detail |
| `/village/:slug/events` | Village event list |
| `/village/:slug/events/:eventSlug` | Event detail |
| `/village/:slug/map` | Village map and nearby facilities |
| `/village/:slug/policies` | Policies and schemes |
| `/village/:slug/self-help-groups` | Self-help group list |
| `/village/:slug/self-help-groups/:shgSlug` | Self-help group detail |
| `/village/:slug/indicators` | Survey/indicator dashboard |

### Admin Panel

Admin routes are mounted at `/admin/*` and are protected by `ProtectedRoute`, which checks for an `accessToken` in `localStorage`.

Included admin areas:

- Dashboard
- Page and section management
- Home section management
- Navigation management
- Media library
- News
- Announcements
- Videos
- Laboratories
- Success story villages
- Success stories
- Smart village dashboard
- Village profiles
- Development plans
- Events
- Policies and schemes
- Self-help groups
- Village locations and nearby facilities
- Surveys

## Frontend Routes

Public route definitions live in [client/src/routes/AppRoutes.jsx](client/src/routes/AppRoutes.jsx).

| Path | Component |
|---|---|
| `/` | `HomePage` |
| `/about` | `AboutPage` |
| `/about/mission-objectives` | `MissionObjectivesPage` |
| `/about/dg-desk` | `DGDeskPage` |
| `/about/director-desk` | `DirectorDeskPage` |
| `/announcements/:slug` | `AnnouncementDetailPage` |
| `/csir-laboratories/nodal-lab` | `NodalLabPage` |
| `/csir-laboratories/participating-labs` | `ParticipatingLabsPage` |
| `/participating-labs/:slug` | `LaboratoryDetailPage` |
| `/news-updates` | `NewsPage` |
| `/news/:slug` | `NewsDetailPage` |
| `/success-stories` | `SuccessStoriesPage` |
| `/success-stories/:villageSlug` | `VillageSuccessStoriesPage` |
| `/success-stories/:villageSlug/:storySlug` | `SuccessStoryDetailPage` |
| `/contact` | `ContactPage` |
| `/village/:slug/*` | `VillageLayout` nested routes |
| `/admin/*` | `AdminRoutes` |

Admin route definitions live in [client/src/admin/routes/AdminRoutes.jsx](client/src/admin/routes/AdminRoutes.jsx).

## Backend API

The Express app mounts the API router at `/api`. The router is defined in [server/src/routes/index.js](server/src/routes/index.js).

### Public and Mixed Routes

Many feature routers expose public reads and protected writes from the same base path.

| Base Path | Purpose |
|---|---|
| `/api/health` | Health check |
| `/api/auth` | Login, refresh, logout, current admin profile |
| `/api/public` | CMS public page/section content |
| `/api/home` | Home page data |
| `/api/states` | State data |
| `/api/villages` | Village data |
| `/api/village-profiles` | Village profile data |
| `/api/village-locations` | Village location and nearby facility data |
| `/api/news` | News list/detail and admin writes |
| `/api/announcements` | Announcement list/detail and admin writes |
| `/api/success-stories` | Success story list/detail and admin writes |
| `/api/success-story-villages` | Success story village list/detail and admin writes |
| `/api/videos` | Video list/detail and admin writes |
| `/api/laboratories` | Laboratory list/detail and admin writes |
| `/api/contact` | Contact form submission |
| `/api/site-settings` | Public site settings and admin update |
| `/api/development-plans` | Development plan list/detail and admin writes |
| `/api/events` | Event list/detail and admin writes |
| `/api/policies-schemes` | Policies/schemes list/detail and admin writes |
| `/api/self-help-groups` | Self-help group list/detail and admin writes |
| `/api/states/:stateId/villages/:villageId/surveys` | Published survey year list |
| `/api/states/:stateId/villages/:villageId/surveys/:year` | Published survey data by year |

### Admin-Only Routes

| Base Path | Purpose |
|---|---|
| `/api/admin/pages` | CMS page management |
| `/api/admin/sections` | CMS section management |
| `/api/admin/navigation` | Navigation management |
| `/api/admin/media` | S3-backed media library |
| `/api/admin/survey` | Survey upload |
| `/api/admin/surveys` | Survey history, publication state, deletion |

## Data Models

The server uses Mongoose models across `server/src/models` and feature module folders.

| Model | Purpose |
|---|---|
| `Admin` | Admin user credentials, role, assigned villages, refresh token, lockout fields |
| `AuditLog` | Admin action audit history |
| `State` | Indian state metadata |
| `Village` | Village identity, slug, state, address hierarchy, location, status |
| `VillageProfile` | Village hero, overview, gallery, contact, and administrative details |
| `VillageLocation` | Village map metadata and nearby facilities |
| `Survey` | Uploaded VDI/survey data by state, village, and year |
| `Page` | CMS page registry |
| `PageSection` | CMS section content, type, order, visibility, metadata |
| `Navigation` | Header/menu navigation items and hierarchy |
| `SiteSettings` | Global logo, organization, contact, social, and footer settings |
| `Media` | S3 file metadata |
| `News` | News articles and publication metadata |
| `Announcement` | Announcements and publication metadata |
| `Event` | Village events with gallery, documents, organizer, status, publish state, SEO |
| `SuccessStoryVillage` | Village grouping for success stories |
| `SuccessStory` | Story content, impact, media, village relationship, publication metadata |
| `Laboratory` | CSIR lab information |
| `Video` | Video metadata |
| `DevelopmentPlan` | Development sectors, technologies, objectives, outcomes, timeline, budget |
| `PoliciesScheme` | Policy/scheme content for villages |
| `SelfHelpGroup` | Self-help group profile, leader, members, activities, media |

Shared sub-schemas are stored in `server/src/shared` for media, documents, galleries, and SEO metadata.

## Authentication and Security

- Admin authentication uses JWT access and refresh tokens.
- Passwords are hashed with `bcryptjs`.
- Protected backend routes use `verifyJWT`.
- Authorization uses role-based middleware from `server/src/middleware/rbac.middleware.js`.
- Public, admin, and auth routes have separate rate limiters:
  - Public: 1000 requests per 15 minutes
  - Admin: 150 requests per 15 minutes
  - Auth: 10 requests per 15 minutes
- Helmet is enabled with cross-origin settings adjusted for the separate frontend.
- CORS currently allows:
  - `http://localhost:5173`
  - `https://smart-village-csir-cbri.vercel.app`
- Compression, cookie parsing, JSON body limits, request context, performance tracking, not-found handling, and centralized error handling are configured in the Express app.

## Media Storage

Uploaded files are handled by Multer in memory and stored in AWS S3.

Supported upload types:

- Images
- Videos
- PDFs

The upload flow is:

1. Admin uploads a file through the media library or feature form.
2. `server/src/middleware/upload.middleware.js` accepts images, videos, and PDFs.
3. `server/src/services/s3.service.js` uploads the buffer to S3.
4. The API stores file metadata in MongoDB, including S3 object key, URL, resource type, MIME type, and size.

## Environment Variables

### Server

Create `server/.env`.

```env
NODE_ENV=development
PORT=5000

MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<database>

JWT_ACCESS_SECRET=replace_with_a_strong_access_secret
JWT_REFRESH_SECRET=replace_with_a_strong_refresh_secret
ACCESS_TOKEN_EXPIRY=25m
REFRESH_TOKEN_EXPIRY=7d

CLIENT_URL=http://localhost:5173

AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=replace_with_access_key
AWS_SECRET_ACCESS_KEY=replace_with_secret_key
AWS_S3_BUCKET=replace_with_bucket_name

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password_or_app_password
CONTACT_RECEIVER=receiver@example.com

SUPER_ADMIN_USERNAME=admin
SUPER_ADMIN_EMAIL=admin@example.com
SUPER_ADMIN_PASSWORD=replace_with_a_strong_password
```

### Client

Create `client/.env`.

```env
VITE_API_URL=http://localhost:5000/api
```

Most client service modules read `VITE_API_URL`. `VITE_API_BASE_URL` appears only as a fallback in one state service, so use `VITE_API_URL` as the canonical variable.

## Local Development

### Prerequisites

- Node.js 18 or newer
- npm
- MongoDB Atlas cluster or local MongoDB
- AWS S3 bucket and IAM credentials for media uploads
- SMTP credentials for contact form delivery

### Install Server

```bash
cd server
npm install
```

Create `server/.env`, then start the API:

```bash
npm run dev
```

The API listens on `http://localhost:5000` when `PORT=5000`.

### Install Client

```bash
cd client
npm install
```

Create `client/.env`, then start Vite:

```bash
npm run dev
```

The app runs at `http://localhost:5173`.

### Create the First Admin

Set the `SUPER_ADMIN_*` environment variables in `server/.env`, then run:

```bash
cd server
npm run seed:admin
```

## Seed Scripts

The server contains seed scripts in `server/src/scripts`.

Package scripts:

```bash
cd server
npm run seed:admin
npm run seed:states
npm run seed:villages
```

Other seed scripts can be run directly:

```bash
node src/scripts/seedPages.js
node src/scripts/seedNavigation.js
node src/scripts/seedSiteSettings.js
node src/scripts/seedHomeSections.js
node src/scripts/seedHomeContent.js
node src/scripts/seedAboutSections.js
node src/scripts/seedAboutContent.js
node src/scripts/seedMissionObjectivesSections.js
node src/scripts/seedMissionObjectivesContent.js
node src/scripts/seedDGDeskSections.js
node src/scripts/seedDGDeskContent.js
node src/scripts/seedDirectorDeskSections.js
node src/scripts/seedDirectorDeskContent.js
node src/scripts/seedCSIRLabsSections.js
node src/scripts/seedCSIRLabsContent.js
node src/scripts/seedParticipatingLabsSections.js
node src/scripts/seedParticipatingLabsContent.js
node src/scripts/seedSmartVillageSections.js
node src/scripts/seedSmartVillageContent.js
node src/scripts/seedContactSections.js
node src/scripts/seedContactContent.js
node src/scripts/seedNewsSections.js
node src/scripts/seedNews.js
node src/scripts/seedSuccessStorySections.js
```

Additional scripts and processors are available for survey and VDI work, including:

- `src/scripts/updateSurveyData.js`
- `src/processors/vdi_processor.py`
- `src/processors/inspect_excel.py`

## Deployment

See [deployment.md](deployment.md) for the current EC2 deployment notes.

The deployment guide describes:

- AWS EC2 server
- Nginx reverse proxy and static frontend hosting
- PM2 backend process
- MongoDB Atlas
- AWS S3
- GitHub Actions deployment workflow

The frontend also includes [client/vercel.json](client/vercel.json), which rewrites all SPA routes to `index.html` for Vercel-style hosting:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

For any production frontend deployment, set:

```env
VITE_API_URL=https://your-api-domain/api
```

For the backend, configure the production origin in the CORS allowlist in [server/src/app.js](server/src/app.js).

## Useful Commands

### Client

```bash
cd client
npm run dev
npm run build
npm run preview
npm run lint
```

### Server

```bash
cd server
npm run dev
npm start
npm run seed:admin
npm run seed:states
npm run seed:villages
```

### Production Operations

```bash
pm2 status
pm2 logs smart-village-api
pm2 restart smart-village-api
sudo nginx -t
sudo systemctl reload nginx
```

## Notes for Maintainers

- Keep client API environment variables standardized on `VITE_API_URL`.
- Keep CORS origins synchronized with the deployed frontend domain.
- Do not commit real `.env` files, secrets, S3 keys, JWT secrets, or SMTP credentials.
- Update this README when routes, environment variables, storage providers, or deployment topology change.
- Use [deployment.md](deployment.md) for server handover and operations details.
