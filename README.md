# Workspace Dellias

A team workspace built as a single web page (plain HTML, CSS and JavaScript, no build step).

## Features

- **Fixed sidebar** on the left with Home, Team and Archives. It can be collapsed to show only icons.
- **Light theme** (white and green) and **dark theme**.
- **Home:** task board with columns (To do, In progress, Done), drag and drop, assignees, due dates with overdue warnings, and task deletion.
- **Team:** member profiles with photos, plus adding and removing members. Member avatars show up on Home.
- **Archives:** folders and files, with search, uploads, folder creation and deletion.
- Undo after every deletion.

Everything is saved in the browser's `localStorage`.

## Getting started

Open `index.html` in your browser. Nothing to install.

## Current limitations

- Data is stored only in the browser where it was created. There is no login or backend yet.
- Uploads store only each file's name, type, size and date, not its content.

## Design

Based on the "Workspace Harmony" design created in Google Stitch (Inter font, `#006c49` green, Material Symbols icons).
