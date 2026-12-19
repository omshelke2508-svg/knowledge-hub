# Knowledge Hub — Wikipedia-inspired website

A responsive, multi-page encyclopedia-style website built with plain HTML, CSS and JavaScript.

## Features
- Wikipedia-inspired encyclopedia layout with a sidebar and top search bar
- Responsive design for desktop, tablet and mobile
- Search across article titles, categories and summaries
- Browse articles by category
- Eight sample articles with separate article pages
- No framework or build tools required

## Run locally
1. Extract the ZIP file.
2. Open the `knowledge_hub` folder.
3. Double-click `index.html` to open it in your browser.

For a local development server, open a terminal in the folder and run:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Add an article
Open `script.js` and add another object to the `articles` array. Each article has:
- `id`: URL-friendly unique identifier
- `title`: article title
- `category`: one of the categories
- `symbol`: small icon character
- `summary`: short description
- `intro`: opening paragraph
- `sections`: array of `[heading, paragraph]` pairs

## Important
This is a front-end demo, not a real collaborative encyclopedia. It does not include user accounts, a database, moderation, citations workflow or server-side editing. The sample articles are short educational introductions.
