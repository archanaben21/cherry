CHERRY — Project documentation
Project status
Live
CHERRY 🍒
Your personal collection of life.

- Live app: cherry-rose.vercel.app
- Source code: GitHub repository
- Current branch: main
- Latest confirmed commit: bd020cb
- Stack: React, Vite, Dexie, IndexedDB, Leaflet and PWA.

1. Documents to maintain
Document	What it explains
Product Requirements	Vision, purpose, users and features
Software Architecture	How the frontend, components and storage connect
Database Documentation	Tables, fields and relationships
Feature Documentation	What each page currently does
File Inventory	Every source file and its responsibility
UI/Design System	Colours, typography, layouts and logo
Deployment Guide	GitHub, Vercel, PWA and iPhone installation
Security & Privacy	Current limitations and future protections
Development Roadmap	Completed, pending and planned work
Developer Guide	How to run, test, edit and publish CHERRY

2. Current architecture
User interface

Desktop browser / iPhone Safari / Home Screen PWA
React + Vite

index.html → main.jsx → App.jsx
Components

Home, Explore, Notes, Social, Profile, Settings
Services

dataService.js, socialPosts.js
Dexie / IndexedDB

Memories, notes, collections
localStorage

Profile, settings, social posts
The important distinction: CHERRY currently uses local browser storage. Vercel hosts the application, but does not provide cloud data synchronisation.

3. What is already built
Implemented in current code
- Home dashboard and search.
- Memory creation, editing and deletion.
- Memory photographs and location information.
- Map using Leaflet.
- Notes management.
- Collections and memory organisation.
- Social feed with posts, likes and comments.
- Profile editing and photo.
- Settings and light/dark appearance.
- PWA installation configuration.
- Cherry SVG logo and iPhone PNG icon.
- GitHub and Vercel deployment.

4. File inventory
These are the files currently visible in your GitHub repository.

PROJECT ROOT
File	Responsibility
package.json	Dependencies and scripts
package-lock.json	Dependency lockfile
index.html	Browser entry page and metadata
vite.config.js	Vite and PWA configuration
.gitignore	Files excluded from Git
.oxlintrc.json	Lint configuration
README.md	Currently a minimal placeholder
LICENSE	Repository licence
PUBLIC
File	Responsibility
apple-touch-icon.png	iPhone Home Screen icon
cherry-icon.svg	Cherry app logo
favicon.svg	Browser favicon
icons.svg	SVG icon assets
SRC
File	Responsibility
App.jsx	Main app logic and navigation
App.css	Additional general styling
index.css	Global styles
main.jsx	React entry point
COMPONENTS
File	Responsibility
HomeDashboard.jsx	Home dashboard
MemoryMap.jsx	Memory map
ProfileEdit.jsx	Profile editing
ProfilePosts.jsx	Profile post gallery
Settings.jsx	App settings
SocialFeed.jsx	Social feed
DATABASE AND SERVICES
File	Responsibility
database/db.js	Dexie database definition
services/dataService.js	Memory, note and collection operations
services/socialPosts.js	Local social post storage
STYLES
File	Responsibility
cherry.css	Main visual system
cherry-layout.css	Layout and navigation
cherry-home.css	Home page
cherry-map.css	Maps
cherry-profile.css	Profile
cherry-social.css	Social
cherry-settings.css	Settings
cherry-themes.css	Light and dark themes
ASSETS
- hero.png
- react.svg
- vite.svg
These also exist in the repository; the React and Vite SVGs appear to be starter assets.

5. Future development direction
My recommended development sequence:
1. Stabilise the current application
   
   Test all pages on desktop and iPhone. Improve responsive layouts and error handling.
2. Backup and restore
   
   Allow users to export and restore their memories, notes, collections and profile.
3. Sign-up and sign-in
   
   Add proper account creation, login, logout, session management and account recovery.
4. Cloud database
   
   Add user-owned records and secure access policies.
5. Cross-device synchronisation
   
   Make Windows and iPhone display the same account data.
6. Real social functionality
   
   Friends, public/private posts, server-side likes and comments, and visibility controls.
7. Production readiness
   
   Security testing, notifications, privacy policy, backups and monitoring.
Important: We should protect existing local memories before introducing account-based storage. We must not accidentally erase or overwrite them during migration.

6. The documentation package I recommend
I would keep these documents in a docs folder inside your GitHub project:
CHERRY/
│
├── docs/
│   ├── 01_PRODUCT_REQUIREMENTS.md
│   ├── 02_SYSTEM_ARCHITECTURE.md
│   ├── 03_DATABASE_DESIGN.md
│   ├── 04_FEATURE_DOCUMENTATION.md
│   ├── 05_FILE_INVENTORY.md
│   ├── 06_UI_DESIGN_SYSTEM.md
│   ├── 07_DEPLOYMENT_GUIDE.md
│   ├── 08_SECURITY_AND_PRIVACY.md
│   ├── 09_DEVELOPMENT_ROADMAP.md
│   └── 10_DEVELOPER_GUIDE.md
│
├── public/
├── src/
├── index.html
├── package.json
└── vite.config.js
This will become CHERRY's permanent technical documentation, updated as the app evolves.

My recommendation: Keep documentation inside GitHub alongside the source code. That way, every future version of CHERRY has its own record of what changed, how it works and what comes next.
