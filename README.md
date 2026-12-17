# Reading Extension

A Chrome extension that reads selected text aloud from any web page and highlights each word as it is spoken. I built it to explore accessibility and browser extensions.

![The extension window with a text box, voice list, speed control and playback buttons](docs/window.png)

## What it does

- Reads any text you select on a page
- Lets you edit the text before listening
- Highlights the current word on the page, with voices marked `sync`
- Offers every voice available in your browser
- Adjusts the speed, and can pause, resume or stop

## Install

1. Download or clone this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose this folder.

## How to use it

1. Open a web page and click the extension's icon.
2. Click **Select text**, then drag over the text you want to hear.
3. Choose a voice and click **Read**.

## How it's built

Plain JavaScript on Chrome's Manifest V3, with no dependencies.

| File | Role |
|---|---|
| `background.js` | Opens the reader window and keeps it to one at a time |
| `content.js` | Captures the selection and highlights words on the page |
| `popup.js` | Controls the voices, speed and playback |
