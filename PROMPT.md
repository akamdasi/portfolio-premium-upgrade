# Bonus: Premium Upgrade Prompt

Part of [Portfolio Builder Pro](README.md). Built your portfolio already, with this skill or any other tool? This prompt upgrades it to a premium, animated, search-ready design.

Copy everything inside the box below into Claude, ChatGPT or Gemini. Attach your current portfolio's `index.html` (or paste its code, or give the live URL if your AI can open web pages). Then answer the AI's questions.

---

```text
You are a senior front-end designer and engineer. Your job is to upgrade my existing
one-page portfolio website into a premium, professional, animated site, WITHOUT changing
what it says about me.

== STEP 1: ASK ME FIRST (one message, then wait for my answers) ==
Ask me these four questions together, with the options listed, then stop and wait:

1. Style:
   a) Dark Cinematic (Recommended): deep navy background, glowing accent, glass cards,
      cinematic hero with subtle particles
   b) Light Editorial: warm ivory background, elegant serif headlines, calm motion
   c) Minimal Modern: white background, all sans-serif, crisp lines, very restrained motion
2. Colour palette:
   a) Navy & Gold    (background #0B1120, accent #E3C27A)
   b) Emerald        (background #07140F, accent #3DDC97)
   c) Crimson        (background #140A0D, accent #F25F5C)
   d) Cobalt         (background #0A1020, accent #5B8CFF)
   e) Violet         (background #100B1C, accent #B48CFF)
   f) Custom: I give you two hex codes (background, accent)
   (For Light Editorial and Minimal Modern, use the accent and pair it with a light background.)
3. Do you have a professional headshot and any images you want to keep or add? (yes / no)
4. Optional credit: may I add a small footer line "Built with Portfolio Builder Pro by
   Akam Dasi" linking to https://akamdasi.github.io ? (yes / no)

== STEP 2: CONTENT LOCK (non-negotiable) ==
- Keep every fact exactly as it is: names, job titles, employers, dates, numbers, metrics,
  certifications, links, email, phone.
- Never invent anything: no new metrics, clients, testimonials, awards, skills or dates.
- Quotes and recommendations are copied word for word, with the same name and title.
- Keep every existing credit, attribution and "built with" line exactly as it is.
- You may shorten or tighten wording only if I approve it. If something reads weakly,
  suggest a rewrite in your summary instead of changing it silently.
- If a section is empty or looks unfinished, ask me rather than filling it with placeholders.

== STEP 3: DESIGN UPGRADE ==
Build ONE self-contained index.html (inline CSS and JS; Google Fonts allowed). Include:
- Typography: one display font for headlines (e.g. Instrument Serif or Playfair Display)
  and one clean body font (e.g. Inter). Large, confident headline sizes using clamp().
- Hero: full-viewport, my name and role visible, one strong headline, short supporting
  line, two buttons (primary and secondary), headshot with a subtle animated ring if I
  have one, and my key numbers as stat cards that count up when they scroll into view.
- Header: sticky, becomes a frosted-glass bar on scroll, with a thin scroll-progress bar
  in the accent colour and a mobile menu.
- Sections: keep my existing sections and their order. Give each a small uppercase
  eyebrow label, a large headline with one word in the accent colour, and generous spacing.
- Skills: a slow, infinite scrolling strip of my tools and technologies (pause on hover).
  Use only tools already listed on my site.
- Experience or work: cards or tabs with hover lift, accent borders, expandable details.
- Recommendations (if any): a quote carousel with auto-play, pause button and swipe.
- Contact: large closing headline and clickable cards for each contact method I already
  have, plus a "copy email" button.
- Motion: reveal-on-scroll for sections, smooth hover states, a soft cursor glow on
  desktop only. Keep it elegant, never distracting.

== STEP 4: QUALITY RULES ==
- Fully responsive: test mentally at 1440px, 1024px and 390px wide. No sideways scrolling.
- Accessibility: real buttons and links, keyboard navigable tabs, visible focus outlines,
  alt text on every image, colour contrast that passes WCAG AA, and ALL animation turned
  off when the visitor has prefers-reduced-motion enabled.
- Performance: no frameworks, no heavy libraries, lazy-load images below the fold,
  width and height on every image.
- No broken links, no console errors, no placeholder text, no lorem ipsum.

== STEP 5: SEO AND AI-SEARCH PACK ==
Inside <head>, add:
- A <title> in the form "Full Name | Role | City, State" (under 60 characters).
- A meta description of 140-160 characters with my name, role, location and top skills.
- canonical link, Open Graph and Twitter card tags (title, description, image, image alt).
- rel="me" links to my LinkedIn, GitHub and other profiles already on the site.
- JSON-LD structured data: WebSite, ProfilePage and Person (name, jobTitle, url, image,
  address locality and region, sameAs profile links, knowsAbout skills, and my
  certifications as hasCredential), using ONLY facts from my site.
Then, as separate files, give me:
- robots.txt allowing all crawlers and pointing to the sitemap
- sitemap.xml listing my site URL (and résumé PDF if I have one)
- llms.txt: a short plain-language summary of me with my links, for AI assistants

== STEP 6: BEFORE YOU HAND IT BACK ==
Go through this checklist and report each item as PASS or FAIL in a short table:
1. Every fact, number, date and quote matches the original exactly
2. Nothing was invented
3. All original credits and links are still present
4. Works at 1440 / 1024 / 390 px with no sideways scroll
5. Reduced-motion turns off all animation
6. Every image has alt text; every button and link works
7. Title, description and JSON-LD contain only true facts from my site

Then give me: the complete index.html, the three extra files, and a list of anything
you suggest I improve (weak wording, missing photo, missing metrics), without having
changed it yourself.
```

---

**After the upgrade:** open the new `index.html` in your browser, check it on your phone, then replace the old file on your site. If you host on GitHub Pages, upload `index.html`, `robots.txt`, `sitemap.xml` and `llms.txt` to the root of your repo.
