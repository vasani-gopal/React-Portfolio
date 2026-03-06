# React Portfolio (Bootstrap)

A modern, responsive personal portfolio built with React, HTML, CSS, Bootstrap 5, and a touch of vanilla JS for reveal-on-scroll animations.

## Run locally

- Install deps (already present in `package.json`):
  - `npm install`
- Start dev server:
  - `npm start`
- Open http://localhost:3000

## Customize

- Update your name/role in `src/components/Hero.jsx`.
- Replace the profile image URL in `src/components/About.jsx`.
- Edit skills in `src/components/Skills.jsx`.
- Edit projects (images, links, descriptions) in `src/components/Projects.jsx`.
- Update social links in `src/components/Contact.jsx` and `src/components/Footer.jsx`.
- Replace `public/resume.pdf` with your actual resume file.

## Tech

- React (Create React App)
- Bootstrap 5 (CDN) + Bootstrap Icons
- CSS animations + IntersectionObserver for section reveals

## Build

Create production build:

```
npm run build
```

The output will be in the `build/` directory.
