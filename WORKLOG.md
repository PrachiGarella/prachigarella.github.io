# Project worklog

Running record of work on Prachi Garella’s personal website. Append an entry after each work session, recording changes, validation, decisions, and any remaining work. Keep earlier entries intact and distinguish completed work from proposed next steps.

## Project context

- Repository: `prachigarella.github.io`
- Custom domain configured in `CNAME`: `prachigarella.com`
- Implementation: static HTML, CSS/Sass, and JavaScript using HTML5 UP’s Landed template and jQuery.
- Main pages: `index.html`, `Research.html`, `Podcast.html`, `Social-Media.html`, `Outreach.html`, and `Book Blog.html`.
- Supporting files: `elements.html` (template examples), `assets/css/`, `assets/sass/`, `assets/js/`, `assets/webfonts/`, research and CV PDFs in `assets/`, and photos in `images/`.
- Existing `README.txt` documents the original template and its credits.

## 2026-09-29 — Initial review and worklog setup

### Completed

- Accessed the project folder and inventoried the website files.
- Read the template README, domain configuration, and homepage; reviewed page headings and selected content across the other main pages.
- Inspected the beginning of the main JavaScript and Sass files to understand the template structure, responsive navigation, and animation setup.
- Created this worklog at the user’s request.

### Validation and observations

- Checked Git status before creating this file.
- Existing working-tree changes were present: deletion of `assets/Prachi_Garella_CV-2.pdf` and an untracked `assets/.DS_Store`. These were left untouched.
- No website source files were modified during the initial review or worklog setup.
- No browser preview, functional tests, or comprehensive link checks were performed; the review was limited to source inspection.

### Remaining work

- No website implementation changes are currently requested.
- Continue appending entries here as project work proceeds.

## 2026-09-29 — Update The Knowmads Podcast

### Completed

- Updated `Podcast.html` with all 11 full episodes published after the Andreas Karch episode, newest first: Scott Aaronson, Shenglong Xu, Andrew Long, Ashmeet Singh, Piotr Sułkowski, Niko Šarčević, Marine De Clerck, Daniel Whiteson, Eve M. Vavagiakis, Ramakrishna V. Hosur, and Pavan Hosur.
- Added a short summary, publication date, and direct YouTube, Apple Podcasts, and Spotify links for every new entry (33 new platform links).
- Used the official feed’s season and episode numbers throughout: the page now contains season 2, episodes 14 through 1. Retained the three existing episode descriptions and their platform links.
- Updated the page title, corrected Kaden Hazzard’s name in his heading, repaired malformed episode headings, and removed stray list/footer closing tags.

### Validation and observations

