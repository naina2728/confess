# Spicy Confessions 🔥

A mobile-first, anonymous confessions app built with React. Users can post confessions anonymously using randomized Hollywood actor pseudonyms.

## Features

- **Anonymous posting** with funny Hollywood actor pseudonyms
- **Mobile-first design** with clean black & white UI
- **Local storage persistence** - no external APIs required
- **Character limit** (480 characters) with live counter
- **Animated fire emojis** for that spicy feel
- **Responsive design** that works on all devices

## Tech Stack

- React 18
- Vite (build tool)
- Tailwind CSS (styling)
- Local Storage (data persistence)

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser to `http://localhost:3000`

## Build for Production

```bash
npm run build
```

## How It Works

- Users type their confessions in the text area
- Each confession gets a random Hollywood actor pseudonym (e.g., "Totally-Not Keanu Reeves")
- Confessions are stored locally in the browser
- The UI features animated fire emojis and a clean, mobile-first design
- No external APIs or servers required - everything runs locally

## Privacy

All confessions are stored locally in your browser's localStorage. No data is sent to external servers, ensuring complete privacy and anonymity.
