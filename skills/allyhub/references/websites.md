# references/websites.md

A website is any web project, made with the tools that suit it (Astro, Vite, Next.js, VitePress, plain HTML). AllyHub knows it by a JSON file you write in its folder and list in `allyhub.yaml`, where the person finds it; the file says how Studio serves it while you make it and how it is built.

- `allyhub help websites` lists the commands and prints where the SDK's `websites.md` is. Read it before writing a website's file.
- **See a page as Studio will**: run its dev server yourself, then `allyhub frames web <url>` takes the page's screenshot with its elements' boxes. `npx lychee` checks the built site's links and Lighthouse CI its search, accessibility and performance.
- **Hosting**: the CLI publishes nothing. The built site is a folder of files, which deploys to any host.
