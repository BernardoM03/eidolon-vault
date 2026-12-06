
## Tooltip Specificity
Currently, tooltips display whenever ANY relevant text is being hovered. This rework should seek to modify text that uses tooltips to be it's own HTML element, so certain text like Campaign Names, Character Names, etc... aren't subject to the tooltips.
## Limits, Sorting, and Searching for Campaigns, Characters, and Drafts
Add a distinction for `Archived` and `Active` campaigns.
#### Campaigns
1. Group Campaigns by `GM` and `Player`
2. Render at most `6` `<CampaignCard />` elements. At the bottom, next to the `New Campaign` button, add a `View All Campaigns` button that redirects to `/campaigns/all` that renders a new element `<AllCampaigns />` that lists every campaign in slightly more detailed `<CampaignCardDetailed />` element
3. Finished campaigns can move to an `Archived` section
4. Add a limit of `Active && GM` campaigns per account: `3`?
5. Sort by most recently opened or `Active` first
#### Characters
1. Sort by most recently opened or in `Active` campaigns first
2. Characters that are a part of `Archived` campaigns will display at the bottom
3. Render at most 6 characters. At the bottom, next to the `Create Character` button, add a `View All Characters` button that redirects to `/character/all` that renders a new element `<AllCharacters />` that lists every campaign in slightly more detailed `<CharacterCardDetailed />` element
4. Add a Limit of `99` characters.

## Server Hosting / Public Release / Monetization
Public sign-up, email, and password reset
Migration to Postgres database
Object storage for files and images
Tier limits enforced on the server to test the limits on free users
- Free: 1 Campaign, 6 Characters
- Paid : Unlimited Campaigns, Unlimited Characters
Stripe Checkout, webhooks, and the Customer Portal
ToS, privacy policy, and taxes