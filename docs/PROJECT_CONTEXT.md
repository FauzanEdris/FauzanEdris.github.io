# Project context

## Purpose

A professional portfolio for Fauzan Edris, a software developer based in Bali, Indonesia. It should help recruiters understand his work, contributions and technical skills. English is the initial content language. LinkedIn, GitHub, and WordPress.org (`fauzanjegstudio`, recognized with Plugin Developer and Support Contributor '26 badges) are the public profile/contact links.

## Goals and constraints

- Maintainable Nuxt application, statically generated and published via Cloudflare Pages at https://fauzanedris.my.id/; source is hosted on GitHub.
- Responsive, accessible and fast, with substantive and accurate content. Maintain the existing public site until the new version is ready and explicitly authorized for release.
- Render meaningful HTML at build time, use useful titles, descriptions, canonical URLs, robots.txt, sitemap and structured data consistent with visible content. SEO and discovery by AI systems cannot be guaranteed; no special AI file guarantees visibility.
- GitHub Pages is static: do not require server-side routes, secrets, or an always-running backend.
- The user prefers simple Indonesian communication. Do not add personal email, phone, legal name, private employment circumstances, job applications or employer source code to this public repository.

## Verified content

Fauzan has developed and maintained team products at Jegstudio. He had primary responsibility for Jeg Kit and led development and maintenance of Profecient and Magnitude. He contributed to JNews and Gutenverse. Avoid implying he created these team products alone, inventing statistics or claiming unreleased work was released. His thesis was a teaching assistant information system built using Nuxt.js, Node.js, Express.js and MongoDB, where candidates register and select course schedules. He studied Computer Systems with a Networking specialization at ITB STIKOM Bali.

Experience includes PHP, JavaScript, SQL, HTML5, CSS3, React.js, jQuery, Umbrella JS, Vue.js, Nuxt.js, Node.js, Express.js, CodeIgniter 3, Socket.IO, Bootstrap, MySQL, MongoDB, REST APIs, AJAX/JSON, WordPress, Elementor, Gutenberg, WooCommerce, WPML, Git, SVN, and AI coding tools. Independent and academic projects include SIAS (Teaching Assistant Information System with public Frontend and Backend repositories), SAB (Sistem Antrian Bireuen), and TAKBIR (Tanya Kantah Bireuen). Do not invent skills or claims. Confirm unclear details with Fauzan.

## Deployment

Develop on `dev/main`; Cloudflare Pages builds `main` for the custom domain. Its build command is `pnpm generate` and its output is `dist` under the Cloudflare preset; see the README for the selected tool versions. GitHub Pages is also configured with an Actions workflow, but is not the origin of the custom domain. Preserve the domain and do not publish changes without authorization.
