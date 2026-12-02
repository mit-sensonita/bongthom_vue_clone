# Bongthom Job Site Clone (Vue 3)

A clone of the homepage of [Bongthom.com](https://www.bongthom.com), a Cambodian job board, rebuilt with Vue 3 and Vite. I made it to practise splitting a real website into reusable components and rendering content from data.

## Tech stack

- Vue 3 (Composition API, `<script setup>`)
- Vite
- JavaScript, HTML, CSS

## What it does

- Rebuilds the Bongthom homepage layout: header, two navigation bars, left sidebar, main content and footer
- Splits the page into **14 reusable Vue components**
- Renders **100+ items** (46 job posts, 38 classified ads, RSS feeds, quick links and more) from **8 JSON data files** with `v-for`, so the content is kept separate from the UI

## Project structure

```
src/
  App.vue          Page layout
  components/      Header, Bar1, Bar2, Left, Right, Job-List, Classified-List,
                   QuickLink, Rss-Files, Organization-Type, Specail-Schedule,
                   Other-Services, Other-Announcements, Footer
  data/            JSON files for jobs, classifieds, links and announcements
  assets/          CSS and images
```

## Getting started

```bash
git clone https://github.com/mit-sensonita/bongthom_vue_clone.git
cd bongthom_vue_clone
npm install
npm run dev
```

Open the local address that Vite shows, usually http://localhost:5173

## Note

This is a learning project. It is not connected to Bongthom, and all job data is sample data stored in JSON files.

## Author

**Mit Sensonita** · [github.com/mit-sensonita](https://github.com/mit-sensonita)
