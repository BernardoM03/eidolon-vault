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
##### Authentication
In `src/AppRoutes.tsx`, all elements that are noted with `Require Login` are pages that require Authentication. This is done via `React Router`'s `loader` calling `src/loaders/requireUser.ts`, which calls `src/api/auth.ts`'s `getSessionUser()` method to authenticate whether the current user is signed in. If authentication fails, the site redirects to <Login /> page.

### Initial 
#### <Setup />
This page is when the app has just been started. To continue with the application, an `Admin` user must be created via a link printed in the server’s output when it started. It includes a one-time code that is required to create an `Admin` account. 

Initially, this pages renders with a `loader` called `setupLoader`. This `loader` will:
1. Call `src/api/setup.ts`'s `isSetupNeeded()` method. This method returns `true` until an `Admin` account exists in the DB: `SELECT 1 FROM users WHERE is_admin = 1 AND password_hash IS NOT NULL AND deleted_at IS NULL`. Upon false, this will redirect the user to <App />

If `true`, the `<Form />` is present with a `username`, `display name `and two `password` fields. Upon submission, the data is sent via `setupAction`. 

This action will:
1. Request form data from the submitted form
2. Verify if the two password fields are matching
3. Call `src/api/setup.ts`'s `completeSetup()` method, sending a post request to `/setup`
	1. Checks if the content is a JSON
	2. Checks if the token is valid
	3. Cleans and checks the validity of the username, password, and display name
	4. Generates a hash for the password and stores the account information into the `users` table of the database. Fails if the username is already taken

#### <Login />
This page offers a pre-existing user the ability to sign in.

Initially, this pages renders with a `loader` called `loginLoader`. This `loader` will:
1. Call `src/api/auth.ts`'s `getSessionUser()` method to authenticate whether the current user is signed in. On success, it will immediately redirect to <App />
2. Call `src/api/setup.ts`'s `isSetupNeeded()` method. This method returns `true` until an `Admin` account exists in the DB: `SELECT 1 FROM users WHERE is_admin = 1 AND password_hash IS NOT NULL AND deleted_at IS NULL`.

The <Login /> element will use a `loader` to populate the `Boolean` value of `setupNeeded`. If `true`, this page will offer information on setup for the host. If `false`, the `<Form />` is present with a `username` and `password` field. Upon submission of this form, the data is sent via `loginAction`. 
This action will:
1. Request form data from the submitted form
2. Call `src/api/auth.ts`'s login which sends a post request to `/auth/signup` route in `server/routes/auth.py`.
	1. Check if password and username somehow were submitted invalidly
	2. Check if the `Rate-limit` has been reached 
	3. Queries the `user` table of the database for matching user.
	4. Hash the password and match to see if they are the same.
	5. Successfully login in the user, or reject with false info.

