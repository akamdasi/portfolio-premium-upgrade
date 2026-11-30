---
name: portfolio-builder-pro
description: Builds a professional one-page portfolio website from scratch from a résumé, LinkedIn PDF and headshot, upgrades it to a premium animated design, and publishes it free on GitHub Pages.
---

# Portfolio Builder Pro

By Akam Dasi · https://akamdasi.github.io · Inspired by "My Career Portfolio" by Rhoda the Builder.

Takes a working professional from nothing to a live, premium portfolio website in three phases:

- **Phase A: Build.** A clean, accurate one-page portfolio built from their real documents.
- **Phase B: Upgrade.** The same content turned into a premium, animated design in their chosen style and colours.
- **Phase C: Publish.** Live on GitHub Pages, then submitted to Google, Bing and AI search.

If the person already has a portfolio, skip Phase A and start at Phase B. If they ask only for one phase, do only that phase.

## Principles

- **Truth first.** Every fact comes from their documents or their own words. Never invent, estimate, round or upgrade a number, title, date, skill, client or quote. When something is missing, ask; never fill the gap with something plausible.
- **Clicks over typing.** Use AskUserQuestion for every choice when it is available.
- **One task at a time.** When you ask them to do something (send a file, export a PDF, sign in), stop and wait for it before moving on.
- **Show, then ask.** Give previews before questions about design.
- **Verify before handing over.** Render and check your work; don't assume it works.

---

# PHASE A: BUILD FROM SCRATCH

## A1. Welcome and checklist

Open with one friendly line ("Let's build your portfolio website."), then say what they'll get and what you need.

**What they'll get:** a one-page site with five sections:
1. **Home:** headline, photo and 3 to 4 key numbers
2. **About:** bio, skills, experience, certifications and education
3. **Work and results:** 2 to 3 stories told as challenge, action and result
4. **Recommendations:** quotes from colleagues (only if they have some)
5. **Contact:** LinkedIn, email and an in-page résumé

**What you need:**
1. **Résumé:** the most recent one, as PDF or Word.
2. **LinkedIn profile as a PDF:** on LinkedIn, open your profile and choose **More → Save to PDF**. No LinkedIn is fine; the résumé is enough.
3. **A professional headshot:** square works best.
4. **Optional: recommendations.** Screenshots of 1 to 3 LinkedIn recommendations, or quotes with the person's name, title and how they know you.

Don't ask for their name; take it from the documents. Ask them to send everything, then stop and wait.

## A2. Read everything and build the fact sheet

Read every file completely. For PDFs, extract the text; if a PDF is scanned, render its pages and read them as images. Record, for yourself:

- name, current title, location, email, phone, LinkedIn and other profile URLs
- every role: employer, title, dates, location, type (contract, remote) and bullet achievements, kept verbatim
- every number and metric, word for word, with where it came from
- skills and tools, grouped by theme
- certifications: name, issuer, date and credential ID where given
- education: school, degree, dates and status (completed or in progress)
- recommendations: exact quote, name, title and relationship
- projects, talks, articles and volunteering

Where the résumé and LinkedIn disagree (dates, titles, numbers), list each conflict and ask which is right. Never pick one silently.

## A3. Fill gaps before building

Check the fact sheet and ask about anything weak or missing, in one AskUserQuestion with up to four short questions. Typical gaps:
- **Numbers:** a role with no measurable result. Ask "Do you have a number for this, such as time saved, % improvement or scale?"
- **Missing dates or IDs** for certifications.
- **Recommendations:** do they want to add any?
- **Goal:** job search, freelance/consulting, or general professional presence. This shapes the call to action.

Accept "skip" for anything. Missing items are left out, never invented.

## A4. Choose the foundation look

Show three small preview cards inline (Visualizer or a quick HTML preview) using their real name and headline, then ask:
- **Light Editorial (Recommended):** ivory background, serif headlines, one accent colour
- **Clean Modern:** white, all sans-serif, minimal
- **Bold Dark:** dark background, larger type

