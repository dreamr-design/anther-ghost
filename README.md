<p align="center"><!-- theme:hero --><img src=".github/assets/hero.gif" width="100%" alt="Scrolling through the Anther Flower Studio home page"><!-- /theme:hero --></p>

<!-- theme:title --><h1 align="center">Anther</h1><!-- /theme:title -->

<p align="center"><!-- theme:tagline -->An editorial flower studio: weekly subscriptions, events, and workshops<!-- /theme:tagline --></p>

<!-- theme:badges -->
<p align="center">
  <a href="https://dreamrdesign.com/websites/anther/preview"><img src="https://img.shields.io/badge/demo-live-2433c9" alt="demo: live"></a>
  <a href="https://github.com/dreamr-design/anther-ghost"><img src="https://img.shields.io/badge/format-Ghost-2433c9" alt="format: Ghost"></a>
  <img src="https://img.shields.io/badge/version-0.1.0-2433c9" alt="version: 0.1.0">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-free-2433c9" alt="license: free"></a>
  <a href="https://dreamrdesign.com"><img src="https://img.shields.io/badge/more%20themes-Dreamr-2433c9" alt="more themes: Dreamr"></a>
</p>
<!-- /theme:badges -->

Anther Flower Studio, a fictional five-person editorial flower studio in a former print works in Kensington, Philadelphia. It sells weekly and fortnightly subscriptions (the Posy, the Armful, the Statement, and the Studio plan for offices and events), weddings and events, and small workshops, all from fourteen farms within sixty miles. The site is dressed as the studio's weekly magazine, "Anther Weekly, No. 39".

Live demo: https://dreamrdesign.com/websites/anther/preview

Source repo: https://github.com/dreamr-design/anther-ghost

<!-- theme:callout -->

> [!NOTE]
> This theme is free to use on any site, personal or commercial. The "Free theme by Dreamr" credit in the footer stays; to remove it, get a [credit-removal license](https://dreamrdesign.com/license).

<!-- /theme:callout -->

## Quick start

Zip the theme folder from inside it:

```
zip -r ../anther.zip . -x '.git/*'
```

In Ghost Admin, open Settings, Theme, choose Change theme, then Upload theme, pick `anther.zip` and activate it. Then upload `routes.yaml` in Settings, Labs, Routes, so the blog lists at `/blog/` and the home page stays the theme's.

Create one page per slug in Pages: `pricing`, `about`, `contact`. Each page wears its `page-<slug>.hbs` template; its title and meta description fill the page's own. Every service setting sits in Settings, Design & branding, Customize, on the Theme tab. Write posts as usual: `index.hbs` lists them 6 a page and `post.hbs` shows one, each with the feature image and the alt text you give it.

To check the theme against Ghost's rules, run gscan from the folder:

```
npx -y gscan@6 --v6 .
```

## Contents

- [Pages](#pages)
- [Settings](#settings)
- [Built-in services](#built-in-services)
- [Design DNA](#design-dna)
- [Fonts](#fonts)
- [License](#license)

## Pages

- `/` Anther Flower Studio: seasonal flowers, weekly, from Kensington
- `/pricing/` Subscriptions and rates: Anther Flower Studio
- `/about/` The studio: Anther Flower Studio, Kensington
- `/contact/` Write to the studio: Anther Flower Studio
- `/blog/` The journal: notes from Anther Flower Studio

The pages show the email address support@dreamrdesign.com: replace it with your own.

## Settings

- `chatsy_agent_id`: Chatsy agent id. Create a free AI chat agent at https://chatsy.ai, paste its id here, and a chat button appears on every page. Leave empty for no chat button.
- `slapform_form_id`: Slapform form id. Create a free form at https://slapform.com and paste its id here; every form on the site then delivers to your inbox with spam protection.

## Built-in services

### AI chat with Chatsy

Set `chatsy_agent_id` and a chat button in the theme's accent color appears on every page. Create an agent free at [chatsy.ai](https://chatsy.ai): it answers visitors from your own knowledge base.

### Working forms with Slapform

Set `slapform_form_id` and every form on the site (contact) delivers to your inbox. Create a form free at [slapform.com](https://slapform.com); no server needed. A form's `data-slapform-success` attribute sets its thank-you text.

## Design DNA

[DESIGN.md](DESIGN.md) describes the palette, type, spacing and signature moves so a designer or an AI assistant can extend the site in the same voice. An AI agent that reads `AGENTS.md` finds `DESIGN.md` by itself.

## Fonts

Google Fonts: Familjen Grotesk, Noto Serif Display.

## License

The `free` license: use it on any site and keep the footer credit. See `LICENSE.md`.

---

A free theme by [Dreamr](https://dreamrdesign.com). More themes: https://dreamrdesign.com
