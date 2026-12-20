# Dylan Lin: Personal Website Redesign

Status: Approved design  
Date: 2026-10-08  
Primary domain: `b612isreal.com`

## 1. Purpose

Merge the existing personal blog at `b612isreal.com` and engineering portfolio into one personal website.

The site should help people understand Dylan as a whole person whose work spans software, products, teams, writing, outdoor experiences, travel, and other interests. Its primary outcome is to create relevant work, collaboration, and cross-disciplinary conversations. Continued readership and professional validation are secondary outcomes.

This is not a traditional job-seeking portfolio and not a commitment to resume frequent blogging. It is a low-maintenance personal home that can accommodate changes in Dylan's work and interests without requiring a new professional identity each time.

## 2. Positioning

### Priorities

The desired impression, in order, is:

1. A person who goes into unfamiliar territory and learns through experience
2. A person whose work and interests cross disciplines
3. A capable engineer and team contributor

These ideas should emerge from the selected work, writing, photographs, and history. The site should not explicitly label Dylan as an "explorer," "builder," "leader," or "cross-disciplinary creator."

### Brand structure

- `b612isreal.com` remains the domain only. It is not the brand name or a phrase the site needs to explain.
- `Dylan Lin` is the site's primary identity.
- Work is evidence of professional capability, not the site's entire identity.
- Outdoor and personal stories are part of the same person, not a secondary hobby section.

### Voice

The public site is English-first.

Writing should be calm, direct, and factual:

- Short sentences and high information density
- No manufactured slogans or inspirational language
- No abstract claims that the content cannot demonstrate
- No forced calls to action
- Occasional personality is welcome when it is natural to the source material
- Existing Chinese articles retain their original voice

A representative tone, not final homepage copy:

> Dylan Lin  
> I build software, work with teams, and spend a lot of time outdoors.  
> This site is a collection of my work, trips, and things I've written over the years.

## 3. Audience and Outcomes

The intended opportunity priority is:

1. Cross-disciplinary projects, consulting, or co-founding conversations
2. Technical or product leadership opportunities at startups and growth-stage companies
3. Meeting people with compatible interests and values
4. Interviews, talks, and content collaborations
5. Pure engineering job opportunities

Contact language should remain functional. A suitable pattern is:

> For work, collaborations, or anything else: email@example.com

The site should not look like Dylan is actively soliciting work unless that becomes true later.

## 4. Content Principles

### Selective honesty

Personal material may cover important experiences, difficult choices, failures, and transitions when Dylan has had enough distance to reflect on them. The site is not a real-time diary.

### Work boundaries

Publish evidence, not internal details.

Selected work may state:

- The kind of problem
- Dylan's role
- What was made or changed
- The public or safely generalized outcome

Do not publish confidential screenshots, internal architecture, team conflict, private decision records, or unapproved metrics.

### Maintenance model

The site is curated two to four times per year. It must remain credible when no new article has been published recently.

All existing articles should remain accessible in the archive. Five to ten representative pieces are featured in primary navigation paths. Old content is source material, not a requirement to preserve every old presentation choice.

## 5. Information Architecture

### Primary navigation

```text
Work · Writing · About
```

`Dylan Lin` appears as the site identity at the left of the header. A separate Archive navigation item is unnecessary because Writing contains the full archive.

### Routes

```text
/
/work
/writing
/writing/[slug]
/about
```

Legacy article paths should remain unchanged where practical.

### Homepage

The homepage is a curated introduction, not a complete resume or article index.

Order:

1. A short introduction with Dylan's name
2. Four to six representative selections that mix work and personal material
3. Two to three selected work items
4. Five to ten selected articles with a link to all writing
5. A short About excerpt
6. Plain contact information

Mixing work and personal selections near the top prevents the homepage from splitting Dylan into separate professional and personal identities.

### Work

The Work page contains:

- A short description of how Dylan works
- Two to three selected work items
- A concise employment timeline
- A resume PDF link

Each selected work item follows a restrained structure:

```text
Project name
One-sentence context
My role
What changed
```

Do not include skill progress bars, oversized technology tag collections, placeholder links, or long internal case studies.

### Writing

Writing also serves as the archive.

- Five to ten selected pieces appear first.
- The complete archive follows, grouped by year.
- Each entry shows title, date, language, and a one-line English summary.
- Use only a few stable topics, initially `Work`, `Outdoors`, `Travel`, and `Life`.
- Add search only if the final content inventory shows that browsing by year and topic is insufficient.

Chinese articles remain in Chinese. They receive an English title or summary for navigation, not a full translation.

### About

About provides the longer factual story:

- What Dylan is doing now
- The transition from editorial and marketing work into software
- Professional history
- Outdoor, travel, and other interests
- A concise timeline
- Email, LinkedIn, and GitHub

It should describe events and work rather than present a list of declared values.

### Article pages

Article pages prioritize reading:

- Title, date, topic, and language
- Hero image only when the article has a meaningful one
- Body content and captions
- A small number of related articles or simple previous/next navigation

Do not add comments, likes, reading progress, algorithmic recommendations, or engagement mechanics.

## 6. Visual Design

### Direction

Use a quiet editorial layout. The design should feel like a well-kept personal website, not a designed "explorer persona."

- Warm white or paper-like background
- Dark gray rather than pure black text
- One muted accent color for links and small states
- Generous but practical whitespace
- Sans-serif for interface and work content
- A highly readable serif may be used for long article bodies
- Comfortable typography for both English and Traditional Chinese

### Images

Use only images that carry information:

- Original outdoor and travel photography
- Publicly safe product images
- Occasional natural portraits
- Maps or route diagrams when the story requires them

Avoid decorative contour lines, compasses, coordinates, film borders, handwritten fonts, and generic outdoor motifs. Do not require a large staged portrait in the homepage hero.

