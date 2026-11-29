<p align="center"><img src="docs/images/icon.png" width="112" alt="Editorial AI app icon"></p>

<h1 align="center">Editorial AI</h1>

<p align="center"><strong>Make AI-written text sound like a real person wrote it.</strong></p>

<p align="center">Free · runs in your browser · bring your own Google Gemini key</p>

![Editorial AI with a stiff, robot-sounding paragraph typed on the left and an Analyze button ready](docs/images/editor.jpg)

## Paste it, then analyze

Write or paste your text on the left. Press **Analyze** and the app points out the spots that sound like a chatbot (words like "delve" and "tapestry", or empty phrases). Pick **Flash** for a quick check or **Deep Think** for a slower, more careful one.

## Fix it with one click

Hover over a suggestion to see exactly which words it means. Accept one fix, or accept them all.

## Bring a web page

Paste a link to a blog post and the app pulls in the text for you (this part needs a free Firecrawl key).

## Get started

Run it on your computer (see below), open the page it gives you, and paste your own [Google Gemini key](https://aistudio.google.com/apikey) when it asks. Your key is only used to talk to Google.

## Build it yourself

Run `npm install`, then `npm run dev`. The writing rules the AI follows live in `style_guide.md`, so you can edit them to change its taste.
