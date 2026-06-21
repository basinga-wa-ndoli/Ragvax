# ArtSpace

ArtSpace is a curated digital gallery for discovering artworks, viewing artist profiles, and publishing new pieces through an admin workflow. It uses Supabase for gallery data and storage, and Gemini for generating AI-assisted artwork descriptions during upload.

## Features

- Gallery browsing with artwork detail and artist pages
- Live curator panel that highlights selected works
- Admin login, dashboard, and upload flow
- Supabase-backed artwork and artist data
- Mock data fallback when Supabase is unavailable
- AI story generation for new uploads using Gemini

## Tech Stack

- React 19 + TypeScript
- Vite
- Supabase
- Google Gen AI

## Prerequisites

- Node.js 18 or newer
- A Supabase project
- A Gemini API key

## Local Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env.local` file in the project root and add:

   ```bash
   GEMINI_API_KEY=your_gemini_api_key
   SUPABASE_URL=your_supabase_project_url
   SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

3. Make sure your Supabase project includes:

   - an `artworks` table
   - an `artists` table
   - an `art-assets` storage bucket

4. Start the dev server:

   ```bash
   npm run dev
   ```

The app runs on `http://localhost:3000`.

## Scripts

- `npm run dev` - start the local development server
- `npm run build` - create a production build
- `npm run preview` - preview the production build locally

## Notes

- If Supabase requests fail, the gallery automatically falls back to the local mock catalog.
- The admin upload flow expects the uploaded image to be stored in the `art-assets` bucket before inserting a record into `artworks`.
- Gemini is used only for generating gallery-style descriptions during upload; the rest of the app works without it.