#### <App />
This is the Homepage for Quill, and is the first element covered that is protected by the `requireUser` `loader` (See [[#Authentication]])

Initially this page renders with a `loader` called `homeLoader`. This loader will:
1. Call `getUser()` method from `src/api/users.ts` to retrieve campaign and character information tied to the user into `user` variables.
2. Call `listDrafts` method from `src/api/drafts.ts` to retrieve character creation drafts from any characters that were previously saved mid-way through into `drafts` variable.

This page loads four distinct sections: `Header`, `Campaigns`, `Characters`, and `Footer`

**Header.** This includes the website `Title` as well as three possible buttons.
- `Admin` is an optional `<Link />` element displayed only to the `Admin`, redirecting to `<Admin />`
- `Account` is a `<Link />` element displayed to all users redirecting to `<AccountSettings />`
- `Sign Out` is a button that calls `src/api/auth.ts`'s `logout` method to remove authentication and redirect to `<Login />`

**Campaigns.** This section is prefaced by the `hasCampaign` `Boolean` that reads the length of the value of `campaigns` in `user`. Additionally, only an `Admin` can create a campaign. When `hasCampaigns` is `true`, every campaign is listed and mapped to a `<CampaignCard />` element. If `false`, the page directs the user to create a campaign (if `Admin`) or utilize a link from their `GM` to join a campaign.
- Deleting a campaign opens up the `<DeleteCampaignDialog />` element

**Characters.** This section has two different sections.
- One is prefaced by the `hasCharacter` `Boolean` that reads the length of the value of `characters` in `user`. When `hasCharacters` is `true`, every character is listed and mapped to a `<CharacterCard />`
-  One is prefaced by the `hasDrafts` `Boolean` that reads the length of the value of `drafts`. When `hasDrafts` is `true`, every draft is listed and mapped to a `<DraftCard />`. A user can delete a draft by clicking the `Discard` button.
- Discarding a draft opens up the `<DeleteDraftDialog />` element.

**Footer.** This includes legal information and contains a `<Link />` redirecting to `<Legal />`

#### <Admin />

#### <AccountSettings />

#### <Join />

### Campaigns
For those who don't know, most D&D games run within what is called a Campaign. Some are called "Adventures" and others just "One-Shots," but Quill packs them all into one element.

Campaigns are the forefront of Quill's philosophy for customization, allowing for exclusive access for specific players, custom rules for character creation, and a hub for information that can be shared to the players
#### <CampaignSetup />
After creating a new campaign from `<App />`, the user is redirected to this page. If someone tries to enter this page via `URL`, this element uses a `loader` calling `src/loaders/requireAdmin.ts` that will redirect any user who is NOT an `Admin` back to `<App />`.

This page uses a `<Form />` element that takes the campaign name as an input. Upon submission, the data is sent via `setupCampaignNameAction`. This action will:
1. Request form data from the submitted form
2. Call `src/api/campaigns.ts`, generating a new `UUID`, and sends a post request to `/campaigns` API route. Will return `404`when called by a user who isn't an `Admin`, `400` upon faulty inputs, and `409` if the campaign id already exists.
	1. Checks if the content is a JSON
	2. Cleans and validates the name with `clean_name()` method
	3. Returns the `UUID` in lowercase, hyphenated form. None upon error/faulty `UUID`
	4. Insert the campaign into the `campaigns` table, and inserts the user as the `GM` in the `memberships` table of the database.
3. Redirects the user to the `<CampaignSettings />` page of the newly created campaign

#### <CampaignSettings />
This page includes all the settings that a `GM` needs to customize and setup a campaign. This page is prefaced by the `campaignID` that is within the `URL`: `/campaign/<campaignID>/settings`. With this `campaignID`, the `useLoaderData` fetches the campaign information before the page is rendered. Upon a faulty `campaignID`, an fallback is listed and allows the user to go back or to `<App />`.

Rendered onto the Settings are `3` main pages: `General`, `Rules`, and `Content`.
##### General
1. `<CampaignNameSettings />`
	1. This uses a `<Form />` element that uses `React Router`'s `fetcher`. It uses `campaignSettingsName Action` to patch the campaign element in the database with the modified name.
2. `<CampaignCampaignDescriptionSettings />`
	1. This also uses a `<Form />` element that uses a `fetcher`. It uses `campaignSettingsDescriptionAction` to patch the campaign element in the database with the modified description. 
	2. This element uses a `<Markdown />` element that renders the description in Markdown.
3. `<CampaignMemberSettings />`
	1. This maps each `user` linked to this campaign (both `GM` and `player`). Players can be 
4. `<CampaignInviteSettings />`
	1. This allows a `GM` to create `Invite` links. These links will link players to `<Join />` page to create or sign into an account that will be linked to the campaign.
	2. This element displays all `Invite` links that are currently active
##### Rules
1. `<RulesSettings />`
	1. Campaign rules are read in from type `CampaignRules`, which reads from `Rules`, which is generated from `campaign-settings.schema.json`.  This includes multiple `<Toggle />` and `<ChoiceRow />` elements linked to each rule in `CampaignRules`. Changing 
2. `<CampaignQuestionsSettings />`
	1. Custom questions that will be displayed in the character creation process can be created here. Questions are stored in `draft`, a list variable that contains `UUID``id`, `STRING` `prompt`, and a `BOOLEAN` `required`.
	2. When in edit mode, questions are rendered as `<QuestionRow />` elements and you can add new questions. Clicking the button `Add Question` will create a new element into `draft` and create a new editable `<QuestionRow />` field. You can edit the `prompt`, check true or false for `required`, and rearrange the order of the questions. You can also delete the questions
	3. When you click `Save`, the draft will be sent to `campaignSettingsQuestionsAction` and send a patch request to update campaign custom questions in the DB.
##### Content
1. `<CollectionSettings />`
	1. 



## Backend Server

`RuntimeError: quill/data/quill.db is at schema... Pre-release databases from before the schema was squashed must be deleted and recreated.`: Delete `data/quill.db` , `data/quill.db-wal`, and `data/quill.db-shm` to reset SQLite DB. This will reset all prior data
