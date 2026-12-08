# Versalo landing page

A one-page landing page for **Versalo**, a fictional Shopify app that translates a whole store into 30 languages in one click. It is written for Shopify store owners.

## What's inside

- `index.html`: the whole page. CSS and JavaScript are inline, with no frameworks, external fonts or third-party scripts, so it loads fast on mobile.
- `og.png`: the 1200×630 social sharing image.

## Features

- Hero with the headline "Sell in 30 languages by Friday", three benefit blocks, and a Starter pricing card ($19/month).
- Signup form (name and email) validated in JavaScript. Each error appears next to its field, linked with `aria-describedby` and flagged with `aria-invalid`. A valid submit shows a success message without reloading the page.
- On a successful signup it pushes `{event: "generate_lead", plan: "starter"}` to `window.dataLayer` for Google Tag Manager. Invalid submits push nothing.
- SEO and social tags (title, description, canonical, Open Graph) point to `https://giovannircl.github.io/versalo/`.
- Responsive down to 390px phone width with no horizontal scrolling.

## Running it

Open `index.html` in a browser. To publish, push this folder to the `versalo` repository and turn on GitHub Pages.
