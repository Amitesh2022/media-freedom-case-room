# Media Freedom Case Room

## One-sentence benefit

Helps media organisations protect editorial independence and coordinate platform-removal cases.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Media freedom workspace](docs/screenshot.png)

## Main features

- See media freedom cases and responsible teams.
- Search by newsroom, platform, owner or stage.
- Add a new safeguard review.
- Move cases through review and approval.
- Find urgent cases quickly.

## Technology used

Angular runs the screens and Spring Boot runs the shared service. The project uses TypeScript and Java.

## Installation instructions

Install Java 21, Maven and Node.js. Run `cd backend && mvn spring-boot:run` in one terminal. Run `npm ci && npm start` in another.

## Commercial licensing/contact

For commercial use or collaboration, contact Amitesh2022 through the GitHub profile.

## Business problem and users

Newsrooms need a clear way to handle source-protection concerns, ownership questions and unfair platform removals. This product helps editors, legal teams and media authorities coordinate action.

## Key workflows

Review media freedom cases, search for a newsroom or platform, add a case, assign an owner and follow the decision to approval.

## Angular highlights

Angular keeps screens, shared information and updates organised. It supports fast page updates and includes automated checks for the main screen.

## Java backend highlights

The Java service lists, searches, creates and updates media freedom cases. It checks incoming information, returns clear errors and provides a health check.

## Architecture and state flow

The browser calls the Java service. The service checks and saves each case, then returns the latest information to the screen.

## Accessibility and responsive behaviour

The product uses clear headings, labelled controls, keyboard-friendly actions and a layout that changes for smaller screens.

## Verification commands

`npm test -- --watch=false`, `npm run build`, and `cd backend && mvn test package`.

## Project structure

`src` contains the Angular product, `backend` contains the Java service, and `docs` contains the screenshot and demo.

## Tradeoffs

Example records are stored only while the Java service is running. A live product would connect to newsroom, platform and evidence services.

## Roadmap

Add confidential evidence, deadlines, ownership records, platform notices, secure access and regulator-ready reports.
