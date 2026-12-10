---
title: "SEO Basics for Solo Developer Blogs"
date: "2026-12-10T18:00:39.688Z"
draft: false
tags: ["solo-developer", "cross-border-payments", "indie-saas"]
distribute: true
distributed: devto
---

# SEO Basics for Solo Developer Blogs

You write a post, hit publish, and wait for the traffic. Nothing happens. The problem usually isn't your writing—it's that search engines can't figure out what your post is about or why it deserves to rank. SEO for a solo developer blog isn't about gaming algorithms; it's about removing friction between your content and the people searching for it. Here's what actually moves the needle when you're a team of one.

## Get the Technical Foundation Right First

Before keywords or backlinks, make sure crawlers can index your site cleanly. Most static site generators (Hugo, Eleventy, Astro, Jekyll) give you 80% of this for free—but only if you configure it.

**Sitemap and robots.txt.** Generate a `sitemap.xml` and reference it from `robots.txt`. In Hugo, `hugo --enableGitInfo` plus a sitemap template handles this. Verify the sitemap loads and lists your posts.

**Canonical URLs.** If your content appears at both `example.com/post` and `example.com/post/`, pick one and set a canonical tag. Most generators do this automatically, but check.

**Page speed.** Static sites are fast by default, but watch for oversized images. Compress to WebP, add `width`/`height` attributes to prevent layout shift, and lazy-load below-the-fold images. Run Lighthouse once; fix anything red.

**Mobile rendering.** Test on an actual phone, not just a resized browser window. If your code blocks overflow horizontally, fix the CSS—Google indexes the mobile version of your site.

## Write for Search Intent, Not Just Keywords

Keyword stuffing died years ago. What matters is matching the intent behind a query. Someone searching "docker compose healthcheck example" wants a working YAML snippet, not a 2,000-word history of containers.

Do lightweight keyword research: type your topic into Google and note the autocomplete suggestions. Those are real queries. Then look at what ranks—are they tutorials, comparisons, or reference docs? Match that format.

Structure each post so both humans and crawlers can parse it quickly:

- **One clear H1** that states the topic plainly. "Fixing CORS Errors in Express" beats "My CORS Journey."
- **Descriptive H2s** that mirror how people search. "How to Set the Access-Control-Allow-Origin Header" is a heading that ranks.
- **A direct answer early.** Put the solution in the first 100 words, then explain. This satisfies both skimmers and featured-snippet extraction.
- **Code blocks with context.** Label the language for syntax highlighting and add a sentence explaining what the snippet does.

Don't chase high-volume head terms like "JavaScript tutorial." Go after long-tail queries where you can realistically rank: specific error messages, library version upgrades, niche tool comparisons.

## Nail the On-Page Details

These are small, mechanical wins that compound across every post.

**Title tags and meta descriptions.** Keep titles under 60 characters and descriptions around 150. Write them by hand—don't let the generator truncate your first paragraph. A good description reads like ad copy: "Learn how to fix the 'module not found' error in Node 20 with three concrete steps."

**Internal linking.** Link related posts to each other with descriptive anchor text ("see my guide to PostgreSQL indexing" rather than "click here"). This spreads authority and keeps readers on your site longer. After publishing a new post, go back and add links from two or three older posts.

**Structured data.** Add JSON-LD `Article` or `BlogPosting` schema. Most generators have a template for this. It helps search engines understand authorship and publish dates, and can earn rich results.

**URLs.** Short, lowercase, hyphenated, and stable. `/posts/node-module-not-found` is better than `/2024/03/15/fixing-that-annoying-error/`. Never change a URL without a 301 redirect.

## Build a Little Authority

Backlinks still matter, but you don't need a link-building campaign. You need to be findable in the places developers already look.

- **Answer questions where they're asked.** When you solve a problem on Stack Overflow or in a GitHub issue, link your write-up if it genuinely helps. Don't spam.
- **Cross-post with canonical tags.** Publish on Dev.to or Hashnode with a canonical URL pointing back to your blog. You get exposure without splitting ranking signals.
- **Keep a consistent publishing cadence.** Two solid posts a month beats a burst of ten followed by silence. Search engines reward freshness and consistency on active sites.
- **Submit to aggregators sparingly.** Hacker News and Reddit can drive traffic spikes, but they rarely produce lasting ranking gains. Treat them as distribution, not SEO.

## Next Steps

Pick three actions and do them this week:

1. **Audit your technical base.** Load your sitemap, run Lighthouse on your homepage and one post, and confirm canonical tags are present in your HTML source.
2. **Rewrite the titles and meta descriptions** of your five most-visited posts using the 60/150 character guidance.
3. **Add internal links** from your three oldest posts to your three newest ones.
4. **Set up Google Search Console** if you haven't. Submit your sitemap and check the "Pages" report for indexing errors within a week.

SEO for a solo blog is a slow compounding asset, not a quick win. Fix the foundation, write for real queries, and keep shipping. The traffic follows.