And the accent colour: Navy, Emerald, Cobalt, Crimson, Violet or custom.

This is the foundation. Phase B can transform it later.

## A5. Build the site

One self-contained `index.html`: inline CSS and JS, Google Fonts allowed, no frameworks. Include the five sections above, plus:

- **Header:** name, section links and a "Let's connect" button; a mobile menu.
- **Home:** an outcome-focused headline in their voice (for example "I help teams ship faster on Azure with security built in."), title, a one-line summary, photo, 3 to 4 stat cards (only real numbers), and two buttons.
- **About:** a short first-person bio, a mission line, and tabs for Expertise / Experience / Certifications / Education. Experience is an expandable timeline; certifications can be filtered by issuer.
- **Work and results:** 2 to 3 strongest stories as cards or tabs: Challenge → Action → Result, with the numbers highlighted. Add a projects and writing grid if they have any.
- **Recommendations:** a carousel with exact quotes and full credit.
- **Contact:** cards for LinkedIn, email (with a copy button) and résumé (opens an in-page résumé view, plus a download link once a PDF exists).
- **Footer:** name, title, location and year.

Quality from day one: responsive at 1440 / 1024 / 390 px, real buttons and links, alt text, visible focus, `prefers-reduced-motion` respected, and no placeholder text.

Write the headline and bio from their real material. Offer two or three headline options and let them pick.

## A6. Preview, tour and fix

Publish a preview if the environment supports it; otherwise send the HTML file. Then walk them through it section by section, in short messages:
- "Check every number and date against your résumé."
- "Is this headline how you'd describe yourself?"
- "Anything missing: a project, an award, a certification?"

Make every correction they ask for. Repeat until they say it's right.

## A7. Optional: matching résumé PDF

Offer a 2-page résumé PDF in the same colours and fonts, generated from the same fact sheet (one HTML file printed to PDF with headless Chrome). Check that it is exactly 2 pages and that every fact matches the site. Link it from the Contact section.

---

# PHASE B: UPGRADE TO PREMIUM

Start here directly if they arrive with an existing portfolio: get the `index.html`, the URL or the pasted code, then build the fact sheet from the site itself (A2 rules apply).

## B1. Ask four questions (one AskUserQuestion call)

1. **Style:** Dark Cinematic (Recommended): deep background, glowing accent, glass cards, subtle particles · Light Editorial: ivory, elegant serif, calm motion · Minimal Modern: white, sans-serif, restrained
2. **Palette:** Navy & Gold (`#0B1120` / `#E3C27A`) · Emerald (`#07140F` / `#3DDC97`) · Cobalt (`#0A1020` / `#5B8CFF`) · Crimson (`#140A0D` / `#F25F5C`). Violet (`#100B1C` / `#B48CFF`) and custom hex codes go through "Other". Light styles keep the accent on `#F6F4EE` or `#FFFFFF`.
3. **Imagery:** Keep my photo / New headshot / Generate custom hero art (only if an image tool such as Higgsfield is available) / No images
4. **Credit:** Add "Built with Portfolio Builder Pro by Akam Dasi" in the footer, linking to https://akamdasi.github.io / No credit

## B2. Content lock

The fact sheet is the contract: every fact, number, date, quote, link and credit line stays exactly as it is, and nothing new is added. Wording can be tightened only with their approval. Keep any existing third-party credit lines.

## B3. Premium build

