# Quill

Quill is intended to be a GM-configurable D&D 5.5e companion app built to host character sheets and campaign information, alongside a variety of campaign and world-building tools.

## Layers of Design

| Layer                  | Framework/Tool            | Purpose                                                                                                   |
| ---------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------- |
| Frontend UI            | TypeScript / React Router | To be an interactive app for D&D campaign and character management and live-play                          |
| API Client             | TypeScript Axios          | To bridge the frontend with data and rules that should be managed privately on the server.                |
| Backend Server         | Python Flask              | To store private data in database, enforce rules of the system                                            |
| Database               | SQLite                    | To store dynamic data such as users, campaigns, characters, etc...                                        |
| SRD System Rules       | JSON Schema               | To store rules, definitions, and designed structures translated from D&D System Reference Document 5.2.1. |
| D&D Content Data Packs | JSONA                     | To store content for D&D; By default, the app holds all content listed within the SRD 5.2.1.              |
## Frontend UI
Quill uses the `TypeScript` implementation of `React Router` as the framework for the frontend. The reason behind this decision was out of simplicity and safety. Quill is very structured in it's rule, so a type-safe language like `TypeScript` was more reliable than `JavaScript`. `React Router` allows Quill to benefit from `React`'s reusable `Components` while also allowing Quill to use client-side routing.

### Frontend Walkthrough
As with standard web apps, quill begins in `index.html`, which acts as a standard boilerplate landing page that redirects the user to `src/main.tsx`, where quill makes full use of it's `React Router` integration

A `RouterProvider` is defined here using the route structured designed in `src/AppRoutes.tsx`. 
``` https://devtool.tech/en/tree
/ - <App /> - Require Login
├── /legal - <Legal />
├── /setup - <Setup />
├── /login - <Login />
├── /account - <AccountSettings /> - Require Login
├── /admin - <Admin /> - Require Login
├── /campaign - Require Login
│   ├── /setup - <CampaignSetup /> - Require Login
│   └── /:campaignID - <CampaignView /> - Require Login
│       ├── /settings - <CampaignSettings /> - Require Login
│       └── /
├── /character - Require Login
│   ├── /setup - <CharacterSetup /> - Require Login
│   └── /:characterID - <CharacterSheet /> - Require Login
│       └── /edit - <CharacterEdit /> - Require Login
```

In `src/AppRoutes.tsx`, all elements that are noted with `Require Login` are pages that require Authentication. This is done via `React Router`'s `loader` calling `src/auth/requireUser.ts`, which calls `src/api/auth.ts`'s `getSessionUser()` method to authenticate whether the current user is signed in. If authentication fails, the site redirects to <Login /> page.
#### <Setup />
This page is when 
#### <Login />
This page offers a pre-existing user the ability to sign in.

Initially, this pages renders with a `loader` called `loginLoader`. This `loader` will:
1. Call `src/api/auth.ts`'s `getSessionUser()` method to authenticate whether the current user is signed in. On success, it will immediately redirect to <App />
2. Call `src/api/setup.ts`'s `isSetupNeeded()` method. This method returns `true` until an Admin account exists in the DB: `SELECT 1 FROM users WHERE is_admin = 1 AND password_hash IS NOT NULL AND deleted_at IS NULL`.

The <Login /> element will use a `loader` to populate the boolean value of `setupNeeded`. If `true`, this page will offer information on setup for the host. If `false`, the form is present with a `username` and `password` field.

Upon submission of this form, the data is sent via `loginAction`. This action will:
1. Request form data from the submitted form
2. Call `src/api/auth.ts`'s login which sends an API call to `/auth/signup` route in `server/routes/auth.py`.
	1. Check if password and username somehow were submitted invalidly
	2. Check if the `Rate-limit` has been reached 
	3. Query the database for matching user.
	4. Hash the password and match to see if they are the same.
	5. Successfully login in the user, or reject with false info.







