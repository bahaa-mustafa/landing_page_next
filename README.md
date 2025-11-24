# Professional Frontend Developer Landing Page

A modern, professional landing page built with Next.js, TypeScript, and Tailwind CSS.

## Features

- **Hero Section**: Compelling headline and call-to-action
- **Features Section**: Highlights key expertise areas
- **CTA Section**: Clear conversion-focused call-to-action
- **Responsive Design**: Mobile-first, fully responsive
- **Professional Styling**: Corporate design with subtle animations

## Tech Stack

- Next.js 14+
- TypeScript
- Tailwind CSS
- React 18

## Getting Started

First, install the dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Project Structure

```
├── app/
│   ├── layout.tsx      # Root layout with metadata
│   ├── page.tsx        # Main landing page
│   └── globals.css     # Global styles
├── components/
│   ├── Hero.tsx        # Hero section component
│   ├── Features.tsx    # Features section component
│   └── CTA.tsx         # Call-to-action section component
└── ...
```

## Customization

- Update email address in `components/CTA.tsx`
- Modify content in each component file
- Adjust colors in `tailwind.config.ts`
- Update metadata in `app/layout.tsx`

## Build

To create a production build:

```bash
npm run build
```

To start the production server:

```bash
npm start
```
