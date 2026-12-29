# references/websites.md

A website is any web project, made with the tools that suit it (Astro, Vite, Next.js, VitePress, plain HTML). AllyHub knows it by a JSON file you write in its folder and list in `allyhub.yaml`, where the person finds it; the file says how AllyHub serves it while you make it and how it is built.

- `allyhub help websites` lists the commands and prints where the SDK's `websites.md` is. Read it before writing a website's file.
- **See a page as AllyHub will**: run its dev server yourself, then `allyhub frames web <url>` takes the page's screenshot with its elements' boxes. `npx lychee` checks the built site's links and Lighthouse CI its search, accessibility and performance.
- **Nothing you do puts it online.** The person sees it on its page in AllyHub, and nobody else does. Never say it is published or live, give no address for it, and send nobody to Share, which a website doesn't have. Say that it is ready here and not online yet, and how it gets there: **Download** on its page gives the built files, which any static host takes (Cloudflare Pages, Netlify, GitHub Pages), and you can go through that with them. Where its page has a **Publish** button, that is how, and theirs to press.
