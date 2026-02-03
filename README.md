# Whiteboard to Prototype - Live Demo

Transform whiteboard sketches into working prototypes using Claude AI.

**Try it live:** https://sarahfor.github.io/whiteboard-app-demo/

## How It Works

1. Enter your Anthropic API key (stored locally in your browser)
2. Upload a photo of your whiteboard sketch
3. Add optional instructions
4. Watch Claude generate a functional prototype
5. View your live demo instantly in the browser

## Features

- Client-side processing (your API key never leaves your browser)
- Automatic image compression
- Live demo preview in iframe
- Cost tracking
- Mobile-friendly interface

## Get an API Key

Visit [console.anthropic.com](https://console.anthropic.com/) to get your Anthropic API key.

## Local Development

This is a static HTML page that runs entirely in the browser. Simply open `index.html` in your browser.

For local development:
```bash
# Serve with any static server
python -m http.server 8000
# or
npx serve
```

## Full Version

For a Node.js server version with file management and history, see:
https://github.com/sarahfor/whiteboard-to-prototype

## Built By

Sarah Forrest - [Instagram: @sarforre](https://www.instagram.com/sarforre/)

CS Grad Student, AI Research Fellow, Your Human in the Loop