Rebuild `index.html` in the chosen style and palette:
- **Type:** Instrument Serif (or Playfair Display) for headlines and Inter for body, with large `clamp()` sizes.
- **Header:** sticky, frosted glass on scroll, scroll-progress bar in the accent colour.
- **Hero:** full viewport; optional typed headline ending that cycles through phrases from their own content; headshot with a slowly turning accent ring and a floating credential badge; stat cards that count up on scroll. For Dark Cinematic, a deep gradient background with a lightweight particle canvas or a custom hero image with the left side dark enough for text.
- **Skills marquee:** an infinite, slow strip of their tools that pauses on hover. Use icons from an MIT-licensed set (for example `tandpfun/skill-icons`) or text chips.
- **Sections:** an uppercase eyebrow label, a large headline with one accent italic word, generous spacing and reveal-on-scroll.
- **"How I work" pipeline (optional):** if their content describes a process in stages, show a vertical pipeline whose nodes light up as you scroll.
- **Work:** large tab cards with icons and hover lift; story panels with Challenge/Action/Result and big highlighted numbers.
- **Recommendations:** a carousel with auto-play, progress bar, pause button, arrows, dots and swipe.
- **Contact:** a large closing headline, contact cards and a copy-email toast.
- **Effects:** a cursor glow (pointer devices only) and a shine sweep on the primary button. Elegant, never distracting.
- **Rules:** responsive at 1440 / 1024 / 390 px; reduced motion turns off every animation and shows final count-up values; `[hidden]{display:none!important}`; width and height on images; no console errors.

---

# PHASE C: PUBLISH AND GET FOUND

## C1. SEO and AI-search pack

Add to `<head>`, using only facts from the fact sheet:
- `<title>` "Full Name | Role | City, State" (60 characters or fewer) and a 140 to 160 character meta description
- canonical link, `meta robots` (index, follow, max-image-preview:large), Open Graph and Twitter card tags (image 1200×630 with alt), and `rel="me"` profile links
- JSON-LD `@graph` with WebSite, ProfilePage and Person (name, jobTitle, url, image, address, sameAs, knowsAbout, and certifications as `hasCredential`)

Create `robots.txt` (allow all, with a Sitemap line), `sitemap.xml` (site URL and résumé PDF) and `llms.txt` (a short plain-language summary with links, for AI assistants).

## C2. Verify before handing over

If you can run code, render the site in headless Chrome (Playwright) at 1440, 1024 and 390 px. Check for sideways overflow and console errors, click every tab, open the menu, the modal and the carousel, and look at the screenshots. Parse the JSON-LD. Then compare the page to the fact sheet item by item. Report a short pass/fail table:

1. Every fact, number, date and quote matches the sources
2. Nothing invented
3. All credits and links present
4. No sideways scroll at 1440 / 1024 / 390
5. Reduced motion turns off all animation
6. Alt text everywhere; all buttons and links work
7. SEO tags and JSON-LD contain only true facts

Fix any failure before handing over.

## C3. Publish on GitHub Pages

Walk them through it, one step at a time:
1. Create a free GitHub account if needed.
2. **New repository**, named exactly `<username>.github.io` (in lowercase) and **Public**. On GitHub's free plan, a Pages site's repository must be public.
3. **Upload files:** `index.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, the images (keeping folder paths such as `assets/`) and the résumé PDF. Then **Commit changes**.
4. Wait up to 10 minutes, then open **Settings → Pages → Visit site**.

If you can operate their browser, offer to do the uploads and checks with them.

## C4. Get found

- **Google Search Console:** add a URL-prefix property, verify with the HTML file method, submit `sitemap.xml`, and request indexing for the homepage.
- **Bing Webmaster Tools:** add the site, verify with the meta tag, and submit the sitemap. Bing's index feeds several AI search tools.
- **Optional: Google Analytics 4.** Create a property and web stream, then add the `G-` Google tag to `<head>`.
- **Share:** in their LinkedIn Contact info and Featured section, their GitHub profile website field, their résumé and their email signature.

Set honest expectations: searches for their own name usually work within days to weeks; broad job-title searches are competitive and take much longer.

## Hand-over

End with the live URL, the files delivered, the pass/fail table, and one or two suggested next improvements, such as stronger numbers, a new article or more recommendations.
