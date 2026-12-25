# Company Search

A search page over a list of 600 made-up companies, built for the FileSure take-home project.

**Live page:** https://hsdeeksha.github.io/company-search/

## What it does
- Finds companies by name, old name or company number
- Handles common spelling and spacing mistakes, such as "blue peek"
- Filters by state and status
- Shows details that help tell similar companies apart
- Suggests what to try when nothing matches

## How it works
Plain HTML, CSS and JavaScript in one file (`index.html`). The company data is inside the page, so no server is needed.

## Limitations
- Initials (such as "BPL") and sound-alike spellings (such as "bloopik") are not matched
- A real register would need server-side search

## AI use
Built with Claude. The full chats are in the `ai-chats` folder.
