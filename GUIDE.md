# Portfolio Builder Pro: step-by-step guide

Build your professional portfolio website with Claude, upgrade it to premium, and publish it free. By [Akam Dasi](https://akamdasi.github.io).

Prefer a checklist that saves your progress? Use the [interactive guide](https://akamdasi.github.io/portfolio-builder/).

---

## Before you start

**You'll need:**
- Your latest résumé (PDF or Word)
- Your LinkedIn profile as a PDF (optional, but it adds detail)
- A professional headshot (square works best)
- Your best numbers: results with real figures you can back up
- Optional: 1 to 3 recommendations, with the person's name and title

**Requirements:**
- A Claude account with Skills available, used on a computer
- **Code execution and file creation** switched on in Claude's settings
- A free GitHub account
- About an hour, much of it while Claude works

Claude's menu names change from time to time. If you can't find Skills, search Claude's help centre for "upload a skill".

---

## Step 1: Download the skill

Download [portfolio-builder-pro.zip](https://github.com/akamdasi/portfolio-premium-upgrade/raw/main/portfolio-builder-pro.zip). **Don't unzip it.** Claude needs the ZIP as it is.

## Step 2: Add the skill to Claude

1. Open [claude.ai](https://claude.ai) on your computer.
2. Go to **Customize → Skills**.
3. Click **+**, then **+ Create skill**, then **Upload a skill**, and choose the ZIP.
4. Check that **Portfolio Builder Pro** is in your list and switched on.

Can't upload skills on your plan? Use the [bonus prompt](PROMPT.md) on a portfolio you already have.

## Step 3: Export your LinkedIn profile as a PDF (optional)

1. On a computer, open your LinkedIn profile.
2. Click **More** (or **Resources**) under your name, then **Save to PDF**.
3. Take screenshots of any recommendations you'd like on your site, because the PDF leaves them out.

No LinkedIn? That's fine. Your résumé is enough.

## Step 4: Start a chat and send your files

Open a **new chat** in Claude and type:

```text
Build my portfolio website
```

Claude explains what you'll get and asks for your files. Attach your **résumé**, **LinkedIn PDF**, **headshot** and any **recommendation screenshots** in one message.

## Step 5: Fill the gaps

Claude reads everything and lists what's missing or doesn't match, such as a role with no numbers, a certification with no date, or a résumé that disagrees with LinkedIn. You answer with clicks, or choose to skip. **Nothing gets invented:** anything you skip is left out, not guessed.

## Step 6: Choose your look

Claude shows small previews with your name. Pick a foundation style (Light Editorial, Clean Modern or Bold Dark) and an accent colour. You can go premium in step 8.

## Step 7: Review the preview

This is the most important step:
- Check **every number, date and job title** against your résumé.
- Click every tab, button and link, and open it on your phone too.
- Ask for changes in plain words, for example "Change the 2019 date to 2018".
- Optional: ask for a **matching 2-page résumé PDF**.

## Step 8: Upgrade to premium (bonus)

In the same chat, type:

```text
Upgrade my portfolio to premium
```

Pick a style (Dark Cinematic, Light Editorial or Minimal Modern), a palette (Navy & Gold, Emerald, Cobalt, Crimson, Violet or your own), your images and an optional credit. Claude rebuilds the design with premium motion, keeps every fact exactly as it was, adds the SEO and AI-search files, checks its work, and gives you `index.html`, `robots.txt`, `sitemap.xml` and `llms.txt`.

Built your site some other way? Use [PROMPT.md](PROMPT.md) in Claude, ChatGPT or Gemini.

## Step 9: Publish free on GitHub Pages

1. Sign in to [GitHub](https://github.com) and click **+ → New repository**.
2. Name it exactly **`yourusername.github.io`**, using your GitHub username in lowercase.
3. Choose **Public** (required on GitHub's free plan), then **Create repository**.
4. Click **uploading an existing file**, drag in all your site files and folders, then **Commit changes**.
5. Wait up to 10 minutes, then open **Settings → Pages → Visit site**.

To update later, upload the changed file again. It replaces the old one.

## Step 10: Get found on Google and Bing

1. **[Google Search Console](https://search.google.com/search-console):** add a **URL prefix** property, verify with the **HTML file**, submit `sitemap.xml`, then use **URL inspection → Request indexing**.
2. **[Bing Webmaster Tools](https://www.bing.com/webmasters):** add your site, verify with the **meta tag** (Claude can add it for you), and submit the sitemap. Bing's index also feeds AI search tools.
3. Optional: add **Google Analytics** to see your visitors.

Searches for your name usually start working within days to weeks. Broad job-title searches take much longer.

## Step 11: Share your link

- LinkedIn: **Contact info** and your **Featured** section
- Your GitHub profile's website field
- Your résumé, your email signature and every article you write

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Can't find Skills in Claude | Check your plan and that Code execution and file creation is on; search the help centre for "upload a skill"; or use [PROMPT.md](PROMPT.md) |
| Résumé and LinkedIn don't match | Claude lists each difference and asks which is right |
| No numbers for achievements | Think time saved, % improvement, scale or frequency; if none, the story is told without a number |
| Site shows a 404 | The repository must be named exactly `username.github.io`, be public, and have `index.html` at the top level |
| Images are broken | File names must match exactly, including capitals and folders such as `assets/` |
| Changes don't appear | Wait 10 minutes, then hard-refresh (Ctrl+Shift+R, or Cmd+Shift+R on a Mac) |

---

Inspired by [My Career Portfolio by Rhoda the Builder](https://rhodathebuilder.com). Questions? Connect with me on [LinkedIn](https://www.linkedin.com/in/dasiakam).
