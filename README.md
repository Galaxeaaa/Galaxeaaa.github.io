# Personal Website for Cheng Wang

## Getting Started

### Prerequisites

Install [Node.js](https://nodejs.org) 24 (npm is bundled with it). The version is pinned in `.nvmrc`, which CI also uses. On macOS with Homebrew:

```bash
brew install node@24
```

`node@24` is not added to your `PATH` automatically, so follow the instructions Homebrew prints after installing.

### Install Dependencies

```bash
npm install
```

### Development

```bash
npm run dev
```

Opens at `http://localhost:3000` with hot reload.

### Production Build

```bash
npm run build
npm run start
```