### Layout

- General desktop content width: approximately 1100 to 1200px
- Long-form reading width: approximately 680 to 760px
- Editorial variation is allowed in the Selected section
- Work content remains in a simple one- or two-column layout
- Mobile collapses to one column while preserving content order

### Interaction

- Use only necessary hover, navigation, and filtering behavior.
- Do not use entrance animation, parallax, cursor effects, 3D, or an interactive map as primary navigation.
- Respect the operating system color preference if dark mode is retained.
- Core pages and articles must remain readable without client-side JavaScript.

## 7. Technical Design

### Platform

Continue from the existing repository:

- Next.js 15 App Router
- Static export
- GitHub Pages
- `b612isreal.com` custom domain
- Local Markdown or MDX content

Do not introduce a CMS, database, authentication, or backend API.

When the custom domain replaces the repository subpath deployment, remove the `/portfolio` `basePath` and `assetPrefix` configuration.

### Content model

```text
content/
  writing/
    article-slug.md
  work/
    project-slug.md
```

Article metadata:

```yaml
title:
date:
summary:
language:
topics:
featured:
cover:
legacyPath:
```

Keep the model small. Work and articles are the only primary content types. Homepage and index pages curate those content types rather than duplicating their data.

### Content flow

At build time:

1. Read local content files.
2. Validate required metadata and unique slugs.
3. Generate the writing index and selected content lists.
4. Pre-render every page and article as static HTML.
5. Emit the deployable site into the static output directory.

No visitor request should depend on a server or external content API.

### Dependency cleanup

After confirming actual imports, remove unused interaction-focused dependencies such as Three.js, React Three Fiber, Framer Motion, and EmailJS when the approved design no longer uses them. Dependency removal is an implementation decision based on code usage, not package names alone.

## 8. Migration

Migration is a one-time conversion, not a rewrite of the full archive.

1. Obtain the old site's sitemap or source export.
2. Create a complete inventory of articles, dates, categories, images, and URLs.
3. Convert article bodies to Markdown.
4. Copy and normalize local images without reducing original quality.
5. Preserve legacy paths where possible.
6. Manually inspect captions, embeds, links, and unusual formatting.
7. Choose five to ten featured pieces.
8. Compare old and new versions before switching the domain.

Only fix conversion errors, broken resources, or clearly invalid information during migration. Editorial rewrites happen only for the new homepage, About, Work, summaries, and deliberately selected articles.

Before the domain switch, retain a recoverable copy of the old site and its content export.

## 9. Error Handling and Validation

The production build should fail for:

- Missing required metadata
- Duplicate slugs
- Missing local images
- Invalid internal links
- Featured content without the summary or media required by its presentation

Unknown routes use a plain 404 page.

External embeds that cannot be migrated should degrade to a descriptive link rather than leave a broken empty block.

## 10. Verification

Before launch, verify:

- TypeScript, lint, and production build
- All migrated legacy URLs
- Internal links and local images
- English interface and Traditional Chinese article typography
- Mobile, tablet, and desktop layouts
- Keyboard navigation, semantic headings, focus states, and contrast
- Sitemap, canonical URLs, metadata, and social previews
- GitHub Pages custom domain and HTTPS
- Core reading experience without client-side JavaScript

Content review should also check that no work item reveals confidential information or unsupported metrics.

## 11. Scope

### Version 1

- One site at `b612isreal.com`
- English interface and core pages
- Home, Work, Writing, About, article, and 404 pages
- Two to three selected work items
- Five to ten selected articles
- Complete migrated article archive
- English summaries for Chinese articles
- Resume and external profile links
- Basic SEO and analytics
- Legacy URL preservation

### Explicitly out of scope

- CMS or administration interface
- Newsletter
- Comments, likes, accounts, or membership
- AI chatbot
- Interactive map
- Large animation or 3D experience
- Full translation of the article archive
- Artificial publishing cadence
- Separate pages for books, tools, or collections without enough content

Add these only after an observed need. For example, add search only when the archive proves difficult to navigate, and add a newsletter only after Dylan has an actual publishing rhythm to support it.

## 12. Success Criteria

### Launch criteria

- Within 15 seconds, a new visitor can tell that this is Dylan's personal site and that it covers both work and life outside work.
- The content communicates range without relying on self-applied labels.
- Work establishes professional credibility without making the site look like a job application.
- Chinese writing remains visible and easy to reach from the English interface.
- All recoverable legacy articles, images, and internal links work.
- Adding an article requires a content file, not component changes.
- The site remains credible with only two to four updates per year.

### Longer-term signals

- The site generates relevant work, collaboration, or cross-disciplinary conversations.
- People refer to a specific article, experience, or project, not only a job title.
- Dylan can share the same URL in professional and personal contexts without explaining that one site is a portfolio and another is a blog.

### Invalidation signals

Revisit the design if:

- The result looks like a portfolio and blog sharing a navigation bar.
- Visitors see only outdoor content and miss professional capability.
- Visitors see only a resume and miss the person.
- English copy becomes abstract, self-promotional, or generic.
- A routine content update requires changes in multiple places.
- Decoration or interaction receives more attention than the content.

## 13. Reference Principles

The design borrows principles, not visual templates, from:

- Patrick Collison: direct biography and interests without a positioning slogan
- Simon Willison: current work, history, and writing presented plainly
- Derek Sivers: a personal site as the canonical home for varied work and life history
- Craig Mod: different disciplines connected by the person's actual body of work
- Maggie Appleton: a career and archive that can span changing disciplines

Highly interactive portfolios such as Bruno Simon's are a useful counterexample for this project. Their interaction is itself the product proof; here, that level of interaction would distract from Dylan's broader identity and add unnecessary maintenance.
