<script setup>
const siteUrl = "https://fauzanedris.my.id/"
useSeoMeta({
  title: "Fauzan Edris — Software & WordPress Developer",
  description: "Fauzan Edris is a software and WordPress developer based in Bali, Indonesia, with 6 years at Jegstudio leading Jeg Kit for Elementor, Profecient, and Magnitude.",
  ogTitle: "Fauzan Edris — Software & WordPress Developer",
  ogDescription: "Explore Fauzan Edris’s software and WordPress development work.",
  ogType: "website",
  ogUrl: siteUrl,
  ogSiteName: "Fauzan Edris",
  ogImage: `${siteUrl}images/social-preview.png`,
  ogImageAlt: "Fauzan Edris — software and WordPress developer based in Bali",
  ogImageWidth: 1200,
  ogImageHeight: 630,
  ogImageType: "image/png",
  twitterCard: "summary_large_image",
  twitterImage: `${siteUrl}images/social-preview.png`,
  twitterImageAlt: "Fauzan Edris — software and WordPress developer based in Bali",
})
useHead({
  link: [{ rel: "canonical", href: siteUrl }],
  script: [{
    type: "application/ld+json",
    innerHTML: JSON.stringify({
      "@context": "https://schema.org",
      "@type": "Person",
      name: "Fauzan Edris",
      alternateName: ["Fauzan Jeg", "Fauzan Jegstudio", "fauzanjegstudio"],
      url: siteUrl,
      jobTitle: "Software & WordPress Developer",
      worksFor: {
        "@type": "Organization",
        name: "Jegstudio",
      },
      knowsAbout: [
        "WordPress",
        "Jeg Kit for Elementor",
        "Elementor",
        "WooCommerce",
        "PHP",
        "JavaScript",
        "React.js",
        "REST APIs",
      ],
      sameAs: [
        "https://www.linkedin.com/in/fauzanedris/",
        "https://github.com/FauzanEdris",
        "https://profiles.wordpress.org/fauzanjegstudio/",
      ],
    }),
  }],
})

const skills = [
  "PHP",
  "JavaScript",
  "SQL",
  "HTML5 & CSS3",
  "React.js",
  "jQuery",
  "Umbrella JS",
  "Vue.js",
  "Nuxt.js",
  "Node.js",
  "Express.js",
  "CodeIgniter 3",
  "Socket.IO",
  "Bootstrap",
  "MySQL",
  "MongoDB",
  "REST APIs",
  "AJAX & JSON",
  "WordPress",
  "Elementor",
  "Gutenberg",
  "WooCommerce",
  "WPML",
  "Git & SVN",
  "AI Coding Tools",
]
</script>

<template>
<div>
<header>
  <nav class="wrap" aria-label="Main navigation">
    <a class="brand" href="#top">fauzan<span>.</span></a>
    <div class="nav-links">
      <a href="#work">Work</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>
</header>
<main id="top">
  <section class="wrap hero" aria-labelledby="hero-title">
    <div>
      <div class="eyebrow">Software Developer · PHP, JavaScript, WordPress &amp; Backend · Bali, Indonesia</div>
      <h1 id="hero-title">Building for<br>the <span>web.</span></h1>
      <p class="intro">Hi, I’m Fauzan Edris. I have 6 years of experience building, maintaining, and supporting commercial web products—from backend APIs and security fixes to user-facing interfaces.</p>
      <div class="actions">
        <a class="button" href="#work">Explore my work ↘</a>
        <a class="text-link" href="https://www.linkedin.com/in/fauzanedris/">Find me on LinkedIn ↗</a>
      </div>
    </div>
    <div class="hero-note"><strong>Thoughtful development.</strong>From new features and security hardening to the details that keep products running.</div>
  </section>

  <section id="work" class="section wrap">
    <div class="section-head">
      <div class="section-label">01 / Selected work</div>
      <div>
        <h2>Products, problems, and the work behind them.</h2>
        <p>Commercial team products I helped build and maintain at Jegstudio, alongside independent and academic web applications.</p>
      </div>
    </div>

    <div class="work-group">
      <div class="work-group-head">
        <h3>Jegstudio Products</h3>
        <p>Commercial WordPress themes and plugins I helped develop, maintain, and support at Jegstudio (2020–2026), with a focus on my contributions.</p>
      </div>
      <ProjectList group="work" />
    </div>

    <div class="work-group">
      <div class="work-group-head">
        <h3>Independent &amp; Academic Projects</h3>
        <p>Full-stack and real-time web applications built independently and for university coursework.</p>
      </div>
      <ProjectList group="personal" />
    </div>
  </section>

  <section id="about" class="section wrap">
    <div class="section-head">
      <div class="section-label">02 / About</div>
      <div><h2>Curious about how things work. Committed to making them better.</h2></div>
    </div>
    <div class="about-grid">
      <div>
        <p>Over six years at Jegstudio, I developed, maintained, and supported commercial WordPress themes and plugins—building React.js dashboards, Elementor and WooCommerce widgets, REST/demo APIs, AJAX revision handling, WPML compatibility, and security fixes (XSS prevention, input/output sanitization, and nonce validation).</p>
        <p>I hold a Bachelor’s degree in Computer Systems (Networking specialization) from ITB STIKOM Bali. Earlier in my career, I also worked as a computer lab teaching assistant (SQL/MySQL, PHP, and introductory C++) and provided on-site IT support at Pacto Convex during the 2018 IMF–World Bank Annual Meetings.</p>
      </div>
      <div>
        <div class="section-label">Tools &amp; technologies</div>
        <div class="skill-list">
          <span v-for="skill in skills" :key="skill">{{ skill }}</span>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="contact">
    <div class="wrap">
      <div class="section-label">03 / Get in touch</div>
      <h2>Let’s build something useful.</h2>
      <p>Open to Software Development, Full-Stack, WordPress, and Backend roles. Feel free to connect on LinkedIn or check my public profiles below.</p>
      <div class="contact-links">
        <a href="https://www.linkedin.com/in/fauzanedris/">LinkedIn ↗</a>
        <a href="https://github.com/FauzanEdris">GitHub ↗</a>
        <a href="https://profiles.wordpress.org/fauzanjegstudio/">WordPress.org ↗</a>
      </div>
      <p class="contact-note">WordPress.org profile (<strong>fauzanjegstudio</strong>) recognized with <strong>Plugin Developer</strong> and <strong>Support Contributor ’26</strong> badges.</p>
    </div>
  </section>
</main>
<footer>
  <div class="wrap">
    <span>© Fauzan Edris</span>
    <span>Made in Bali, Indonesia.</span>
  </div>
</footer>
</div>
</template>
