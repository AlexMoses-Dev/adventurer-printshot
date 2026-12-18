# Adventurer’s Printshop

> **Source code coming soon** — This repository currently contains documentation only. I use the app in my own games. I’m preparing the browser app, blank workbooks and an example party for release here.

I started by making spell and item cards for my players. Then I needed monster sheets. By the time I was running Level Up: Advanced 5th Edition (A5E), I wanted character sheets with enough room for all the rules my players used. A spreadsheet gave me the space, but I still wanted something that felt like a character sheet at the table.

My solution was to keep the information in workbooks and let a browser application turn it into printable pages.

![Print settings beside the live play sheet for Iris Moonfall](assets/print-preview.png)

*The local app’s Live Play layout, rendered with a fictional character. The preview shows ability scores, session trackers and conditions alongside print settings.*

## One definition, several characters

Suppose two players share a class feature. I enter its description once in the definitions workbook. Each character references the same definition by ID. I can then prepare an A5 sheet for one player and an A4 sheet for the other without maintaining two copies of the rules.

The app generates new pages from my own layouts. I preview them in the browser and print them or save them as a PDF.

![Iris and Rowan share a feature by ID while printing on A5 and A4 paper respectively.](assets/shared-feature.png)

| Workbook | What it controls |
| --- | --- |
| Characters | Individual records, references to shared definitions and layout choices |
| Definitions | Reusable descriptions of features, spells, items and other rules |
| Cards | Card content, print selections and character-specific overrides |
| Monsters | Structured monster information for stat blocks and reference pages |

## At the table

- **Players** can have different print settings. The page planner organises checks, resources, features, equipment and magic. Themes, text size and density control the appearance.
- **The game master** can select an active party and see passive checks, armour class, movement and proficiencies together. A tracking page covers hit points, conditions, fatigue, strife, spell slots and exertion.
- **Between sessions** I can restore a previous workbook set locally or move a campaign using a ZIP bundle.

## What I print for a session

| Player cards | Monster reference |
| :---: | :---: |
| ![Lantern Thread spell and Tideglass Compass item cards](assets/cards.png) | ![Copper Bellfox stat block and traits](assets/monster.png) |

![Party tracker for Iris, Rowan and Fen with spaces for hit points, conditions and spell slots](assets/party.png)

*These excerpts use fictional examples rendered by the local app. Players can keep the cards in front of them while I track the party on one sheet.*

## How it fits together

The main app uses HTML, CSS and JavaScript. SheetJS reads the workbooks and JSZip handles campaign bundles. The browser can open the app directly without a build step. A shared schema registry defines the workbook structures used by the browser and Python validation tools.

I keep content retrieval separate from printing. My Python tools take lists of requested names, look for matching records and report unresolved requests for review. The browser can work from prepared workbooks without running those tools.

The local project includes tests for workbook validation, campaign loading, page planning and print output. The public overview contains no campaign workbooks, retrieved game text or third-party artwork.

## Development approach

I designed the workflow, chose how to separate shared rules from character data and designed the printed layouts. I used ChatGPT extensively to implement the application. Playing with the sheets helped me decide what to change and which features to add next.
