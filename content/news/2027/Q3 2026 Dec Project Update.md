---
title: "Dec. 2026 Short Term Project Updates"  
date: 2026-12-12T14:00:00+12:00  
author: Kathy Davis  
summary: News from Jeremiah Coyle, Cvetomir Domiv, and Ethan Miller 




---
Here are the second updates for $9K projects funded in Q3 2026.  You can find overviews of these projects in the [original funding announcement](https://www.clojuriststogether.org/news/q3-2026-funding-announcement/). We also have a second report from a [Q2 $9k project](https://www.clojuriststogether.org/news/q2-2026-funding-announcement/#cvetomir-dimov-scicloj-documentation-and-plotting-libraries). Have fun diving in - Thanks everyone!   

**Q3 2026**  
- [Jeremiah Coyle: Documentation and Design Services for Key Community Projects: Malli, Squint, Flowstorm, ECA](#design-services-for-key-community-projects-jeremiah-coyle)  
- [Ethan Miller: Tablecloth](#tablecloth-ethan-miller)     <br>

**Q2 2026**  
- [Cvetomir Domiv: SciCloj Documentation and Plotting Libraries](#scicloj-documentation-and-plotting-libraries-cvetomir-domiv)  
<br>


## Design Services for Key Community Projects: Jeremiah Coyle   
Q3 2026 $9K Report 2. Published December 11, 2026   


### ECA project/docs site (eca.dev), redesign  

A redesign of the ECA docs site: the header, the docs pages, and every section of the landing page, in light and dark mode and at mobile and tablet widths.

- [Landing page: Hero](#landing-page-hero)
- [Landing page: Download buttons](#landing-page-download-buttons)
- [Landing page: Trusted by](#landing-page-trusted-by)
- [Header](#header)
- [Header: Theme toggle](#header-theme-toggle)
- [Header: Mobile menu](#header-mobile-menu)
- [Landing page: Page sections](#landing-page-page-sections)
- [Landing page: Protocol section](#landing-page-protocol-section)
- [Landing page: Major features](#landing-page-major-features)
- [Landing page: Config section](#landing-page-config-section)
- [Landing page: Community](#landing-page-community)
- [Docs pages](#docs-pages)
- [Build and tooling](#build-and-tooling)

<br>

## Landing page: Hero

- Add a dropdown to switch the editor previews
- Add a backdrop with subtle gradient coloring
- Add an additional background effect and an overlay layer that mutes the frame, effect and grain
- Add grain blur on the backdrop
- Tweak the CSS filter on the screenshots for light mode
- Add dark mode color filters for the screenshots
- Shrink the hero H1 to 56px under 960px and 38px under 640px
- Stack the showcase dropdown above the screenshots under 960px, with a solid menu
- Tune the showcase frame padding on tablet and mobile
- Make the screenshot window dots neutral gray
- Fix the hero showcase dropdown menu in dark mode
- Fix mobile page overflow, by letting the showcase button row wrap

<br>

<br>

### Landing page

**Before**: Teal hero with "AI Pair Programming in Any Editor" and editor tabs over the demo.<br>
**After**: White hero with "Agentic pair programming in your favorite editor", download buttons, and the demo on a gradient backdrop.<br>
<br><img src="https://github.com/user-attachments/assets/db09c548-1e82-4769-a81f-58b11120da43" alt="Before: Teal hero with &quot;AI Pair Programming in Any Editor&quot; and editor tabs over the demo. After: White hero with &quot;Agentic pair programming in your favorite editor&quot;, download buttons, and the demo on a gradient backdrop." width="798">

<br>

<br>

### Landing page, dark mode

The hero in dark mode, with the demo on a dark gradient backdrop:<br>
<br><img src="https://github.com/user-attachments/assets/c4b28517-d8cc-4007-a39e-8052b426c3ec" alt="The hero in dark mode, with the demo on a dark gradient backdrop" width="798">

<br>

## Landing page: Download buttons

- Restyle the download buttons
- Make the download buttons a grid of fixed-width cells: 6 across, 3 under 960px, 2 under 640px
- Keep the CTA button font size the same at every breakpoint
- Make the hero download buttons a full-width 2 by 3 grid on mobile
- Share one mobile tile gap between the download buttons and the tiles

<br>

<br>

Six pill buttons, one per editor, each with its logo and a download icon:<br>
<br><img src="https://github.com/user-attachments/assets/a0d6afcf-3f7e-4a5a-b189-179e86b0c51f" alt="Six pill buttons, one per editor, each with its logo and a download icon" width="798">

<br>

## Landing page: Logo cloud

- Add a logo cloud of the teams that use ECA
- Move the logo cloud under the showcase
- Make the tiles a full-width row of four at the desktop aspect ratio
- Reduce the top margin to `1.7rem`

<br>

<br>

"Trusted by the best" over a row of four logo tiles:<br>
<br><img src="https://github.com/user-attachments/assets/0841a295-0d23-4b8c-9b63-878dc9b4c1dd" alt="&quot;Trusted by the best&quot; over a row of four logo tiles" width="798">

<br>

## Header

- Add arrows on the header links that leave the site
- Add a search shortcut
- Add a GitHub link in the navbar
- Simplify the nav bar to Docs, ECA Protocol, Plugins and Support Us
- Group the tools on the right side
- Clean up the search box
- Align the header to the section gutter, keep the logo at narrow widths, and fix the gap between the logo and the name
- Show the full search field from 960px and the icon only below it, so tablet search works
- Replace the star counter with the bare GitHub icon under 640px
- Halve the gap between the compact search icon and the star counter
- Swap the resting and hover contrast of the header links and tools, with a little more contrast on the search field
- Fix the closed search box below 960px being invisible, from Material's zero-size mobile styles
- Fix the header border cascade, with a faint mobile border on the landing page

<br>

<br>

**Before**: Teal header with the repo stats and the full site nav on a second row.<br>
**After**: White header on one row, with a search shortcut, star counter, Slack and theme icons.<br>
<br><img src="https://github.com/user-attachments/assets/8567a897-a926-41b3-84fb-eb23ed932aa1" alt="Before: Teal header with the repo stats and the full site nav on a second row. After: White header on one row, with a search shortcut, star counter, Slack and theme icons." width="798">

<br>

## Header: Theme toggle

- Add a theme toggle, with native tooltips on it and on Slack
- Use a half-filled diamond for the theme button in both modes
- Follow the system light or dark setting: a change of the OS setting replaces a manual choice
- Hide the custom tooltip on devices with no hover
- The theme button tooltip reappearing when returning to the tab after a click

<br>

## Header: Mobile menu

- Move the menu button to the right end of the header, as two lines that animate into an X
- Make the mobile drawer full width, sliding in from the right, below the header
- Hide the drawer's title bar, GitHub bar and Home row
- Align the drawer rows and the back arrow with the header gutter
- Remove the shadows on the open drawer and the open search field
- Fade out the drawer and its scrim while search is open, so the results show
- Fix feature card icon trails showing above the open menu, and the page showing through a gap under the header

<br>

<br>

**Before**: A left drawer with its own title bar over a dimmed page.<br>
**After**: A full-width drawer under the header, with the menu button turning into an X.<br>
<br><img src="https://github.com/user-attachments/assets/9723b0bd-3f06-4cc2-ad6b-08e8e9ce2740" alt="Before: A left drawer with its own title bar over a dimmed page." width="400"> <img src="https://github.com/user-attachments/assets/bebd2b87-befe-4880-82ac-4429db83f5e4" alt="After: A full-width drawer under the header, with the menu button turning into an X." width="400">

<br>

## Landing page: Page sections

- Add a scrollbar minimum height, per-mode scrollbar contrast and Firefox scrollbar colors
- Update the main sections template
- Set the mobile section gap to `-1.2rem`
- Optimize the landing page background colors
- Optimize the eyebrows across light and dark themes
- Sentence-case the landing titles and labels, and use "open-source" in the copy and the footer
- Scale H2, H3, feature card titles and community text together with a gentler `--eca-hs` factor
- Scale the hero eyebrow and the section eyebrows separately at 640px
- Neutralize the blue-gray text colors
- Unify the corner radius across tiles, cards and frames
- Separate the tile and button background contrast, and set dark tile values

<br>

## Landing page: Protocol section

- Rename "Why ECA?" to "A protocol-first approach", left-aligned beside the hub image
- Update the hub image, and tweak the size of the illustration
- Balance the title wrapping and keep "protocol-first" together

<br>

<br>

### Protocol section

**Before**: "Why ECA?" centered, with a boxed diagram of editors and models.<br>
**After**: "A protocol-first approach" with icon trails on each item, and a hub of editors and models.<br>
<br><img src="https://github.com/user-attachments/assets/511fb41b-00a6-4d9b-8270-d8c3abbb2b94" alt="Before: &quot;Why ECA?&quot; centered, with a boxed diagram of editors and models. After: &quot;A protocol-first approach&quot; with icon trails on each item, and a hub of editors and models." width="798">

<br>

<br>

### Protocol section, dark mode

The same section in dark mode:<br>
<br><img src="https://github.com/user-attachments/assets/19ff706b-6bf5-4da4-a499-12125e197df5" alt="The same section in dark mode" width="798">

<br>

## Landing page: Major features

- Remove the Major features frame, so the cards sit flush on the page with a minimum height
- Make all feature cards the same: title, one-sentence group summaries, and working border and shadow switches
- Cap stacked cards at 384px wide, left-aligned
- Replace the feature card icons with a repeating fading icon trail
- Limit the feature card hover to devices that can hover
- Update the Chat card copy
- Keep the feature titles on one line

<br>

<br>

**Before**: White cards in a framed section, with small uppercase group labels.<br>
**After**: Gray cards flush on the page, with group titles and summaries, and icon trails after the titles.<br>
<br><img src="https://github.com/user-attachments/assets/83d02b20-9480-4352-ab44-3a4b60c83031" alt="Before: White cards in a framed section, with small uppercase group labels. After: Gray cards flush on the page, with group titles and summaries, and icon trails after the titles." width="798">

<br>

## Landing page: Config section

- Match the config window bar to its code background and shorten the window
- Sentence-case the title and buttons, and show the slide beside a light code window on a gradient backdrop

<br>

<br>

### Config section

**Before**: Title-case buttons, and a dark code window beside the slide.<br>
**After**: Sentence-case buttons, and a light code window on a gradient backdrop.<br>
<br><img src="https://github.com/user-attachments/assets/ddfd737d-3a66-4bd8-84ac-21104d055568" alt="Before: Title-case buttons, and a dark code window beside the slide. After: Sentence-case buttons, and a light code window on a gradient backdrop." width="798">

<br>

<br>

### Config section, mobile

The slide stacked above the code window on mobile:<br>
<br><img src="https://github.com/user-attachments/assets/165e3c64-e190-41e5-89f0-297cf1c18409" alt="The slide stacked above the code window on mobile" width="555">

<br>

## Landing page: Community

- Clean up the community section at the bottom of the homepage
- Solve for inverted animations and screen recordings
- Fit the community buttons to their content on mobile
- Color the heart red and the Slack logo, and shrink Slack to 80 percent
- Make the community heading an H1 matching the hero headline, under a "Join the community" eyebrow
- Set the contributor avatar size multiplier to 1.1
- Tweak the spacing in the community section: one gap above and below the avatar row

<br>

<br>

**Before**: "Join the Community" under a "Free & Open Source" pill, with boxed buttons and a teal footer.<br>
**After**: "Free & open-source" as an H1, with pill buttons, a red heart, a color Slack logo and a white footer.<br>
<br><img src="https://github.com/user-attachments/assets/f03fc1a7-996d-43a7-bc5a-927e369ed27b" alt="Before: &quot;Join the Community&quot; under a &quot;Free &amp; Open Source&quot; pill, with boxed buttons and a teal footer. After: &quot;Free &amp; open-source&quot; as an H1, with pill buttons, a red heart, a color Slack logo and a white footer." width="798">

<br>

## Docs pages

- Add new docs styling in light and dark mode
- Add a footer design for the docs pages
- Optimize the footer design
- Use the global accents on the tabs in the docs pages
- Tweak the info box border
- Set the docs heading weight to 510 and give docs H2 a `2.8em` top margin
- Center the copyright and social rows in the footer when they stack under 719px
- Fix the primary buttons on the Install page

<br>

<br>

### Docs page

**Before**: Teal header with the full site nav under it.<br>
**After**: White header with the nav on one line, and lighter headings.<br>
<br><img src="https://github.com/user-attachments/assets/7dd428f5-c6ad-430b-9037-a87a368f126f" alt="Before: Teal header with the full site nav under it. After: White header with the nav on one line, and lighter headings." width="798">

<br>

<br>

### Docs page, mobile

**Before**: Teal header with the site title and a menu button at the left.<br>
**After**: White header with search, GitHub, Slack and theme icons and the menu button at the right.<br>
<br><img src="https://github.com/user-attachments/assets/58fc6604-082b-49ca-84d4-afd098f7f30e" alt="Before: Teal header with the site title and a menu button at the left. After: White header with search, GitHub, Slack and theme icons and the menu button at the right." width="560">

<br>

<br>

### Docs page, dark mode

The ECA Protocol page in dark mode:<br>
<br><img src="https://github.com/user-attachments/assets/3e8a89db-287d-4054-8001-f8d1904478fe" alt="The ECA Protocol page in dark mode" width="798">

<br>

<br>

### Install page buttons

**Before**: A boxy dark button with a heavy shadow, and plain tab icons.<br>
**After**: A pill button with the editor logo, and colored tab icons.<br>
<br><img src="https://github.com/user-attachments/assets/78389624-0cb2-4932-b1f4-74f25a615c9f" alt="Before: A boxy dark button with a heavy shadow, and plain tab icons. After: A pill button with the editor logo, and colored tab icons." width="798">

<br>

## Build and tooling

- Add a `bb local-webpage-no-docker` task, with the local docs tasks aligned with `development.md`
- Add separate page widths for the landing page and the docs pages
- Add a shared `--eca-gutter` (`2rem`, `1rem` under 640px) so the header and section padding line up
- Use `material.extensions.emoji` instead of the deprecated `materialx.emoji` in `mkdocs.yml`
- Limit the root font size to 125%
- Set the global width to `67.5rem`
- Switch to Inter variable from Google Fonts, with weight and optical size axes
- Update the changelog
- Update mkdocs
- Remove the unnecessary copying of the changelog and readme files into the docs folder <br>

---

## Tablecloth: Ethan Miller  
Q3 2026 $9K Report 2. Published December 6, 2026   

November went into two of the grant's three goals, plus one side quest:  

1. **Code generation (goal 2).** The cleanup I started in October continued. The first docstring fixes landed, and the next two steps are open for review.
2. **The Column API tutorial (goal 1).** I picked a subject and set up its data.
3. **Side quest: faster `lag`/`lead`.** Not part of the original plan.

### Code generation
A code generator writes much of Tablecloth's public API. The goal is a generator that is easy to run, tested, and checked automatically, so that fixing docs or adding operations (goal 3) is safe. I've split this into small steps, each its own pull request, in roughly this order:
1. **Foundation:** one command to regenerate, a CI check for stale files, and keeping the generator out of Tablecloth at runtime.
2. **Core:** turn the generator into small functions that can be tested on their own.
3. **Fixes that depend on the core:** pass options through correctly in the Dataset aggregators, fix or remove the percentiles function, keep deprecation markers on generated functions.
4. **Generated docs:** rewrite the Column and Dataset operator docstrings.
5. **Guards:** a CI check for docs and their examples.

#### Done in November

**Foundation merged ([#221](https://github.com/scicloj/tablecloth/pull/221), [#222](https://github.com/scicloj/tablecloth/pull/222)).** The October PRs for one-command regeneration (`clojure -M:regen`) and the CI check for stale generated files merged on Nov 1.

**Column API docstrings fixed and kept in sync ([#227](https://github.com/scicloj/tablecloth/pull/227), merged).** October's audit found Column API docstrings that were wrong or garbled. The generator copies them into the public API word for word. This fixes them at the source and adds a test that fails, naming the function, if someone edits a docstring and forgets to regenerate. Dataset API docs wait for the generator core.

#### In review now

**Keep the generator out of Tablecloth at runtime ([#228](https://github.com/scicloj/tablecloth/pull/228)).** This is the last foundation step. Last month's version ([#223](https://github.com/scicloj/tablecloth/pull/223)) was merged into the wrong branch and never landed. #228 redoes it on the main branch with two improvements: the helper it moves is private, so it doesn't become public API, and a new test checks that loading Tablecloth no longer loads the generator.

**Make the generator testable and move it out of the library ([#229](https://github.com/scicloj/tablecloth/pull/229)).** This is the core step, stacked on #228. The generator's building functions now take plain data, so they can be unit-tested, and the generator moves to the development folder, so it no longer ships with Tablecloth. The generated code stays byte-for-byte the same. A first attempt rewrote too much, so I redid it as the smallest change that works.

#### Next in line

I've started on passing options through correctly in the Dataset aggregators, stacked on #229. After that come the remaining steps above.

## Column API tutorial

I wanted an example where several Column API operations are clearly the point, not a big pipeline where column work appears only after long preparation.

I chose a short melody: the opening of Beethoven's "Ode to Joy." A melody is a column of pitches and durations, and musical ideas map neatly onto column operations:

- **Intervals** are the differences between neighbouring notes (a shift plus a subtraction, which is where the new `lag` comes in).
- **Transposing** is adding a constant.
- **Inverting** is flipping the sign of the intervals.
- **Rebuilding the tune** from its intervals is a cumulative sum.

I plan to show the results as plots and, ideally, play them as audio.

**Draft: melody data and notebook starting point ([#226](https://github.com/scicloj/tablecloth/pull/226)).** This adds the first eight bars as a small CSV file checked note by note against a second transcription. It also adds an empty notebook that loads and plots the notes. The tutorial will live in the Tablecloth repository. It may become a Scicloj Civitas post later.

At the end of the month I began the analysis, working through the Column API operations by hand. Then I'll write the tutorial.

### Side quest: lag and lead

**Direct column shifts ([#225](https://github.com/scicloj/tablecloth/pull/225), merged).** `lag` and `lead` shift a column's values down or up, for example to compare each value with the previous one. They used a rolling-window engine that built a whole window for every row, though a shift needs only one value. That made them slow, and they padded the edges with `0`, lost the column's data type, and ignored missing values. Now they shift the column directly:

- About 11× faster (on a million rows, roughly 39 ms down to 3.5 ms).
- They are also in the Column API (`tcc/lag`, `tcc/lead`), and the dataset versions call those.
- They keep the column's data type and its missing values.
- A new `:fill-with` option sets what goes in the empty edge rows, and the value must fit the column's type.

This is a small breaking change: edge rows are now missing instead of `0`. To get the old behaviour, pass `{:fill-with 0}`.

This also lays groundwork for [tablecloth.time](https://github.com/scicloj/tablecloth.time), which can build a time-aware `lag`/`lead` (shift by a period like "one day", not just by rows) on these direct shifts. I wrote about relaunching that project in [Relaunching tablecloth.time: Composability Over Abstraction](https://humanscodes.com/tablecloth-time-relaunch).

### Next month

- Get #228 and #229 merged, and work through the remaining code-generation steps as far as time allows.
- Finish the melody analysis and write the tutorial. This is the priority for December.
- Lifting more operations into the Column API (goal 3) depends on finishing the generator work, so it will mostly fall outside this grant period. I'll cover where it stands in the final report. <br>

---

## SciCloj Documentation and Plotting Libraries: Cvetomir Domiv  
Q2 2026 $9K Report 2. Published December 1, 2026  

During the second period, the project continued along two lines. First, the dashboard library *dashje* was further developed. This included working on the Input Map, which would then be parsed and rendered as a dashboard. An Input Map parser was added to the UI and its schema was defined in Malli. The code interface for creating Input Map was also created. The work around Input Map was also documented. Finally, a Clojure Civitas article describing the *dashje* was written.  

The second line of work was around porting the dataset library *tablecloth* to Clojurescript. Five files have already been ported, which inclue 4 files from tablecloth.api ("columns.clj", "dataset.clj", "rows,clj" and "utils.clj") and a file from tablecloth.utils ("strings.clj").   












