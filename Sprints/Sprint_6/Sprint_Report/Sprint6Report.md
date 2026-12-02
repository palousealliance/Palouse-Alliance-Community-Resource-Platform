# Sprint 6 Report (11/01/2026 to 12/04/2026)
## YouTube link of Sprint Video
[Sprint 6 Video](INSERT)

## What's New (User Facing)
* **Custom Production Domain (`www.palousealliance.org`)**: Migrated the live platform from the staging URL to the client's official domain (`https://www.palousealliance.org`), giving Palouse residents and partner organizations a recognizable, public-ready web address.
* **Updated Homepage Mission Description**: Refined the hero section copy on the home page to clearly highlight the Palouse Alliance's monthly organizational resource meetings, annual Networking Breakfast, and spring Family Resource Fair.
* **Search Engine Visibility**: Updated `robots.txt` and web crawler configurations so the platform is indexed and discoverable on Google and other search engines.
* **Optional Event Physical Location**: Removed physical location as a mandatory requirement when posting an event, allowing community organizers to publish virtual, hybrid, or flexible events without location validation blockers.
* **UI & Visual Polish**: Fixed misleading hover animations on non-interactive cards and corrected layout formatting issues on empty "My Events" tabs.
* **Beta Testing Completion & Final Handover**: Completed client-guided beta testing with Allison Rockwell and Christine Oakley, resolved all reported usability items, and prepared the production platform and documentation for full client handover on December 2, 2026.

## Work Summary (Developer Facing)
This final sprint focused on production deployment, custom domain routing, search engine indexing, beta testing resolution, and final system handover.

On the frontend and configuration side, we migrated the production Vercel deployment to the custom domain `https://www.palousealliance.org` ([#58](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/issues/58)) and updated [`robots.txt`](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/public/robots.txt) ([#67](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/issues/67)) to permit search engine indexing for the public production release. Based on beta testing feedback from our November 11 client consultation, we updated [`Landing.jsx`](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/pages/Landing.jsx) to expand the Palouse Alliance mission statement and core community initiatives. We also refined [`Events.jsx`](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/pages/Events.jsx) and [`EventCard.jsx`](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/components/EventCard.jsx) (along with associated stylesheets in `/styles`) to remove misleading card animations and fix empty-state formatting on the "My Events" tab.

On the backend and validation side, we updated the event submission workflow ([#59](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/issues/59)) so physical location is no longer required when creating or editing events, ensuring smooth compatibility with existing database constraints and event displays. We ran full unit, integration, regression, and user-acceptance testing across the live custom domain through our automated GitHub Actions CI/CD pipeline and Vercel production checks. Finally, we completed revisions to our IEEE 830/829 technical report and handover documentation, resolving all professor and TA formatting feedback and marking beta testing and domain deployment complete.

## Unfinished Work
We finished everything planned for Sprint 6 and closed all 56 items in the project backlog! No unfinished work remains as the platform transitions to full client ownership.

## Completed Issues/User Stories
Here are links to the issues that we completed in this sprint:
* [Change Vercel Domain](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/issues/58)
* [Disable Physical Location as a Requirement in Post Event Flow](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/issues/59)
* [Update robots.txt and other crawler restrictions](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/issues/67)
* Misleading Card Animations (UI Polish)
* Fix Empty My Events Tab Formatting (UI Polish)

## Code Files for Review
Please review the following code files, which were actively updated during this sprint, for quality:
* [Landing.jsx](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/pages/Landing.jsx): Updated homepage hero copy to better convey the Palouse Alliance's mission, monthly meetings, Networking Breakfast, and Family Resource Fair.
* [Events.jsx](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/pages/Events.jsx): Updated Post Event form validation to make physical location optional and corrected empty-state rendering on the "My Events" tab.
* [EventCard.jsx](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/components/EventCard.jsx): Refined card rendering and removed misleading hover animations.
* [robots.txt](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/public/robots.txt): Updated crawler rules so the production domain (`www.palousealliance.org`) is searchable on Google and other search engines.
* [/styles](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/tree/main/code/src/styles): Updated CSS styling files (including [EventCard.css](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/styles/EventCard.css) and [Events.css](https://github.com/palousealliance/Palouse-Alliance-Community-Resource-Platform/blob/main/code/src/styles/Events.css)) to fix empty "My Events" tab layout alignment and card animation styles.

## Retrospective Summary
Here's what went well:
* Bi-weekly meetings were enough to gather client feedback and give the team focused development time.
* Team members attended every meeting on time and were cooperative whenever rescheduling was needed.
* Our CI/CD pipeline and branch workflow allowed us to deploy custom domain updates and final beta fixes cleanly without introducing regressions right before handover.

Here's what we'd like to improve:
* Because we completed everything we planned for this final sprint and caught edge cases during beta testing, there were no major process issues to report. Confirming final domain branding and empty-state UI edge cases slightly earlier in Sprint 5 would have further reduced last-minute polish tasks.

Here are changes we plan to implement in the next sprint:
* This is the final sprint of the project (completing full handover on December 2, 2026), so no additional sprints or future feature changes are planned.