- Verified the current episode list, titles, numbering, descriptions, and publication timestamps against the [official Buzzsprout RSS feed](https://rss.buzzsprout.com/2192541.rss). Display dates use UTC, consistent with the Apple listing dates checked; local release dates can differ by one day.
- Matched Apple links by title using the [Apple episode lookup](https://itunes.apple.com/lookup?id=1688828370&entity=podcastEpisode&limit=200), Spotify links against the [show listing](https://open.spotify.com/show/0Yhg8PHkNsuMvAs8auY3BB), and video links against the [official YouTube channel](https://www.youtube.com/channel/UCHXJ97wNz1clBglDqPmFBYA/videos).
- The live feed includes Scott Aaronson’s latest episode, which older search listings had not yet included. YouTube-only clips were excluded from the full-episode list.
- Passed source checks for balanced HTML tags, unique IDs, valid heading references, existing local assets/navigation destinations, descending episode order, and all 33 added links matching their source records.
- Preserved the HTML file’s existing CRLF line endings; checked the diff with Git configured to recognize CRLF (`git -c core.whitespace=cr-at-eol diff --check`).
- No browser preview or media-playback test was performed. Existing unrelated working-tree changes were left untouched.

### Remaining work

- Local changes are ready for review; they have not been committed, pushed, or published.

## 2026-09-29 — Embed YouTube players and add platform logos

### Completed

- Added a YouTube iframe player to all 14 episodes in `Podcast.html`, with accessible titles, lazy loading, fullscreen support, and a referrer policy compatible with YouTube embeds.
- Added `assets/css/podcast.css` for responsive players and icon spacing. Players use a 16:9 aspect ratio with a minimum height of 200px.
- Added the existing Font Awesome Apple, Spotify, and YouTube brand icons to the platform buttons. Preserved all link URLs and kept the YouTube buttons for opening videos directly.
- Started a localhost-only preview at `http://127.0.0.1:8000/Podcast.html` for this session. To restart it, run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository folder.

### Validation and observations

- Passed checks for balanced HTML, unchanged link URLs, correct video IDs for all 14 embeds, accessible player titles, and 14 icons for each platform.
- Passed `git -c core.whitespace=cr-at-eol diff --check` and confirmed the preview returns HTTP 200.
- Followed [YouTube’s embed documentation](https://developers.google.com/youtube/player_parameters). Preview through the HTTP server because opening the file directly can omit the referrer required for embedded playback; see [YouTube’s explanation](https://support.google.com/youtube/answer/171780).
- Browser rendering and video playback were not tested in this environment.

### Remaining work

- Changes are local and have not been published.

## 2026-09-29 — Diagnose YouTube error 153 in local preview

### Completed

- Investigated the reported missing players and subsequent error 153.
- The user confirmed they were opening `Podcast.html` as a `file:///` URL from Finder. This preview method omits the HTTP referrer required by YouTube; the earlier Finder instructions became unsuitable after adding embedded players.
- Opened the existing HTTP preview at `http://127.0.0.1:8000/Podcast.html` in the default browser. Use this address to preview embedded videos.

### Validation and observations

- Confirmed the preview server responds with HTTP 200.
- Captured and inspected an isolated Chrome screenshot of the HTTP preview: the Scott Aaronson player displays its thumbnail, title, and play control at the intended desktop size, with platform buttons below it.
- Confirmed the referrer requirement against [YouTube’s embedded player documentation](https://developers.google.com/youtube/terms/required-minimum-functionality#embedded-player-api-client-identity). The existing iframe policy already uses YouTube’s recommended `strict-origin-when-cross-origin` setting.
- No embed code changes were needed for the confirmed local-file issue. Actual video playback has not been confirmed.

### Remaining work

- User can check playback in the HTTP preview. Changes remain local and unpublished.

## 2026-09-29 — Confirm successful local playback

### Completed

- User confirmed the embedded videos work when using the HTTP preview at `http://127.0.0.1:8000/Podcast.html`.
- The reported error 153 is resolved by previewing through the local server instead of opening the HTML file directly from Finder.

### Validation and observations

- Playback confirmed by the user.

### Remaining work

- No outstanding embed issue. Changes remain local and unpublished.

## 2026-09-29 — Publish approved podcast updates

### Completed

- User authorized publishing after confirming local video playback.
- Fetched `origin` and confirmed local `main` matches `origin/main` before committing.
- Prepared `Podcast.html`, `assets/css/podcast.css`, and this worklog for publication through the existing GitHub repository. The unrelated CV deletion and `.DS_Store` file are excluded.

### Validation and observations

- Source checks and diff checks passed; the user confirmed playback in the local HTTP preview.
- The existing public page at `https://prachigarella.com/Podcast.html` responds with HTTP 200.

### Remaining work

- Push the publication commit and verify the updated public HTML and stylesheet.

## 2026-09-29 — Publication verified

### Completed

- Published commit `7f6ee1e` to `origin/main`.
- GitHub Pages [deployment run 36593284919](https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/36593284919) completed successfully.
- The updated podcast page is live at [prachigarella.com/Podcast.html](https://prachigarella.com/Podcast.html).

### Validation and observations

- Public HTML and `assets/css/podcast.css` return HTTP 200 and match the approved local files (HTML compared with normalized line endings).
- Verified the latest Scott Aaronson episode and all 14 embedded YouTube players are present in the deployed page.
- Existing unrelated CV deletion and `.DS_Store` file remain uncommitted and were not published.

### Remaining work

- None for this publication.

## 2026-09-29 — Update the website CV

### Completed

- Located the user’s new CV at `assets/resume.pdf` and confirmed it is a PDF document.
- Updated the existing CV button in `Research.html` to open `assets/resume.pdf`.
- Prepared the new PDF, Research page link change, and worklog for publication. Existing unrelated file changes are excluded.

### Validation and observations

- Searched the website pages for CV/resume links; the Research page contains the only CV link.
- Confirmed the new link resolves to the local PDF and the diff passes whitespace checks with existing CRLF line endings recognized.
- Fetched the remote repository and confirmed `main` was up to date before publication.

### Remaining work

- Publish and verify the Research page link and PDF on the live website.

## 2026-09-29 — New CV publication verified

### Completed

- Published the CV update in commit `a6ff7ff` on `main`.
- Verified the live [Research page](https://prachigarella.com/Research.html) links to [the new resume](https://prachigarella.com/assets/resume.pdf).

### Validation and observations

- The live Research page and new PDF both return HTTP 200.
- The published PDF matches the supplied `assets/resume.pdf` byte for byte.

### Remaining work

- None for this CV update.

## 2026-09-29 — Replace the homepage portrait

### Completed

- Located the newly added `images/IMG_4007.heic` and created a browser-compatible JPEG at `images/prachi-home.jpg` (1600 × 1200 pixels).
- Updated the photo beside Prachi’s name in the homepage banner to use the new image, with descriptive alternative text and valid image dimensions.
- Updated the banner image rules in both `assets/css/main.css` and `assets/sass/main.scss` so the photo fills the existing circle without stretching.
- Kept the original HEIC file intact locally; only the JPEG is needed for the website.

### Validation and observations

- Inspected the converted photo and the circular portrait in a mobile-sized Chrome preview.
- Passed diff whitespace checks. Local `main` matched `origin/main` before preparing this update.
- Unrelated local CV deletion and `.DS_Store` changes are excluded from publication.

### Remaining work

- Publish and verify the updated homepage and image on the live site.

## 2026-09-29 — Homepage portrait publication verified

### Completed

- Published the new homepage portrait in commit `ed0d9ac` on `main`.
- Verified [prachigarella.com](https://prachigarella.com/) now uses `images/prachi-home.jpg` beside Prachi’s name.

### Validation and observations

- Inspected the desktop Chrome preview after the loading animation: the photo fills the circular frame with Prachi’s face visible and without stretching.
- The live homepage, JPEG, and stylesheet return HTTP 200. The published JPEG and stylesheet match the local files byte for byte.
- The original HEIC remains local and unchanged; unrelated file changes were not published.

### Remaining work

- None for this homepage photo update.

## 2026-09-29 — Confirm portrait display after cache refresh

### Completed

- Investigated the report that the published portrait appeared stretched despite displaying correctly locally.
- User confirmed the photo now looks correct before any additional deployment. Removed the temporary, unpublished stylesheet URL change; no website code change was needed.

### Validation and observations

- The live stylesheet matches the local version and includes the correct image height and `object-fit: cover` rules.
- The stylesheet response permits caching for 600 seconds. An older stylesheet lacked these sizing rules, making stale browser styles a likely explanation for the temporary distortion.

### Remaining work

- None; portrait display confirmed by the user.

## 2026-09-29 — Update research publications

### Completed

- Replaced the single preprint link in `Research.html` with three entries under “Publications and Preprints,” including concise summaries, author information, publication status, and arXiv/PDF links.
- Added [Thermodynamically Consistent Merging of Multidimensional QCD Equations of State](https://arxiv.org/abs/2608.20526), an SQM 2026 conference proceedings preprint.
- Added [Studying the QCD Matter produced in Heavy-Ion Collisions using the MUSES Calculation Engine](https://arxiv.org/abs/2606.26326), a MUSES Collaboration preprint.
- Updated [Merging multidimensional equations of state of strongly interacting matter via a statistical mixture](https://arxiv.org/abs/2601.07987) with its published citation, Physical Review D 113, 114018 (2026), and [journal DOI](https://doi.org/10.1103/pvtc-zdyw).
- Repaired existing malformed section/list/footer markup and duplicate IDs so the publications remain in the main content column. Corrected the “Accessible Work” heading and retained its PDFs and the latest CV link.

### Validation and observations

- Verified all three papers and Prachi’s authorship against arXiv and [INSPIRE’s author search](https://inspirehep.net/literature?q=a%20Garella%2C%20Prachi), which returned three records.
- Verified the published journal citation and DOI through arXiv, INSPIRE, and the APS search result. The other entries are labeled as preprints without implying journal publication.
- Passed checks for balanced HTML, unique IDs, the three publication entries, arXiv/PDF/DOI links, preserved CV and accessible-work links, and diff whitespace.
- Inspected the publications layout in Chrome with local fallback fonts; all three entries and their links render in the main content column.
- Existing unrelated local file changes are excluded from publication.

### Remaining work

- Publish and verify the updated Research page on the live site.

## 2026-09-29 — Research publications deployment verified

### Completed

- Published commit `8f10539` to `main`; GitHub Pages reports a successful deployment.
- Confirmed the live [Research page](https://prachigarella.com/Research.html) includes all three papers, their arXiv and PDF links, and the Physical Review D journal link.

### Validation and observations

- The public page returns HTTP 200 and matches the updated local HTML with normalized line endings.
- The CV and accessible-work links remain present.

### Remaining work

- None for this research publication update.

## 2026-09-29 — Hide Accessible Work

### Completed

- Commented out the Accessible Work heading, its four PDF links, and the preceding divider in `Research.html` at the user’s request.
- Preserved the section in the HTML source for easy restoration and retained the PDF files.

### Validation and observations

- Parsed the HTML to confirm the section is absent from visible text and active links, the document remains balanced, and all three publications and the CV link remain available.
- Passed diff whitespace checks; unrelated local changes are excluded from publication.

### Remaining work

- Publish and verify the section is hidden on the live Research page.

### Publication result

- Published in commit `f21ccf4`. The live Research page returns HTTP 200 and matches the version with Accessible Work commented out. No remaining work for this change.

## 2026-09-29 — Expand MUSES paper author list

### Completed

- Updated the MUSES paper entry in `Research.html` to list Johannes Jahan, Kevin P. Pala, Yumu Yang, Isabella Danhoni, and Prachi Garella, followed by “et al. (MUSES Collaboration).”
- Emphasized Prachi’s name consistently with the other paper entries.

### Validation and observations

- Matched the first five authors and their order to the previously verified [arXiv paper](https://arxiv.org/abs/2606.26326) and INSPIRE metadata.
- Passed diff whitespace checks. Publication links and other entries are unchanged.

### Remaining work

- Publish and confirm the expanded author list is live.

### Publication result

- Published in commit `e3f672c`. The live Research page returns HTTP 200 and matches the expanded author list. No remaining work for this change.

## 2026-09-29 — Feature public talks on the homepage

### Completed

- Renamed the homepage Outreach section to “Outreach & Public Talks.”
- Added talk topics and examples from the existing Outreach page, including talks at Amity University and Christ University.
- Retained a concise summary of APS and WiPS roles and updated the button to “Talks & Outreach.”

### Validation and observations

- Checked the section in Chrome at desktop (1440 × 900) and mobile (390 × 844) sizes; content fits without overflow and the button points to `Outreach.html`.
- Browser checks used fallback fonts with Google Fonts blocked for reliability.
- Passed diff whitespace checks. Unrelated local files are excluded from the commit.

### Remaining work

- None. Published in commit `62c9c46`; the live homepage returns HTTP 200 and matches the updated local HTML.

## 2026-09-29 — Focus homepage public talks on After5

### Completed

- Replaced the university talk examples in the homepage Outreach section with the user’s public talks at After5.
- Opened with the user’s belief that scientists have a responsibility to communicate with the general public alongside conducting cutting-edge research.

### Validation and observations

- Reviewed the text change and passed whitespace checks; the revised paragraph is shorter than the previously checked layout.

### Remaining work

- None. Published in commit `3bb4108`; the live homepage returns HTTP 200 and matches the corrected After5 text.

## 2026-09-29 — Remove the second homepage outreach paragraph

### Completed

- Removed the paragraph about APS and WiPS roles from the homepage Outreach section at the user’s request.
- Retained the After5 introduction, page link, and photo caption.

### Validation and observations

- Reviewed the diff and passed whitespace checks.

### Remaining work

- None. Published in commit `a4731ba`; the live homepage returns HTTP 200 and matches the version with the second paragraph removed.

## 2026-09-29 — Simplify and rearrange the Research page

### Completed

- Removed the Background section from `Research.html` and moved the CV link into the current research introduction.
- Replaced the long sidebar layout with a balanced introduction and portrait, a compact research interests section, individual publication entries, and an academic genealogy section below.
- Added page-specific responsive styling in `assets/css/research.css`, descriptive image alternatives, and separate photo captions.
- Retained all three papers, their author lists and links, MUSES, academic tree, research group, and the hidden Accessible Work content.

### Validation and observations

- Checked balanced HTML, preserved publication URLs and CV link, and confirmed Background and Accessible Work are absent from visible content.
- Chrome checks passed at 1440, 390, and 320 pixels wide: no horizontal overflow, all images loaded and retained their original proportions, and all three papers remained present.
- Reviewed desktop and mobile screenshots. Browser checks used fallback fonts with Google Fonts blocked for reliability.
- Passed whitespace checks; unrelated local changes are excluded from publication.

### Remaining work

- None. Published in commit `74e0964`; the live Research page and stylesheet both return HTTP 200 and match the verified local files.

## 2026-09-29 — Feature Instagram science posts and embed X/Twitter

### Completed

- Added the official X/Twitter timeline for `@garellaprachi` to `Social-Media.html`, with a permanent direct profile link.
- Featured five recent distinct physics/science Instagram posts with locally stored previews, publication dates, and direct post/reel links: September 21 physics reel, September 16 AI/scientists carousel, August 30 early-universe carousel, August 24 theoretical-physics reel, and August 22 After5 talk.
- Retrieved captions, publication timestamps, permalinks, and previews through the connected Windsor.ai Instagram account. Queried August 20–September 29; two September 21 reels showed the same clip, so only the newer one is featured.
- Added `assets/css/social-media.css` for a responsive post grid and horizontal social links with platform logos.
- Instagram selections are a static snapshot; they do not automatically change when new posts are published.

### Validation and observations

- Checked official [X embed instructions](https://help.x.com/en/using-x/embed-x-feed).
- Confirmed the X widget script creates the timeline iframe. X returned “Rate limit exceeded” during browser testing, so live feed contents could not be verified; direct links remain available.
- Chrome checks passed at 1440, 390, and 320 pixels wide: all five previews loaded, all post links were present, and there was no horizontal overflow. Reviewed the desktop screenshot.
- Confirmed balanced HTML and passed whitespace checks. Browser checks used fallback fonts with Google Fonts blocked for reliability.

### Remaining work

- Published in commit `4810098`; the live page, stylesheet, and all five preview images match the verified local files. X’s external rate limit may continue to prevent timeline loading for some visitors.

## 2026-09-29 — Update Instagram section wording

- Changed “Five recent posts and reels from” to “Latest posts from” on the Social Media page.
- Checked that only the requested visible wording changed; post previews and links are retained.
- Published in commit `a1f2894`; live verification is included with the six-post and Twitter fix below.

## 2026-09-29 — Add a sixth Instagram post and repair Twitter embeds

### Completed

- Retained “Latest posts from @prachigarella” and expanded the Instagram grid to six distinct physics/science posts.
- Added the June 3 quantum-vacuum carousel, verified from the connected Instagram account after reviewing posts through July and June.
- Rechecked the live X timeline and confirmed HTTP 429 (“Rate limit exceeded”) from X’s timeline endpoint.
- Replaced the failing timeline with two official individual-post embeds: the PRD paper announcement and science-communication post. Retrieved their markup and verified authorship through X’s official oEmbed endpoint.
- Kept readable tweet text and direct links as fallbacks, plus a link to the full profile.

### Validation and observations

- Both individual tweet embeds successfully displayed author, text, timestamp, and interaction links in Chrome.
- Confirmed both loaded embeds fit at 320 pixels wide. Six Instagram previews and links passed desktop/mobile checks at 1440, 390, and 320 pixels.
- Confirmed balanced HTML and passed whitespace checks. Google Fonts was blocked during browser checks for reliability.

### Remaining work

- None. Published in commit `2f46fa3`. Live page, stylesheet, and sixth preview match local files; live Chrome verification confirmed six Instagram cards, the requested wording, and both tweets successfully rendered.

## 2026-09-29 — Balance Instagram science and travel posts

### Completed

- Updated the six-post Instagram selection to four physics/science posts and two travel/personal posts.
- Retained the latest distinct physics reel, AI/scientists discussion, early-universe carousel, and theoretical-physics reel.
- Added the September 25 coffee-date post and September 11 Colorado travel post using captions, dates, links, and previews from the connected Instagram account.
- Renamed the section to “Science, Travel & Life on Instagram,” retained “Latest posts from @prachigarella,” and ordered all six cards newest first.

### Validation and observations

- Retained the previously verified Twitter embeds and existing responsive layout.
- Checked all six previews and links in Chrome at 1440, 390, and 320 pixels wide; no horizontal overflow. Passed whitespace checks.

### Remaining work

- None. Published in commit `3a0a713`; the live page and both new travel previews match the verified local files.

## 2026-09-29 — Select non-physics Instagram posts from the last 14 days

### Completed

- Expanded the selection window to September 16–29, inclusive, at the user’s request.
- Ranked eligible non-physics posts by the connector’s current lifetime `media_engagement` metric. The connector does not provide engagement gains within that date window.
- Kept the September 25 coffee-date post and replaced the September 11 Colorado post with the September 17 mountain-and-lake carousel (original caption: “wtf is clubbing?”).
- Retained four physics/science posts, the “Latest posts from” wording, newest-first order, and the working Twitter embeds.

### Validation and observations

- Verified the replacement caption, date, permalink, and preview through the connected Instagram account; visually inspected its mountain, lake, and waterfall collage.

### Remaining work

- Browser checks passed at 1440, 390, and 320 pixels: six previews loaded, links present, and no horizontal overflow. Whitespace checks passed. Published in commit `60646bc`; the live page and new preview match local files. No remaining work.

## 2026-09-29 — Make Twitter posts scroll within a panel

### Completed

- Stacked the two working tweet embeds vertically inside a bounded scrollable panel on `Social-Media.html`.
- Added a visible scrollbar style, keyboard focus support, and a mobile-friendly height limit in `assets/css/social-media.css`.
- Versioned the stylesheet link so returning visitors receive the updated layout.

### Validation and observations

- Both embeds rendered in Chrome at desktop (1440 × 1000) and mobile (320 × 800) sizes.
- Confirmed Page Down scrolls the panel, the second tweet is reachable, and neither panel nor page overflows horizontally.
- Passed whitespace checks; the Instagram selection remains unchanged.

### Remaining work

- None. Published in commit `fe9b8f4`; the live page and stylesheet match the locally verified scrollable layout.

## 2026-09-29 — Replace selected tweets with the full profile timeline

### Completed

- Removed the two hard-coded tweet embeds and replaced them with the official profile timeline returned by X’s oEmbed endpoint for `@garellaprachi`.
- Configured a 650-pixel scrollable timeline with replies enabled and no explicit tweet-count limit. X controls which and how many posts its widget serves.
- Retained a direct link to the full profile if the timeline cannot load, and removed the obsolete selected-post scroll styling.

### Validation and observations

- Checked [X’s official timeline instructions](https://help.x.com/en/using-x/embed-x-feed) and retrieved current embed markup from its official endpoint.
- Browser testing confirmed the widget script loads and requests the profile timeline, but X responds with HTTP 429 (“Rate limit exceeded”). This external restriction still prevents verifying a working full feed.
- The profile link remains available regardless of whether the widget loads. Instagram content remains unchanged.

### Remaining work

- Published in commit `e2d8e05`; the live page and stylesheet match the profile-timeline configuration. Full feed loading remains unverified because X returns HTTP 429 in browser testing.

## 2026-09-29 — Restore three individual Twitter embeds

### Completed

- Replaced the failing full-profile timeline with three official individual tweet embeds, newest first, in a keyboard-accessible scrollable panel.
- Used the three newest authored posts discoverable through the public profile mirror and verified through X’s official oEmbed endpoint: May 16, May 14, and May 13, 2026.
- Retained the full-profile link and versioned the stylesheet. These are a fixed selection, not an automatically refreshing feed.

### Validation and observations

- All three tweets rendered with the expected author and text in Chrome at desktop (1440 × 1000) and mobile (320 × 800) sizes.
- Verified keyboard scrolling, access to the last tweet, no horizontal overflow, and clean whitespace checks.
- The public mirror is stale and the full X profile remains inaccessible; these cannot be confirmed as the account’s current latest three posts. Explained this limitation to the user.

### Remaining work

- Published in commit `83d2d56`; live HTML and CSS match the tested files. Current-post freshness remains unverified because X’s full profile is inaccessible.

## 2026-09-29 — Replace older tweets with four user-supplied September posts

### Completed

- Replaced the three May tweets on `Social-Media.html` with all four embed links supplied by the user, ordered September 29, 28, 25, and 16.
- Kept the dark scrollable panel, direct profile link, and one shared X widget script.

### Validation and observations

- Verified all four embeds render with the expected text and author in Chrome at desktop (1440 × 1000) and mobile (320 × 800) sizes.
- Confirmed keyboard scrolling, access to the fourth tweet, no horizontal overflow, and clean whitespace checks.
- Selection comes directly from the user’s supplied embeds; no stale public mirror is used for this update.

### Remaining work

- None. Published in commit `d689ff2`; verified the live page contains all four supplied September posts and matches the tested local HTML.

## 2026-09-29 — Organize outreach around After5 Society talks

### Completed

- Rebuilt `Outreach.html` with an introductory statement, section navigation, featured After5 talks, community outreach, earlier talks, and a speaking contact section.
- Added two verified After5 Society talks in newest-first order, with dates, venues, original topic summaries, and direct organizer event links:
  - August 18, 2026: The Mystery of Time — entropy, the arrow of time, initial conditions, and time travel; Patterson Park Patio Bar, Houston.
  - April 1, 2026: The Quantum Field Story — quantum fields, particles as excitations, matter, and forces; The Library, Houston.
- Confirmed Prachi as the speaker from the organizer descriptions. The April page hides its ended-event description visually, but retains it in its public page data.
- Sources: [Mystery of Time](https://www.eventbrite.com/e/after5houston-the-mystery-of-time-is-the-universe-stuck-moving-forward-tickets-1994069287919) and [Quantum Field Story](https://www.eventbrite.com/e/after5society-what-is-the-universe-made-of-the-quantum-field-story-tickets-1985539790964).
- Added `assets/css/outreach.css` for responsive talk cards, community rows, and restrained image sizes. Simplified the existing outreach copy while retaining its organizations and earlier talks.
- Converted the existing misnamed HEIC `images/Pos.png` into `images/pint-of-science.jpg` for browser compatibility. Preserved the source image.
- Repaired malformed paragraph/list markup and a duplicate footer closing tag; added page language, descriptive title, image alt text, and semantic sections.

### Validation and observations

- HTML nesting and whitespace checks passed.
- Chrome checks passed at 1440, 768, 390, and 320 pixels: both talk cards present, all three images decode, in-page navigation works, and no horizontal overflow.
- Visually inspected desktop and mobile screenshots and the converted photo.

### Remaining work

- None. Published in commit `01a29f6`; live HTML, stylesheet, and converted JPEG exactly match the tested local files.

## 2026-09-29 — Add photos to both After5 talks

### Completed

- Added the user’s new photos above their matching After5 talk descriptions on `Outreach.html`.
- Matched `IMG_9613.heic` to the August 18 arrow-of-time talk and `IMG_6205.heic` to the April 1 quantum-fields talk using capture dates and the visible venues.
- Created browser-compatible 1200 × 1600 JPEGs, `images/after5-mystery-of-time.jpg` and `images/after5-quantum-fields.jpg`, while preserving the original HEIC files.
- Added responsive photo styling, descriptive alt text, explicit dimensions, lazy loading, and a fresh stylesheet version. Photos retain their full original proportions.

### Validation and observations

- Chrome checks passed at 1440, 768, 390, and 320 pixels: all five page images decode, image proportions are preserved, section navigation works, and there is no horizontal overflow.
- HTML nesting and whitespace checks passed; visually inspected the desktop layout.

### Remaining work

- None. Published in commit `853bab4`; live HTML, stylesheet, and both JPEGs exactly match the verified local files.

## 2026-09-29 — Update the book blog from live Goodreads shelves

### Completed

- Replaced outdated reading entries with two current reads from the live Goodreads profile and shelf: *Mahabharata Unravelled - II: The Dharma Discourses* by Ami Ganatra and *Six Not So Easy Pieces: Einstein’s Relativity, Symmetry, and Space-Time* by Richard P. Feynman.
- Added the most recently completed book, *The Stranger* by Albert Camus, finished September 28, 2026, with Prachi’s personal rating of 4/5.
- Used Goodreads `user_rating` rather than its community average; the two current reads have no personal rating and are labeled “Not rated yet.”
- Added three local cover images, book/review links, an update date, and responsive card styling in `assets/css/books.css`.
- Sources: live [profile](https://www.goodreads.com/user/show/69055493-prachi-garella), [currently-reading RSS](https://www.goodreads.com/review/list_rss/69055493?shelf=currently-reading&sort=date_updated&order=d), and [read RSS ordered by completion date](https://www.goodreads.com/review/list_rss/69055493?shelf=read&sort=date_read&order=d). The cached search result was stale; the live profile and feeds were used instead.

### Validation and observations

- Confirmed titles, authors, shelves, completion date, and personal rating from the live Goodreads responses.
- Chrome checks passed at 1440, 768, 390, and 320 pixels: exactly two current reads and one completed book, all covers decode, correct rating, and no horizontal overflow.
- HTML nesting and whitespace checks passed; visually inspected the desktop layout.

### Remaining work

- None. Published in commit `9a60d8e`; live HTML, stylesheet, and all three cover images exactly match the verified local files.

## 2026-09-29 — Redesign the homepage

### Completed

- Replaced the full-screen spotlight layout with a clear introduction and shorter sections for research, outreach, The Knowmads Podcast, books, social media, and contact.
- Kept the chosen mountain-lake portrait with the name, preserving its proportions; added a concise research introduction and direct research/CV/contact links.
- Added direct desktop navigation and a keyboard-accessible native mobile menu, a skip link, semantic headings, and a descriptive page title/meta description.
- Preserved the approved single-paragraph outreach statement and featured an actual After5 talk photo. Linked to the existing Scott Aaronson episode on the podcast page.
- Retained the site’s dark palette with a softer pink accent and serif display headings in homepage-only `assets/css/home.css`.
- Removed unused homepage parallax/animation dependencies and repaired the old malformed navigation and dead next-section link. The homepage works without JavaScript.
- Created smaller copies of the research photo and podcast artwork: about 407 KiB combined instead of approximately 3.9 MiB. Kept the original assets.

### Validation and observations

- HTML structure, unique IDs, local file links, in-page links, and whitespace checks passed.
- Chrome checks passed at 1440, 1024, 768, 390, and 320 pixels: images load at their correct proportions, navigation works, and there is no horizontal overflow.
- Visually inspected desktop and phone layouts; repeated desktop/mobile checks after image optimization.

### Remaining work

- None. Published in commit `db4dc65`; the live root page, stylesheet, and both optimized images exactly match the verified local files.

## 2026-09-29 — Unify site headers and footer years

### Completed

- Changed the homepage portrait caption to “RMNP hardest hike ever.”
- Applied the homepage navigation design to all seven HTML pages, including the template page, using shared styles in `assets/css/site.css`.
- Standardized desktop links, brand styling, header dimensions, and the native mobile menu. Added current-page highlighting and Escape-key dismissal.
- Removed duplicate homepage navigation styles and guarded legacy menu initialization in `assets/js/main.js` to prevent empty or overlapping mobile menus.
- Set every footer to 2026 and added a shared `assets/js/site.js` update so the displayed year follows the current year automatically. Retained a 2026 fallback in HTML.

### Validation and observations

- Chrome checks passed on all seven pages at 1440, 390, and 320 pixels: identical header heights, no horizontal overflow, one navigation header, no old mobile-menu overlays, and no JavaScript errors.
- Verified mobile menus open with Enter and close with Escape; all five destination links are present.
- Verified every copyright year displays 2026 and that the shared script refreshes stale year text.
- Inspected homepage/research screenshots and passed whitespace checks. External embeds were blocked during navigation-only browser checks; embed markup remains unchanged.

### Remaining work

- None. Published in commit `5e8dfd9`; all seven live pages and four changed CSS/JavaScript assets exactly match the tested local files.

## 2026-09-29 — Refine the homepage photo caption

### Completed

- Reworded the homepage portrait caption to “Rocky Mountain National Park — my toughest hike yet.”

### Validation and observations

- Verified the exact caption replacement and clean whitespace; this is a text-only change.

### Remaining work

- None. Published in commit `697e31f`; verified the revised caption on the live homepage.

## 2026-09-29 — Correct the Scott Aaronson episode number

### Completed

- Corrected Scott Aaronson’s episode to Season 3, Episode 1, as confirmed by the user.
- Updated the podcast heading, accessible video title, episode anchor, and homepage featured-episode link.

### Validation and observations

- Confirmed the homepage link targets the corrected podcast heading and no old episode identifier or label remains in the HTML pages.
- Whitespace checks passed; video and listening URLs remain unchanged.

### Remaining work

- None. Published in commit `890602f`; live podcast and homepage HTML match the corrected files.

## 2026-09-29 — Match Season 2 episodes 1–3 to the podcast layout

### Completed

- Formatted Andreas Karch (S2E3), Kaden Hazzard (S2E2), and René Bellwied (S2E1) with the same article structure, anchored headings, dates, concise summaries, embedded players, separators, and platform-button rows as the other episodes.
- Grouped each episode’s YouTube, Apple Podcasts, and Spotify links into one actions list, standardized the Apple Podcasts label, and added accessible button descriptions.
- Shortened the existing episode introductions and corrected the mismatched pronouns/typos in the Bellwied description.
- Verified publication dates from Apple Podcasts page metadata: June 20, May 23, and April 18, 2025. Original video and listening destinations are preserved.

### Validation and observations

- Chrome layout checks passed at 1440, 390, and 320 pixels: matching structure compared with episode 4, all platform icons/links present, and no horizontal overflow.
- Verified all fourteen episodes are structured as articles and passed whitespace checks.
- External media requests were blocked during layout checks; embedded video URLs and player attributes remain unchanged.

### Remaining work

- None. Published in commit `ad60b0c`; verified the live podcast HTML exactly matches the updated local page.

## 2026-09-29 — Refine the visual design across the website

### Completed

- Added a shared theme with warm serif headings, softer rose accents, consistent spacing, rounded cards and buttons, and clearer active navigation.
- Gave Research, Outreach, Podcast, Books, and Social Media consistent page introductions and coordinated their cards, photos, metadata, and section headings.
- Arranged all fourteen podcast episodes with descriptions beside videos on desktop and stacked layouts on phones; added season navigation and retained every player and listening destination.
- Unified footers, social/contact icons, and dynamic copyright years across all seven HTML pages. Removed superseded homepage footer styles.
- Retained the approved homepage structure, portrait caption, research content, After5 talks, book selections, and social posts.

### Validation and observations

- Reviewed desktop and mobile screenshots, including research, outreach, podcast, books, and the homepage.
- Chrome checks cover six public pages at 1440, 768, 390, and 320 pixels: image loading, mobile navigation, footer years, HTML structure, JavaScript errors, horizontal overflow, and mobile content margins.
- Verified fourteen podcast articles with three listening buttons each, preserved iframe URLs and 16:9 players, six Instagram cards, and four X posts.
- External media requests are blocked during layout tests; third-party playback is not tested by these checks.

### Remaining work

- None. Final responsive checks passed at all four viewport sizes. Published in commit `53b2df0`; all seven live HTML pages and both changed stylesheets exactly match the tested local files.

## 2026-09-29 — Ideas to revisit in a future session

### Completed

- Recorded the suggested additions following the published visual refresh:
  - A short “What I’m working on” section explaining the current research question, its importance, and next steps.
  - Plain-language summaries beside publications, with an explanatory figure where useful.
  - A public speaking section with talk topics, a recording, and an “Invite me to speak” button.
  - Three selected milestones near the top of the homepage, such as publications, interviews, or public talks.
  - Brief personal book reflections alongside ratings.
  - A dated “Now” note about current research, reading, or upcoming activities.

### Validation and observations

- Recommended starting with plain-language research summaries and a speaking invitation; these are suggestions, not an approved implementation plan.
- The user asked to save the ideas and return to them later. No website content changes were made for these suggestions.
- The aesthetic refresh remains published and verified; see the preceding entry for details.

### Remaining work

- Revisit these options when the user resumes the project and choose which additions to develop.

## 2026-09-30 — Audit and refresh current website content

### Completed

- Refreshed the two currently-reading cards from the live Goodreads feed: **AI Ethics** by Mark Coeckelbergh and **Mahabharata Unravelled II** by Ami Ganatra. Both remain unrated. Downloaded the verified AI Ethics cover locally.
- Retained **The Stranger** as the latest completed book, finished September 28 with a personal rating of 4/5. Updated the Goodreads check date to September 30.
- X’s public profile is accessible in this session. Replaced the older teaser and Feedspot posts with the September 30 podcast reflection and audio-download milestone. Retained the September 29 Scott Aaronson blog reaction and September 28 episode announcement, using official X oEmbed HTML for all four posts.
- Asked whether to feature all topics or science/podcasting; with no reply, proceeded with the stated science/podcasting selection. The section now describes its focus explicitly and retains its scrollable panel.
- Added page-specific search descriptions, canonical URLs, Open Graph sharing metadata, and social preview images to the six public pages. Standardized the Research and Podcast browser titles.
- Added a six-page sitemap and robots.txt; marked the unused template demonstration page noindex.
- Enabled mobile zoom, added keyboard skip links across the public pages, and added main landmarks to Books and Social Media. Updated university links to verified HTTPS destinations.

### Validation and observations

- [Goodreads currently-reading feed](https://www.goodreads.com/review/list_rss/69055493?shelf=currently-reading&sort=date_updated&order=d) and [completed-book feed](https://www.goodreads.com/review/list_rss/69055493?shelf=read&sort=date_read&order=d) supplied titles, authors, personal ratings, and completion dates; no community ratings were substituted.
- Checked the official podcast feed: Scott Aaronson remains Season 3, Episode 1 and the newest release. All fourteen displayed episode players and listening destinations remain unchanged.
- [INSPIRE author search](https://inspirehep.net/literature?q=a%20Garella%2C%20Prachi) still returns the same three papers with matching publication information. No new After5 talk was found in the public organizer/event search.
- Used the Windsor.ai Instagram skill to check media through September 30. No newer post was returned after September 25. Preserved four distinct science posts and the two eligible non-science posts in the September 17–30 window; ranked by current lifetime media_engagement, not engagement gained during the window. The duplicate September 21 physics reel remains excluded.
- The four featured X posts are [podcast reflection](https://x.com/garellaprachi/status/2105366647678861451), [audio milestone](https://x.com/garellaprachi/status/2105364105750331412), [blog reaction](https://x.com/garellaprachi/status/2105026832429109250), and [Scott announcement](https://x.com/garellaprachi/status/2104602475156365355). Verified their author and official embed responses.
- Chrome layout checks passed for all six pages at 1440, 768, 390, and 320 pixels, with loaded images, working mobile menus, no JavaScript errors, and no horizontal overflow. Checked book layout visually.
- Verified keyboard skip links move focus to the main content; all public-page local assets and internal anchors resolve; metadata and sitemap URLs agree. Current CV links resolve to assets/resume.pdf.
- The unused elements.html template still references missing demo images; it is not linked from the public navigation and is now marked noindex. Unrelated local file changes were left untouched.
- Previously recorded expansion ideas remain available for a later session; this update focuses on current content and maintenance.

### Remaining work

- None. All four official X embeds rendered successfully in Chrome; linked text fallbacks remain available if third-party scripts are blocked. Published in commit `11838b9`; verified that all seven HTML pages, two changed stylesheets, the new book cover, robots.txt, and sitemap.xml exactly match the local files on the live site.

## 2026-09-30 — Add book recommendations by email

### Completed

- Added “On my bookshelf” and “Recommend a book” tabs to the Book Blog, with keyboard navigation and a direct link to the recommendation panel.
- Added a required book title and optional author, message, and name fields, styled to match the website.
- Generate an email draft to prachigarella@prachigarella.com with subject “Book Recommendation by [name]” or “Book Recommendation” when no name is entered.
- Explain that visitors review and send the draft in their email app, and that omitting a name does not hide their sending email address. No backend or automatic email sending is configured.
- Added an email link fallback for visitors without JavaScript and a retry link after opening a draft.

### Validation and observations

- Chrome checks passed at 1440, 390, and 320 pixels for tabs, keyboard controls, direct links, required/whitespace-only title validation, named and unnamed subjects, special-character encoding, and no horizontal overflow.
- Verified the no-JavaScript email fallback and reviewed the mobile layout. No email was sent during testing.
- Existing reading cards remain intact. Unrelated local changes were left untouched.

### Remaining work

- None. Published in commit `94afca7`; verified that the live Book Blog, books.css, and books.js exactly match the tested local files.

## 2026-09-30 — Prepare direct website submissions for book recommendations

### Completed locally (not published)

- Replaced the email-draft workflow with a “Send recommendation” form that posts directly to a form backend and shows an inline result. Visitors do not need an email app or an email-address field.
- Preserved optional names and the subjects “Book Recommendation by [name]” / “Book Recommendation”.
- Added pending-state controls, duplicate-submit prevention, a spam honeypot, a request timeout, and error handling that retains the visitor’s text. A success message appears only after a positive backend response.
- Prepared a Formspree integration. Its public endpoint belongs in the empty data-endpoint attribute on #book-recommendation-form in Book Blog.html; submission remains disabled until a valid endpoint is configured.

### Validation and observations

- FormSubmit was tried first using one labeled setup request through AJAX and one through its standard endpoint; both returned server errors. No activation or successful delivery could be confirmed, so that integration was removed.
- Consulted Formspree’s official documentation for AJAX submission, the subject field, and the _gotcha honeypot.
- Chrome tests passed at 1440, 390, and 320 pixels for missing configuration, required/blank title validation, named and unnamed request payloads, success, server/network errors, retries, duplicate prevention, and layout. These used mocked responses and do not prove live email delivery.
- Whitespace checks passed. Changes remain local so an unconfigured form does not replace the live email-draft version.

### Remaining work

- Endpoint subsequently provided by the user; see the following entry for connection and deployment.

## 2026-09-30 — Connect direct book recommendations to Formspree

### Completed

- Connected the user-provided endpoint https://formspree.io/f/xwlpzaod to the recommendation form.
- Visitors submit directly from the website without an email app or an email-address field. The optional name controls the email subject as requested.
- Retained the tested validation, loading controls, spam honeypot, timeout, and retry/error handling from the preceding entry.

### Validation and observations

- Submitted one clearly labeled “Website form test — please ignore” through Chrome using the actual form and endpoint, with subject “Book Recommendation by Website setup”.
- Formspree returned HTTP 200 with ok:true, and the website displayed the confirmation message and cleared the form. This verifies backend acceptance; inbox receipt is not independently observable from this environment.
- Prior simulated tests covered desktop and mobile layouts, named/unnamed subjects, missing configuration, required titles, service failures, and duplicate submissions. No additional real test emails were sent.

### Remaining work

- None. Published in commit `de0f8ca`; verified the live Book Blog, books.js, and books.css exactly match the tested local files.

## 2026-10-01 — Refresh reading list and audit current website content

### Completed

- Book Blog now features four books: currently reading AI Ethics and Down and Out in Paris and London; recently read The Stranger (4/5, finished September 28) and The Woman Destroyed (5/5, finished September 1).
- Titles, authors, dates, review links, and covers verified against public Goodreads RSS. The Woman Destroyed has no rating in the feed; the user explicitly supplied 5/5 for the website. Preserve this user-supplied rating during future refreshes unless instructed otherwise.
- Added two cover images and changed the desktop book grid to two columns, retaining one column on mobile. Updated page descriptions, stylesheet cache version, reading-list date, and sitemap last-modified date.
- Checked podcast RSS (latest remains Scott Aaronson, Season 3 Episode 1), INSPIRE (same three papers), public X profile (no newer posts), After5 listings/search (no new talk found), and connected Instagram data through October 1.
- Instagram has only one non-science post within September 18–October 1: the September 25 coffee carousel, with 561 current lifetime interactions. Retained the existing September 17 travel post as the second non-science feature rather than reducing the six-post selection. No newer science post found. These counts are lifetime engagement, not gains during the date window.

### Validation and observations

- All six pages passed Chrome checks at 1440, 768, 390, and 320 pixels: images load, mobile menus work, footer years agree, and no horizontal overflow occurs. Existing fourteen podcast embeds and six Instagram/four X cards remain intact.
- Verified four book titles, two reading/two completed statuses, 4/5 and 5/5 ratings, and the recommendation tab and subject handling. No recommendation email sent during this update.
- Checked local links/assets across all six pages, visually reviewed the book layout, and passed whitespace checks. Unrelated local changes preserved.

### Remaining work

- None. Published in commit `fa0b548`; live HTML, stylesheet, both new covers, and sitemap verified byte-for-byte against local files.

## 2026-10-06 — Project checkpoint

### Completed

- Reviewed the worklog and Git history; the October 1 website refresh and deployment verification are fully recorded in commits `fa0b548` and `320bbce`.
- Confirmed the current reading-list preference: four books, with two currently reading and two recently read. AI Ethics and Down and Out in Paris and London are the selected current reads; The Stranger is rated 4/5 and The Woman Destroyed is rated 5/5, as explicitly supplied by the user.
- Retained the existing future-improvement backlog for a later session.

### Validation and observations

- This session updates documentation only. The last content-source audit and live deployment verification were on October 1; no new content refresh or live-site check was performed today.
- Existing local metadata changes, the deleted older CV file, and untracked HEIC photos remain untouched. No website implementation changes are pending in the tracked working tree.

### Remaining work

- None for this worklog update. Future content refreshes should recheck sources and preserve the user-supplied 5/5 rating unless the user changes it.

## 2026-10-08 — Refresh social content and review the website

### Completed

- Refreshed Social-Media.html with the October 7 AI mathematics/physics carousel and October 6 After5 reel, using verified Instagram captions, UTC publication dates, direct links, and two locally downloaded previews.
- Retained six cards in descending date order: four science/outreach posts and two personal/travel posts. No newer personal post was returned; retained September 25 coffee and September 17 travel as the established fallback selection.
- Added intrinsic dimensions to all six Instagram preview images to reserve space during loading.
- Updated the four X features with October 7 mathematics thread and October 5 postdoc-search announcement, retaining the two September 30 podcast posts. Used official oEmbed responses and verified the author. Standardized the profile button to X / Twitter.
- Linked the newly shared After5 reel from Outreach.html without treating its posting date as a new event date.
- Removed a duplicate tabindex attribute from the homepage main landmark.
- Rechecked the selected four-book reading list and changed its checked date to October 8. Preserved AI Ethics, Down and Out in Paris and London, The Stranger (4/5), and The Woman Destroyed (5/5); Goodreads now also returns the previously user-supplied 5/5 rating.
- Updated sitemap modification dates for the four changed public pages.

### Validation and observations

- [Goodreads currently-reading RSS](https://www.goodreads.com/review/list_rss/69055493?shelf=currently-reading&sort=date_updated&order=d) and [read RSS](https://www.goodreads.com/review/list_rss/69055493?shelf=read&sort=date_read&order=d) confirm the selected books and completion dates. No newer completed book was returned.
- [Official podcast RSS](https://rss.buzzsprout.com/2192541.rss) and Apple lookup confirm Scott Aaronson remains the newest release, Season 3 Episode 1. All fourteen existing players and platform links remain current.
- [INSPIRE author records](https://inspirehep.net/literature?q=a%20Garella%2C%20Prachi) return the same three papers and publication information. No newer talk listing was found in public searches; the new reel is featured as a clip from After5 talks.
- Used the Windsor.ai Instagram skill and connected prachigarella account to review August 1–October 8 media. Forced hourly refresh is unavailable on the trial plan; a normal connector read succeeded and returned both new October posts.
- Read the public X profile and verified new [mathematics thread](https://x.com/garellaprachi/status/2107959306347831673) and [postdoc-search post](https://x.com/garellaprachi/status/2107228279073644927) against official embeds. The unrelated October 6 personal post was not selected for the science/research section.
- All six public pages passed source checks for balanced tags, unique IDs/attributes, ARIA targets, internal links/anchors, readable images, correct intrinsic image dimensions, and alternative text. Verified social card counts/date order, podcast count, book selections/ratings, unchanged Formspree endpoint, and valid six-page sitemap. Diff whitespace checks passed with existing CRLF line endings recognized.
- Visually inspected both new image assets. Browser preview services were unavailable for both in-app browser and Chrome, so rendered desktop/mobile layouts and third-party widget execution were not retested. No form submission or email was sent.
- Fetched origin and confirmed local main equals origin/main before publication. Existing CV deletion, .DS_Store changes, and untracked HEIC photos are excluded from this update.

### Remaining work

- None. Published website commit `62d97f7`; [GitHub Pages deployment 37842197214](https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/37842197214) completed successfully. All six live public pages, sitemap, and both new image assets return HTTP 200 and match the local files byte for byte. Rendered browser checks remain unavailable as noted above.

## 2026-10-08 — Worklog checkpoint

### Completed

- Confirmed the October 8 website refresh, source checks, and successful live deployment are recorded in the preceding entry.
- Recorded the publication commits: `62d97f7` contains the website refresh; `997734b` records the completed live verification. Both were pushed to origin/main.
- Preserved the four-book selection, The Woman Destroyed’s user-supplied 5/5 rating, six Instagram cards with four science/two personal posts, and the future-improvement backlog.

### Validation and observations

- Reviewed the latest worklog entry and Git status. This checkpoint changes documentation only; it does not repeat the content audit or deployment checks.
- The website refresh is live and verified. Browser layout and widget checks were unavailable during the refresh and remain unverified for this session.
- Existing CV deletion, .DS_Store changes, and untracked HEIC photos remain untouched.

### Remaining work

- No website changes remain pending. This checkpoint is saved locally in WORKLOG.md.

## 2026-10-15 — Add new preprint and refresh the CV

### Completed

- Added arXiv:2610.18830 as the newest entry in Research.html, with author order, October 13 submission date, a short summary, and abstract/PDF links verified against the official arXiv record.
- Replaced assets/resume.pdf with the October 14 master academic CV from Postdoc Applications/Perpmanent_Docs/resume.pdf. The source worklog identifies this as the latest shared CV, including the new preprint and June 2027 expected PhD completion.
- Versioned all three CV links on the homepage and Research page to avoid stale browser caches, and updated their sitemap dates.
- Preserved the existing October 8 worklog checkpoint and unrelated local changes.

### Validation and observations

- The website PDF matches the master byte for byte (SHA256 a6fce7e665fbc596664e589e4b9dd1c0959900ea66c137edf343e046b5d8947e).
- All six public pages pass source checks for balanced HTML, unique attributes/IDs, ARIA targets, and local assets/anchors. Confirmed four publication entries, all three versioned CV links, and the six-page sitemap. Diff whitespace checks pass with CRLF recognized.
- Rendered and visually inspected both CV pages with macOS PDFKit; the publication entry, pagination, and layout are intact. The PDF itself was copied without editing.
- No browser provider is available in this session, so rendered website layout checks are unavailable.

### Remaining work

- None. Published in commit `0d9403d`. The live homepage, Research page, versioned CV download, and sitemap all return successfully and match the local files byte for byte. GitHub Pages run: https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/38797978055. Rendered website checks remain unavailable as noted above.

## 2026-10-15 — Complete the wider content refresh

### Completed

- Reviewed the established refresh workflow and preferences after the user clarified that the website update should include the other content sections.
- Added the October 14 new-paper announcement to the top of the four featured X posts in Social-Media.html, using X's official oEmbed markup and confirming the author and post URL. Retained the October 7 mathematics thread, October 5 postdoc announcement, and September 30 podcast reflection; removed the oldest displayed audio-download milestone.
- Rechecked the four selected books and their personal ratings against Goodreads, retained all selections, and updated the visible check date to October 15.
- Updated sitemap modification dates for Books and Social Media. The new preprint and latest CV from the preceding update remain intact.

### Validation and observations

- Read the [official podcast RSS](https://rss.buzzsprout.com/2192541.rss). Scott Aaronson remains the newest release, Season 3 Episode 1, September 28 UTC; no additional episode was needed.
- Read both [currently-reading](https://www.goodreads.com/review/list_rss/69055493?shelf=currently-reading&sort=date_updated&order=d) and [completed-book](https://www.goodreads.com/review/list_rss/69055493?shelf=read&sort=date_read&order=d) feeds. AI Ethics and Down and Out in Paris and London remain current reads. The Stranger (4/5, September 28) and The Woman Destroyed (5/5, September 1) remain the two latest completed books. Preserved the user's four-book selection and 5/5 preference.
- Used the Windsor.ai Instagram skill, rediscovered account/fields/options, and queried August 1–October 15. The normal read returned 22 posts, fetched October 15 at 20:00:53 UTC, with no post newer than October 7. Retained the six established cards, four science/two personal, including the September 25 and September 17 fallback personal posts. No forced refresh was requested.
- Read the live [X profile](https://x.com/garellaprachi) and verified the [October 14 announcement](https://x.com/garellaprachi/status/2110445325320130962) using official oEmbed. Kept the established science/research/podcasting focus.
- INSPIRE returns the same four papers now on the Research page; journal/preprint statuses agree. Public searches found no newer After5 talk listing; retained the existing two talks and reel.
- The future-improvement backlog remains a set of suggestions, not an approved redesign plan. No speculative new research, milestone, or personal-reflection copy was added.
- All six public pages pass HTML structure, duplicate attribute/ID, ARIA target, image alternative-text, local asset, and internal-anchor checks. Confirmed six Instagram cards, four X posts, official new embed markup/order, four book selections/ratings, fourteen podcast players, four publications, unchanged current CV hash, Formspree endpoint, and valid six-page sitemap. Whitespace checks passed.
- Browser services remain unavailable, so rendered layouts and third-party widget execution were not rechecked. No form submission or email was sent. Existing unrelated local changes are preserved.

### Remaining work

- None. Published in commit `398c9bc`; live Social Media and Books HTML match the checked local files byte for byte. The sitemap also matches when fetched with a cache-busting version query. Deployment run: https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/38798851608. Browser rendering remains unverified as noted above.

## 2026-10-16 — Add hiking to hobbies

### Completed

- Added hiking to the homepage’s “Beyond the equations” list of personal interests at the user’s request.
- Updated the homepage sitemap modification date.

### Validation and observations

- Confirmed the targeted text replacement and preserved the homepage’s CRLF line endings. Whitespace checks passed.
- This is a text-only change; no layout or functionality changes were needed. Existing unrelated local changes remain untouched.

### Remaining work

- None. Published in commit `a8a347b`; the live homepage matches the updated local file byte for byte, including hiking in the personal interests list.

## 2026-10-16 — Reorder research interests and add AI

### Completed

- Renamed the interests section to “Other Research Interests,” added Artificial Intelligence (AI), and moved the complete list below Publications and Preprints, before Academic Genealogy.
- Added spacing between the research introduction and publications, versioned the research stylesheet, and updated the Research sitemap date.

### Validation and observations

- Confirmed all six existing interests remain, AI appears once, and all four publication entries precede the interests section.
- HTML structure, local links, ARIA targets, and whitespace checks passed. Rendered browser layout was not checked.
- Preserved unrelated local changes.

### Remaining work

- None. Published in commit `f95cb55`; the live Research page and stylesheet both match the local files byte for byte.

## 2026-10-16 — Add upcoming November 17 public talk

### Completed

- Added “Do We Live in a Multiverse?” as a dedicated upcoming event above the past After5 talks, with the November 17, 2026 date, Houston venue/address, event and talk times, 21+ requirement, summary, and direct ticket link.
- Added an upcoming-talk navigation link and homepage notice. Updated the Outreach sitemap date.

### Validation and observations

- Verified the title, speaker, date, venue, and schedule against the user-supplied [Eventbrite listing](https://www.eventbrite.com/e/after5houston-do-we-live-in-a-multiverse-tickets-2003217186530), including its structured event data. The event is 6–8 p.m. CST; the talk is 6:30–7:30 p.m.
- Preserved both past talks and their photos. Used the existing responsive card styling for the upcoming listing.
- HTML structure, IDs, ARIA targets, local links/anchors, sitemap, and whitespace checks passed. Rendered browser layout was not checked. No tickets were purchased or forms submitted.
- Preserved unrelated local changes.

### Remaining work

- None. Published in commit `57028f2`; the live homepage and Outreach page both match the updated local files byte for byte.

## 2026-10-16 — Simplify upcoming talk listing

### Completed

- Reduced the upcoming multiverse talk card to its title, date, event time, location, and event-ticket link, as requested.
- Removed the description, topic tags, and additional attendance/schedule paragraph. Retained the verified November 17 date and 6–8 p.m. CST event time.

### Validation and observations

- HTML structure, IDs, ARIA targets, local links/anchors, and whitespace checks passed. Existing past-talk listings and unrelated local changes are preserved.

### Remaining work

- None. Published in commit `ea188b6`; the live Outreach page matches the simplified local file byte for byte.

## 2026-10-16 — Rename past-talks heading

- Changed the section heading to “Past public talks” at the user’s request.
- Verified the exact text replacement and whitespace. Published in commit `84e2ba7`; the live Outreach page matches the local file byte for byte.

## 2026-10-16 — Remove past-talks introduction

- Removed the sentence beginning “Big questions about the universe” beneath “Past public talks,” as requested.
- Exact removal and whitespace checked. Published in commit `bccbada`; the live Outreach page matches the local file byte for byte.

## 2026-10-28 — Refresh Instagram and audit current content

### Completed

- Refreshed Social-Media.html with three verified Instagram carousels: October 24 pumpkin outing, October 21 final-year physics PhD reflection, and October 19 zoo outing. Downloaded and visually inspected their three preview images and added descriptive alternative text.
- Preserved six cards with four science/research posts and two personal posts, newest first. The two new personal posts fall within October 15–28; replaced both September personal selections and the oldest science card. Retained the October 7 AI post, October 6 After5 reel, and September 21 physics reel.
- Updated the Social Media sitemap date. Preserved the four selected books, the user-supplied 5/5 rating, existing X embeds, upcoming November 17 talk, and future-improvement suggestions.

### Validation and observations

- Used the Windsor.ai Instagram skill and discovered account, fields, and options before querying August 1–October 28. Returned 25 posts with fetch timestamp October 28 at 17:02:55 UTC; separately verified all three new posts are carousels. No forced refresh or Instagram write was used.
- Official podcast RSS still lists Scott Aaronson as the newest episode (Season 3, Episode 1). INSPIRE's author API returns the same four papers and publication statuses; no research or podcast change was needed.
- Goodreads RSS URLs returned 404, and the available indexed profile was older than the last verified reading list. X's direct profile response requires sign-in to see posts. Retained existing book/X content and the October 15 reading check date rather than claiming a successful current verification.
- The existing November 17 event remains future-dated. The Eventbrite response did not provide usable event details for a fresh verification. No CV replacement was identified; the existing verified PDF remains unchanged.
- All six public pages passed balanced-tag, duplicate-attribute/ID, ARIA reference, image-alt, local-file and internal-anchor checks. Verified six ordered Instagram cards, four X embeds, fourteen podcast players, preserved book rating/Formspree endpoint, and six sitemap entries. Whitespace checks passed with CRLF recognized.
- No browser provider is available, so rendered layouts and third-party widgets were not retested. No form submissions or messages were sent. Existing unrelated PDF deletion, .DS_Store changes, and HEIC images remain untouched.
- Fetched origin and confirmed main matches origin/main before publication.

### Remaining work

- Published with explicit user approval in commit `33e17d6`. [GitHub Pages deployment 40742621941](https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/40742621941) completed successfully. The live Social Media page, sitemap, and all three new preview images match the local files byte for byte. No publication work remains. Goodreads/X freshness and rendered browser checks remain unavailable as described above.

## 2026-10-28 — Retry Goodreads verification

### Completed

- Retried the public profile, current/completed shelves, individual AI Ethics and Orwell reviews, and alternate RSS formats at the user's request.
- The directly fetched public profile is current: it shows AI Ethics as currently reading with progress of page 63 of 248 on October 25. It also displays Mahabharata Unravelled II and Six Not So Easy Pieces; this is only a partial view of six current reads.

### Validation and observations

- Shelf and individual-review requests redirect to sign-in. RSS requests still return 404. The profile does not expose the latest completed books, so absence of Orwell from its partial display does not establish completion.
- No browser session is available to check signed-in shelves. No website content or reading-list verification date was changed based on incomplete evidence.

### Remaining work

- Asked the user for books completed since October 15, personal ratings, and finish dates so the four-card selection can be updated accurately. This retry is recorded locally.

## 2026-10-28 — Update books from supplied Goodreads screenshot

### Completed

- Read the user-supplied IMG_8221.heic screenshot of the Goodreads Read shelf. Confirmed Down and Out in Paris and London: 3/5, finished October 25; Of Mice and Men: 4/5, finished October 23; What I Talk About When I Talk About Running: 3.5/5, finished October 22.
- Updated the four-card Book Blog to feature AI Ethics (still currently reading, confirmed from the public profile) and those three newest completed books, in descending completion order. Added verified Goodreads covers for the two new titles, accurate ratings including a half star, completion dates, and book links. Retained the known Orwell review link; no new personal-review IDs were inferred.
- Updated the reading-list check date and Books sitemap date. The screenshot itself remains private and is not included in the website repository.
- The Stranger and The Woman Destroyed rotate out of the featured selection. Preserve The Woman Destroyed's user-supplied 5/5 if it is featured again. The new screenshot shows The Stranger at 4.5/5 (not the previously recorded 4/5), with the same September 28 finish date; use the newer evidence for future display.

### Validation and observations

- Visually inspected the supplied screenshot and both new cover files. Covers come from the official Goodreads book pages and match the screenshot editions.
- The current-read confirmation comes from the directly fetched public profile; completed-book ratings/dates come from the user-supplied screenshot, not the unavailable RSS feed. No community ratings were substituted.
- Preserve unrelated local changes. Browser rendering remains unavailable in this session.

### Remaining work

- None. HTML structure, unique IDs/attributes, ARIA targets, local assets/anchors, four-card counts, dates/ratings, half-star glyph availability, unchanged form endpoint, sitemap, and whitespace checks passed. Published commit `e5cfc4d`; [GitHub Pages deployment 40776933994](https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/40776933994) completed successfully. Live Books HTML, sitemap, and both new cover images match the local files byte for byte. Rendered browser checks remain unavailable.

## 2026-10-28 — Worklog checkpoint after book update

### Completed

- Confirmed the user-approved book refresh is published and its live-file verification is recorded above. Website commit: `e5cfc4d`; verification record: `ce96472`, both pushed to origin/main.
- Current featured books: AI Ethics (currently reading); Down and Out in Paris and London (3/5, finished October 25); Of Mice and Men (4/5, finished October 23); What I Talk About When I Talk About Running (3.5/5, finished October 22).
- The supplied Goodreads screenshot resolved the missing completed-book details from the earlier retry. That earlier request for dates and ratings is no longer outstanding.

### Validation and observations

- Reviewed the worklog, latest commits, and working-tree status. This checkpoint is documentation only; no new content audit or deployment verification was performed.
- Retained the earlier notes on source access limits, unavailable browser rendering, future-improvement suggestions, and historical ratings. Unrelated local changes remain untouched.

### Remaining work

- None for the requested book update. This checkpoint is saved locally in WORKLOG.md.

## 2026-10-29 — Project checkpoint

### Completed

- Reviewed the latest worklog entries and Git history at the user's request. The October 28 Instagram and book refreshes and their successful publication checks are recorded above.
- Confirmed the latest local commit is `ce96472`, recording verification of the book update in `e5cfc4d`. Preserved the October 28 local checkpoint and all earlier entries.

### Validation and observations

- Checked working-tree status. Only the worklog is edited for this checkpoint; existing .DS_Store changes, the old CV deletion, and untracked HEIC photos remain untouched.
- No new website content changes, source refresh, browser checks, or live deployment checks were performed today. The most recent recorded live verification remains October 28.
- Future book refreshes should retain the screenshot-confirmed ratings and distinguish verified source data from unavailable Goodreads/X information. The future-improvement backlog remains suggestions, not an approved redesign.

### Remaining work

- No website implementation work is pending from the completed refresh. The October 28 and October 29 documentation checkpoints remain saved locally and uncommitted.

## 2026-11-04 — Refresh social posts, current reads, and CV

### Completed

- Refreshed Social-Media.html with the October 28 QCD existence-proof explainer and November 1 (UTC) Halloween carousel. Downloaded and visually inspected both previews. Retained six cards, four science/outreach and two personal, newest first; replaced the September physics reel and October zoo carousel. The two personal selections are the only personal posts in the October 22–November 4 window. Dates continue to use UTC consistently with earlier cards.
- Updated three of the four X features with the October 26 QCD discussion, October 17 podcast-promotion reflection, and October 16 Riemann-hypothesis/book post, verified through official oEmbed responses. Retained the October 14 paper announcement and the existing scrollable panel.
- Featured Kitchen and The Great Gatsby as the two current reads, verified from the live Goodreads profile, alongside Down and Out in Paris and London (3/5, October 25) and Of Mice and Men (4/5, October 23). Downloaded and inspected official Goodreads cover images. AI Ethics remains a current read on Goodreads but rotates out of the four-card selection; Murakami's confirmed 3.5/5 rating remains recorded above for future display.
- Replaced assets/resume.pdf with the October 28 master academic CV from Postdoc Applications/Perpmanent_Docs, including expanded publication author lists, the current research list, and corrected teaching roles/dates. Versioned all three CV links to 20261028 and updated the sitemap dates for the four changed pages.
- Preserved earlier local worklog checkpoints and unrelated local changes. Future-improvement ideas remain suggestions, not an approved redesign.

### Validation and observations

- Windsor.ai Instagram discovery and normal reads returned 13 posts from September 1–November 4, with fetch time November 4 at 21:27:32 UTC. No forced refresh, Instagram publishing, or comment action was used.
- The directly fetched Goodreads profile confirms Kitchen, The Great Gatsby, and AI Ethics are currently reading. Both RSS feeds return 404 and the completed shelf redirects to sign-in. Retained screenshot-confirmed completed-book ratings/dates and asked for any newer completions. The page explicitly distinguishes the November 4 current-read check from the October 28 completed-rating confirmation.
- Live X profile contents were accessible; all three added posts were verified as authored by @garellaprachi through official oEmbed, and the more informative October 26 post was selected over the same-day reaction GIF.
- Official podcast RSS still lists Scott Aaronson, Season 3 Episode 1, as the newest episode. INSPIRE returns the same four papers and publication statuses. The live Eventbrite page and structured event data confirm November 17, 6–8 p.m. CST, Patterson Park Patio Bar; the existing concise listing needs no change.
- The CV source worklog records approved October 28 teaching corrections. Rendered and visually inspected both pages with macOS PDFKit; no clipping or pagination issues observed. Website PDF is copied unchanged, SHA256 0c9764e9cfe7b78ada3043a5f0bd84619dd0d94dea7925fd0c4332b985bda238.
- All six public pages passed balanced-tag, duplicate-attribute/ID, ARIA target, local-file/internal-anchor, image decoding, dimensions, and alternative-text checks. Confirmed six ordered Instagram cards, four X embeds, four books, fourteen podcast players, four publications, unchanged Formspree endpoint, and six sitemap entries. Whitespace checks passed with CRLF recognized.
- Browser inventory returns no available browsers, so rendered website layouts and third-party widgets could not be checked. No form submission, email, or social message was sent. Existing .DS_Store files, old CV deletion, and HEIC photos remain untouched.
- Fetched origin and confirmed main matches origin/main before preparing publication.

### Remaining work

- Published in commit `902f7fd`. [GitHub Pages deployment 41917126322](https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/41917126322) completed successfully. All four changed pages, the CV, sitemap, and four new images return HTTP 200 and match local files byte for byte. Earlier local documentation checkpoints were included in this commit. No publication work remains. Completed-book freshness beyond October 25 and rendered browser checks remain unverified as noted above.

## 2026-11-06 — Project checkpoint

### Completed

- Reviewed the worklog and latest Git history at the user's request. The November 4 website refresh is recorded in `902f7fd`; its successful live verification is recorded in `6b341ae`. Both commits were pushed during that session.
- Confirmed the recorded refresh includes two newer Instagram cards, three newer X highlights, Kitchen and The Great Gatsby as featured current reads, and the October 28 master academic CV.
- Preserved the confirmed completed-book selection: Down and Out in Paris and London (3/5, October 25) and Of Mice and Men (4/5, October 23), along with the historical ratings and future-improvement suggestions recorded above.

### Validation and observations

- Checked local Git history and working-tree status. This session changes documentation only; no new source audit, website rendering, or live deployment verification was performed. The latest recorded live verification remains November 4.
- Completed-book freshness beyond October 25 remains unverified; no newer completion details have been supplied. The earlier browser-rendering limitation remains a record of checks unavailable during the refresh.
- Existing .DS_Store changes, the old CV deletion, and untracked HEIC photos remain untouched.

### Remaining work

- No website implementation or publication work remains from the November 4 refresh. This checkpoint is saved locally in WORKLOG.md and is not committed or pushed.

## 2026-12-31 — Refresh podcast, outreach, CV and Instagram

### Completed

- Added Season 3 episodes 4, 3 and 2 with Erez Lieberman Aiden, Yu-Dai Tsai and Andreas Karch, including summaries, UTC dates, YouTube players and listening links. Updated season navigation and featured the Aiden interview on the homepage.
- Moved the November 17 multiverse talk to the top of Past public talks. The homepage now links to the archived talk. Preserved the old fragment for visitors following earlier links and replaced the ticket prompt with event details.
- Copied the December 1 master academic CV unchanged and versioned all three CV links. Updated the sitemap for the five changed pages.
- Featured the Crystal Cave hike, Christmas in Texas and Marie Curie’s Nobel Prizes. Retained four science or research posts and two personal posts in descending UTC order. Preserved the November 6 checkpoint.

### Validation and observations

- Matched the three full episodes against the [RSS feed](https://rss.buzzsprout.com/2192541.rss), Apple Podcasts, Spotify, the official YouTube channel and YouTube oEmbed. Verified that the other 14 episodes are unchanged.
- Eventbrite marked the event ended. The December CV adds the November talk. Reviewed both pages using PDFKit and verified the website file matches the source. INSPIRE still lists the same four papers and publication statuses.
- Read 11 Instagram posts from November 1 through December 31 through Windsor.ai and inspected the new previews. The public Goodreads pages and feeds did not yield a newer verified reading list. X did not supply current posts. Retained the previous books, dates, ratings and X selections.
- Checked all six public pages for HTML structure, unique attributes and IDs, ARIA references, local links and anchors, decoded images, declared dimensions and alt text. Verified 17 podcast players, six Instagram cards, four X embeds, four books, the Formspree endpoint, sitemap and Git whitespace. Browser access was unavailable, so rendered layouts and media playback were not tested.
- The user approved publication after verification. Local HEAD matched origin/main before the update. Excluded unrelated Finder files, HEIC photos and the old CV deletion.

### Remaining work

- Published in `aceb8e0`. [GitHub Pages deployment 53082310132](https://github.com/PrachiGarella/prachigarella.github.io/actions/runs/53082310132) succeeded. All five updated pages, three new images, outreach stylesheet, CV and sitemap returned HTTP 200 and matched the local files byte for byte. No publication work remains. Goodreads and X freshness, browser rendering and playback remain unverified as described above.

## Entry template

Copy this template for subsequent sessions and place new entries above this section. Dates use the project’s local timezone, America/Chicago.

```markdown
## YYYY-MM-DD — Session title

### Completed
- Changes made and relevant file paths.

### Validation and observations
- Checks performed and their results; note any checks not performed when relevant.
- Decisions, constraints, or existing changes that affect the work.

### Remaining work
- Outstanding tasks or blockers, or “None.”
```
