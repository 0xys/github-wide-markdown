# GitHub Wide Markdown

A Chrome extension that displays GitHub markdown pages in wide format without horizontal scrolling.

## Features

- Applies only to markdown (.md) files in blob view on GitHub
- Automatically fits wide tables and content to screen width
- Eliminates the need for horizontal scrolling, improving readability
- Automatically wraps text in table cells

## Installation

1. Open `chrome://extensions/` in Chrome browser
2. Enable "Developer mode" in the top right
3. Click "Load unpacked"
4. Select this project folder
5. Open any GitHub repository page and the wide display will be automatically applied

## File Structure

```
.
├── manifest.json      # Extension configuration file
└── content.css        # Styles applied to GitHub markdown pages
```

## Target Pages

This extension applies to markdown files (`.md`) in blob view only:
- Pattern: `https://github.com/*/*/blob/*.md`
- Example: `https://github.com/user/repo/blob/main/README.md`

Note: This does not apply to repository root pages where README is displayed automatically.

## Development

- Edit `content.css` to customize styles
- After making changes, click the "Reload" button on the extensions page

## How It Works

The extension uses a URL pattern match (`*.md`) to automatically inject CSS only on markdown file pages, adjusting the layout to eliminate horizontal scrolling.

