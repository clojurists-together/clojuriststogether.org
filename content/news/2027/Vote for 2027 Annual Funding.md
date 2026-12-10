---
title: "Vote on 2027 Annual Funding"
date: "2026-12-09T14:00:00+12:00"
author: Kathy Davis
summary: "It Is Up To You to Decide Who Will Receive Funding"
draft: True 
---


Greetings Clojurists Together Members! 

We put out the call - and were inundated with applications for 2027 Annual Funding!  We received 29 applications. The board reviewed and has decided to present 18 finalists to the membership for your vote. In addition to the quality and the potential impact of the projects described, we considered:  

- the applicants' track record working with Clojure and with the Clojure community   
- the project status (existing or new) and community usage   
- the applicants' direct involvement in developing the proposal (as opposed to being written entirely or almost entirely by AI)  <br>  

We offer funding for new or smaller projects throughout the year - so those who did not make the finalists list or the final awards can always take advantage of those opportnities.   

Now it is up to you, the members, to select the 4 developers who will each receive $1,400 monthly stipends (for a total of $16,800 USD). **Be on the lookout for an email that contains the link to your Ranked Vote ballot.** Deadline for voting is **18 December 2026** 11:59 pm. Pacific Time. 

**We also need your help!** Unfortunately this is a reduction from our past Annual funding awards ($18K to 5 developers). Several of our larger members need to tighten their budgets for 2027 which has had a direct impact on the number of projects and amount of funding we can award in 2027. You can help by raising Clojurists Together with the leadership and decision-makers of your organization:

1. **Not a member yet?**, join as a [company member](https://www.clojuriststogether.org/companies/)
2. **Already a member?** Thank you! Please consider increasing your membership level.

If you'd like to help talk to your leadership team but are not sure where to start, get in contact [hi@clojuriststogether.org](mailto:hi@clojuriststogether.org), we have some resources and can help put together a business case for joining Clojurists Together.

You can review past long-term project updates on our [website](https://www.clojuriststogether.org/news/) to get an idea of what past annual (or long-term) funding recipients have been able to accomplish with your support (pretty amazing!)

Thanks again to all the members for making this happen. We know from our surveys that more then 90% of our members refer to this work on a regular basis. This is a testament to the value and importance of these projects - which is what it is all about! 


### Deadline for your vote to be counted: December 18, 2026 11:59 pm Pacific Time  

Here we go ..in alphabetical order (by last name)....  


- [Walber Araújo](#walber-araújo)
- [Cameron Barre](#cameron-barre)
- [Bozhidar Batsov](#bozhidar-batsov)
- [Michiel Borkent](#michiel-borkent)
- [Arne Brasseur](#arne-brasseur)
- [Jeremiah Coyle](#jeremiah-coyle)
- [Eric Dallo](#eric-dallo)
- [Dragan Djuric](#dragan-djuric)
- [Christophe Grand and Baptiste Dupuch](#christophe-grand-and-baptiste-dupuch)
- [Bastien Guerry](#bastien-guerry)
- [Shantanu Kumar](#shantanu-kumar)
- [Casey Link](#casey-link)
- [Matt Parrett](#matt-parrett)
- [Adrian Smith](#adrian-smith)
- [Johnny Stevenson](#johnny-stevenson)
- [Nicholas van de Walle](#nicholas-van-de-walle)
- [Jeaye Wilkerson](#jeaye-wilkerson)
- [Oleksandr Yakushev](#oleksandr-yakushev)

---

## Walber Araújo

**GitHub/Website:** <https://github.com/walber-araujo>

### What do you plan to work on throughout the year?

This project builds on my previous work on investigating code smells in the Clojure ecosystem at the Federal University of Campina Grande (UFCG), developed under NuFuturo, a research collaboration between UFCG and Nubank. I led the study behind the [Clojure code smells catalog](https://github.com/nufuturo-ufcg/clj-smells-catalog), which documents 34 code smells validated by 95 developers, including the language's main maintainers, during an official, dedicated Clojure Guild Session focused on catalog validation.

This [preliminary study](https://cbsoft.sbc.org.br/2026/data/papers/workshops/Code%20Smells%20in%20Functional%20Programming%20Initial%20Findings%20from%20a%20Grey%20Literature%20Review%20on%20Clojure.pdf) was accepted at SE4FP/CBSoft 2026, and the full version is currently under submission to the Empirical Software Engineering (EMSE) journal.

I also co-authored [ARIT](https://github.com/nufuturo-ufcg/clj-smells-arit), a static analyzer that detects the catalog's smells, accepted at the [SBES 2026 tool track](https://cbsoft.sbc.org.br/2026/data/papers/sbes/ARIT%20A%20Tool%20for%20Detecting%20Code%20Smells%20in%20Clojure%20Programs.pdf). We have also started contributing the catalog's smells to clj-kondo: a Conditional Build-Up linter is already merged into its main branch, and a Blocking Inside Go linter has been [approved by the maintainer](https://github.com/clj-kondo/clj-kondo/issues/2802).

Given this context, in 2027 I will work on the next step, an open-source multi-agent system that automatically refactors the smells and issues detected by ARIT and clj-kondo. The goal is to go from detection to fixes that developers can trust. LLM agents will propose refactorings and explain each change. Every change will be validated with static analysis, the project's own tests and LLM judges before reaching a maintainer, so behavior is preserved and the problem is actually removed.

Alongside the system, I plan to build a catalog of refactoring strategies for each smell, integrate the tool into everyday workflows such as the command line, CI pipelines and editors, and evaluate it on real open-source Clojure projects. I will also keep contributing catalog smells as clj-kondo linters, starting with Blocking Inside Go. As with the catalog, priorities will be defined together with the community. Validated fixes will be sent upstream as pull requests where maintainers agree, and the results and dataset will be published openly.

### Why is this work important to the Clojure community?

First and foremost, the Clojure community has already demonstrated that this work addresses a relevant need. The study was carried out in the community's main channels, including Reddit, Slack, Discord and ClojureVerse. The catalog has more than 100 stars on GitHub, our Reddit posts received 121 upvotes and more than 40,000 views, and two surveys collected 139 responses and more than 200 optional comments. Community members dedicated time specifically to discussing the proposed code smells, voting on their relevance, and reviewing and accepting related PRs into clj-kondo. The catalog was also validated by 95 developers, including the language's main maintainers, during an official, dedicated Clojure Guild session.

Clojure has a mature linting ecosystem, but it focuses on local, syntactic issues, leaving many design-level smells without tool support. The catalog and ARIT now help developers find these problems, but fixing them is still manual, takes time, and is often postponed.

This project turns detection into fixes that developers can trust. Before it is proposed, each change goes through several layers of verification. The project's own tests must pass, static analysis must confirm that the smell is gone and that no new ones were introduced, and LLM judges assess whether behavior was preserved. No automated process can fully guarantee correctness, but combining these checks greatly reduces the risk of regressions, and maintainers always have the final say. This way, the community gets help with maintenance without receiving unchecked AI-generated code. The project also fits into tools the community already uses, since it refactors issues found by clj-kondo, the most widely used Clojure linter, and I will keep contributing new linters for the catalog's smells to clj-kondo itself.

It can also help people learn Clojure. A linter only points out that something is wrong. This system explains why the code was a problem and why the refactored version is more idiomatic, using the developer's own code as the example. Together with the refactoring strategies, this makes the tool useful for newcomers who are still learning the language. Finally, the evaluation will produce open evidence on how well automated refactoring works in a language with macros, laziness and its own concurrency model, which can guide future tools in the ecosystem.

### Is there anything else you would like us to know?

I'm an undergraduate student at UFCG, Brazil. My work so far has been built together with the Clojure community, and I plan to keep it that way. The catalog came from mining what Clojure developers actually discuss: blogs, forums, and GitHub issues, pull requests and code. It was refined through conversations in community channels such as Slack, Discord and Reddit, then validated with a survey of 95 developers and a Clojure Guild session. Community feedback shaped the catalog directly. For example, practitioners pointed out that traditional object-oriented smells mattered little in Clojure, and we changed the catalog based on that.

I want to follow the same approach for this project. I'll share early results in community channels, ask developers and maintainers which smells and projects matter most to them, and use their feedback on the proposed refactorings to decide what to prioritize. The goal is a tool the community actually wants and uses. All work will be open source, and I'll report progress openly and continuously.

This opportunity is also particularly important for my professional development, as I am about to begin my career. Working closely with an international open-source community, learning from experienced developers and language maintainers, and contributing tools that address real-world needs will be a valuable foundation for my career as a software engineer and researcher.

[Back to list](#applicants)<br>  

---

## Cameron Barre

**GitHub/Website:** <https://github.com/cjbarre>

### What do you plan to work on throughout the year?

I plan to advance [Grain](https://github.com/ObneyAI/grain), an open-source Clojure toolkit for building information systems with AI. My goal is to make it a tool Clojure teams can reach for when they want to build these systems and run them in production.

Improve production performance. Benchmark realistic workloads, identify bottlenecks, and optimize core paths such as catching up and rebuilding read models. Publish before-and-after results so users can see where Grain improved and where the tradeoffs remain.

Make Grain easier to get started with. Create a quickstart and runnable examples that take developers from their first command and event to a working application they can adapt to their own domain.

Continue evolving Grain’s design. Build and test real workflows to see which parts of Grain make it easier to build with AI and which get in the way. One design priority is making it easy to trace a business rule from the specification to the running system, so developers can verify behavior when they or a coding agent make a change.

### Why is this work important to the Clojure community?

Grain gives Clojure developers an open-source foundation for building information systems with AI. It brings together event sourcing, explicit business rules, and the live REPL so developers can inspect what a system did and verify that it still behaves as intended, even when a coding agent helped write the change.

The response from the community tells me this work is meeting a real need. As of November 27, my [Developer Voices interview](https://www.youtube.com/watch?v=WhXPEmdNRpA) had about 18,000 views on YouTube, and my [Clojure/Conj 2026 talk](https://www.youtube.com/watch?v=YKFxDDtfJVI) had about 14,000. I’ve also seen more people in the Clojure community start trying Grain for themselves. This funding would help them go from trying it out to building and running their own systems, with a faster runtime, a clearer path to getting started, and a design informed by what they encounter along the way.

### Is there anything else you would like us to know?

\<3

[Back to list](#applicants)

---

## Bozhidar Batsov

**GitHub/Website:** <https://github.com/bbatsov>

### What do you plan to work on throughout the year?

I plan to continue my ongoing work on nREPL, CIDER, and their (growing) ecosystem of projects. Some of the highlights would be:

- finalizing the nREPL protocol spec and ensuring that all popular nREPL implementations adhere to it

- continue related work on proof (the official nREPL compatibility suite that I've developed recently, with the support of Clojurists Together)

- continue my work on neorepl (CIDER in a terminal REPL) - I see this project as a spiritual replacement to the now defunct reply project and an important way to showcase the power of CIDER and nREPL in an editor/IDE agnostic way

- finish the migration of essential functionality from refactor-nrepl and clj-refactor.el to CIDER

- improve essential CIDER features like the debugger, the test runner, the inspector, etc and work towards the next big milestone (CIDER 3.0)

- improve the ClojureScript experience in CIDER (and more broadly - the nREPL support for ClojureScript and other Clojure implementations)

- continue to refine and improve the core nREPL functionality

- improve some of our more niche projects like drawbridge (nREPL transport over HTTP), sayid, etc

- improve the documentation of all the essential projects in the ecosystem

This year has been very productive for CIDER's ecosystem, and I'd love to keep this momentum going in 2027.

Most relevant projects live under:

- [github.com/clojure-emacs](https://github.com/clojure-emacs)

- [github.com/nrepl](https://github.com/nrepl)

### Why is this work important to the Clojure community?

Almost all Clojure development tools rely on nREPL internally, and many of them also leverage additional libraries like cider-nrepl, orchard, etc, that were originally developed for CIDER.

CIDER is still one of the most popular development environments for Clojure, and it's widely emulated by environments for other editors and IDEs.

I see their continued maintenance and evolution as key to the long-term improvement of development tooling/experience for Clojure developers.

### Is there anything else you would like us to know?

Clojurists Together has supported my work in the past, for which I'm extremely grateful.

[Back to list](#applicants)

---

## Michiel Borkent

**GitHub/Website:** <https://github.com/borkdude>

### What do you plan to work on throughout the year?

**My main projects are clj-kondo, babashka / SCI, and squint/cherry.**

Links:

- [github.com/babashka/babashka](https://github.com/babashka/babashka)

- [github.com/clj-kondo/clj-kondo](https://github.com/clj-kondo/clj-kondo)

- [github.com/babashka/sci](https://github.com/babashka/sci)

- [github.com/squint-cljs/squint](https://github.com/squint-cljs/squint)

- [github.com/squint-cljs/cherry](https://github.com/squint-cljs/cherry)

Here are the main items I want to focus on in 2027:

**Babashka**

- Improve delivery mechanism for pods and increase scope for FFI shared libraries

- Remaining work on babashka tasks (e.g. colored output for parallel tasks)

- Include (parts of) [bbin](https://github.com/babashka/bbin) (package manager for bb scripts/projects) in bb itself

- Better support for self-contained binaries

- Compatibility with more Clojure libraries

- More libraries that use [babashka.ffi](https://github.com/babashka/ffi)

- SCI: make babashka scripts both load and run faster

- Babashka upgrade command (to upgrade babashka itself when not installed via package manager)

- Performance and bugfixes

**Clj-kondo**

- Better support for setting the expected dialects in a .cljc file

- Better support for Clojure dialects, starting with ClojureDart and Jank

- Project configuration (rather than doing everything via command line arguments)

- Incremental analysis (not re-linting everything when switching branches or in case of minor edits)

- More code metric / cyclomatic complexity related linters

- Run exported config/hooks directly from a classpath (depends on the previous point)

- Improvements to the type system

- Configurable linter messages

- Performance and bugfixes

**Misc**

- Squint: support for running HoneySQL

- Scittle2: [Scittle](https://github.com/babashka/scittle) but based on squint or cherry

- Clojure CLI: attend meetings of the Clojure CLI working group and provide feedback

- Overall: performance improvements and bugfixes of all my projects

Apart from these long-term goals, there are plenty of maintenance-type issues to work on. Babashka consists of several libraries like SCI, fs, process, cli, deps.clj, http-client and edamame that benefit not only babashka, but also the wider Clojure ecosystem. These libraries all need some love from time to time.

### Why is this work important to the Clojure community?

Clj-kondo and babashka are used by a large portion of the community and available in popular editors like Calva and Cursive. I think it's fair to say they are established projects and lots of people rely on them from day to day. In the State of Clojure 2025 survey, 3 out of 5 respondents said they use babashka, ahead of ClojureScript for the second year in a row. Rich Hickey considers babashka an official Clojure dialect, alongside ClojureScript, ClojureCLR, ClojureDart and Jank. Babashka, clj-kondo and squint have 4.6k, 1.9k and 938 stars on GitHub respectively. The babashka and clj-kondo channels on Clojurians Slack have over 2000 and 1100 users.

Babashka consists of several libraries like SCI, fs, process, cli, deps.clj, http-client and edamame that benefit not only babashka, but also the wider Clojure ecosystem. Work on my projects also flows back upstream: in 2026 I contributed async/await support to ClojureScript, which benefits all ClojureScript users.

### Is there anything else you would like us to know?

Thank you so much to Clojurists Together for keeping the Clojure OSS ecosystem sustainable!

[Back to list](#applicants)

---

## Arne Brasseur

**GitHub/Website:** <https://github.com/plexus>, <https://github.com/lambdaisland>, <https://github.com/corgi-emacs>

### What do you plan to work on throughout the year?

The past year I did over 30 releases of the various lambdaisland libraries. Work went into launchpad, kaocha-cljs, config, makina, cli, classpath, dbus-client, and others.

I also made clojurians-log-v2 ready for production, and moved the log to a new server with the new software.

I started working on Corgi again, a minimal, clojure-focused set of emacs configuration packages.

I don't know exactly what 2027 will bring, but it will look somewhat similar, with releases across the two dozen libraries I maintain, and work on community infrastructure (clojureverse, clojurians-log). I'd love to better document Corgi so it becomes an attractive editor offering for clojure.

### Why is this work important to the Clojure community?

Kaocha alone has about 10M downloads, most production deployments have at least one lambdaisland library in their stack (uri, deep-diff, ornament, ...). Independent community infrastructure means we're not at the mercy of big players like slack.

### Is there anything else you would like us to know?

I'm organising HeartConf this year, the successor to Heart of Clojure

[Back to list](#applicants)

---

## Jeremiah Coyle

**GitHub/Website:** <https://github.com/paintparty>

### What do you plan to work on throughout the year?

I am currently working on [a series of design and documentation collaborations with key community projects](https://www.clojuriststogether.org/news/q3-2026-funding-announcement/#jeremiah-coyle-documentation-and-design-services-for-key-community-projects-malli-squint-flowstorm-eca), funded by Clojurists Together (Q3, 2026). This is going better than expected with great outcomes thus far for the [Squint playground](https://squint-cljs.github.io/squint/) and the [eca.dev project/docs site](https://eca.dev/). The Squint project site, Flowstorm, and Malli are on deck for December and January. With annual funding from CT, my primary focus would be doubling down on these unique and productive collaborations.

Specific things i would work on with this funding:

- Continued development on the ECA branding, project site, and docs

- UI Design + product development for ECA Desktop app

- Continued design + dev on the Squint Playground and Squint project/docs site.

- Squint/Reagami example apps

- Continued work on Flowstorm app and docs

- Continued work on Malli docs, if needed. A simple, interactive Malli playground for testing and learning could be a nice addition.

With this funding, I would also cultivate two or three more collaborations over the course of the year, applying the same set of selection criteria as the current projects:

1\) The project is relevant to the community

2\) The project has already received funding from CT or Nubank

3\) The maintainer believes that the project would stand to benefit from professional design & documentation services

Testimonial from collaborators on the current CT Q3 project:

"The Squint playground now looks a lot better and more user friendly. Thanks to Clojurists Together, it’s been great to have an experienced, professional designer invested in the project."

-- Michiel Borkent

"The work from Jeremiah on ECA webpage was amazing! His professional experience, suggestions and changes were great, improving docs and making ECA look way more pro. Also, it has been pretty fun to work with him on the project."

-- Eric Dallo, creator of Clojure LSP and ECA.

In addition the community design & documentation collaborations, my secondary focus would be maintaining and developing a suite of related projects that I’ve been working on since 2022. They cluster around the general themes of UI (web and TUI) and developer tools (with an emphasis on hi-fidelity presentation of warnings and error messages). Three of these projects have received experimental funding by CT in the last 2 years (Bling, Fireworks, and Kushi). Four others arose out of early-stage work that I did on those projects during their respective funding cycles (Sugar, Hifi, JCSS, and supports-color). Most of these libraries came out of the desire to create (and use) strong, foundational, native Clojure libraries that work with various dialects. The general goals across these most of these projects in 2027 will be solidifying public APIs, documentation, and performance tuning. In addition, I plan to provide instructions, skills, and example integrations for developers who would like to leverage these libs with their existing agentic workflows.

**Jus**

[github.com/paintparty/jus](https://github.com/paintparty/jus)

- A TUI app for Clojure dialects.

- Released July 2026

Current Features:

- Instantly scaffold new projects with an interactive wizard- Launch an interactive REPL (20 different dialects)

- Explore community resources.

Planned Features:

- Simple project dashboard to help organize, navigate, and get overviews & summaries of multiple disparate projects on one’s system

- Minimal read-only slack notification client for selected Clojurians Slack channels

Jus is designed for both absolute beginners and advanced experts. Although it is a young project (released in June 2026) it has already reached a fairly mature, polished state. I use it often and find it provides great utility and time savings.

**Fireworks**

[github.com/paintparty/fireworks](https://github.com/paintparty/fireworks)

- Live coding for Clojure dialects, with or without a REPL.

- Works with Clojure, ClojureScript, and Babashka.

- Released March 2024

- Experimental funding from CT in Q3 of 2025

In 2026, Fireworks reached a major milestone with the release of a free and featureful [**Fireworks VSCode Extension**](https://marketplace.visualstudio.com/items?itemName=jcoyle.fireworks). This extension allows VSCode users to quickly spin up scratch projects and experience live, inline evaluations + beautifully formatted terminal output on observed values. I think Fireworks is the most frictionless way for a beginner to experience using Clojure in a popular editor. In 2027, I would like to create a few short explainer videos, and add support for Jank, Jolt, and Squint.

**Lasertag**

[github.com/paintparty/lasertag](https://github.com/paintparty/lasertag)

- A library for categorizing values in Clojure dialects

- Released Nov 2023

- Works with Clojure, ClojureScript, and Babashka, and Jolt.

Lasertag took shape while developing the syntax-colorizing hifi print engine used by Bling and Fireworks. This kind of "loose type system" is essential for any library or subsystem that does linting, syntax coloring, or similar. In 2026, Lasertag’s API and performance story came together. In 2027, I anticipate some very minor updates/maintenance.

**Bling**

[github.com/paintparty/bling](https://github.com/paintparty/bling)

- Rich text formatting in the console. Intuitive hiccup syntax and readymade templates for custom error, warning, and info callouts.

- Works with Clojure, ClojureScript, and Babashka

- Released in August 2024

- Experimental funding from CT in Q1 of 2025

In 2027, I would like to do some minor refactors and performance tuning.

[**Sugar**](https://github.com/paintparty/sugar)

- Flexible ANSI SGR utility for styling text in console environments.

- Released in Nov 2026

Sugar operates at a lower level than Bling. The goal was to go deep and create the a very solid, foundational library in this category (styling text with ANSI SGR tags), with ideas and an implementation approach that would be transferrable to other languages. This is a fairly concise lib, and mostly feature complete. I anticipate doing some very minor tuning and maintenance in 2027.

**Hifi**

- Coming soon (December 2026)

- Hi-fidelity themeable printing for Clojure dialects.

- Works with Clojure, Babashka, ClojureScript, nbb, and Jolt

- Code developed from 2024-present (within Fireworks lib)

Initial release of Hifi is done and waiting for a few additional tests and documentation. This code is 100% extracted from Fireworks; at a certain point it became clear that Fireworks should focus on the tapping/debugging macros, and the rich, color pretty-printing functionality should live in its own lib. In 2027 I would like to do some more work on the theming system and runtime performance.

**supports-color**

[github.com/paintparty/supports-color](https://github.com/paintparty/supports-color)

- Terminal color capability and background theme detection for Clojure dialects.

- Works with Clojure, Babashka, ClojureScript, nbb, and Jolt

supports-color was extracted from Fireworks into a standalone lib with the goal of going deep on this particular problem space and introducing a robust terminal color detection lib to the Clojure ecosystem (one did not exist to my knowledge). This kind of lib exists (often by the same name) in almost every other major programming language. I aimed for an implementation that combines the best of the original chalk/supports-color (JS) env var detection with the OSC 11 background color query features from charmbracelet/color-profile and charmbracelet/lipgloss (Go).

**js-runtime-detection**

[github.com/paintparty/js-runtime-detection](https://github.com/paintparty/js-runtime-detection)

- JavaScript runtime and platform detection for ClojureScript dialects

- Works with ClojureScript, Squint, nbb, Cherry, and Clojurific

- Released Nov 2026

- Single namespace, zero dependencies, easy to vendor into a codebase

**Kushi**

- Interactive docs: [kushi.design](https://kushi.design/)

- Source repo: [github.com/kushidesign/kushi](https://github.com/kushidesign/kushi)

- UI design library/framework for ClojureScript

- Released Jan 2023

- Experimental funding from CT in Q3 of 2024

In 2027, I plan to work on:

- Malli-powered validations, warnings, and feedback system (mostly done)

- Support for web components for the existing Kushi UI component library

- Launch new interactive docs site: Storybook-like + white-label friendly (mostly done)- Enhanced oklch color system (mostly done)

- Enhanced theming system (mostly done)

- Enhanced design token (css variables) system (mostly done)

- Instructions, skills, and example integrations with agentic workflows

[**JCSS**](https://github.com/kushidesign/jcss)

- Coming soon (Dec 2026)

- CSS syntax for Clojure dialects

- Works with Clojure, ClojureScript(Node), Babashka, and Jolt

JCSS offers an intuitive Clojure syntax and produces produces modern (2026), standardized, nested CSS. The lib is focused on simplicity and performance.

**Domo**

[github.com/kushidesign/domo](https://github.com/kushidesign/domo)

- A ClojureScript DOM utility library.

- Works with ClojureScript dialects including Squint

- Released March 2024

Stable alpha. In 2027, I would like to create some additional sample apps (in various ClojureScript dialects), and also experiment with integrations for agentic workflows.

**cssyes**

[github.com/kushidesign/cssyes](https://github.com/kushidesign/cssyes)

- Hi-fidelity printing for CSS in terminal environments.

- Works with Clojure, ClojureScript(Node), Babashka, and Jolt.

- Released Nov 2026

This is a small, focused utility lib, basically done. In 2027, I plan to add a few additional syntax themes.

### Why is this work important to the Clojure community?

These projects that I am currently collaborating with are all fantastic, and deserve more visibility and use. Removing any barriers to entry will encourage more adoption, and result in more users. The more users these projects have, the stronger they become.

This collaborative work also addresses the recent Member Survey theme "Library, Framework & Supply-Chain Health", with members flagging specific maintenance and documentation gaps in the ecosystem. Malli was called out by a member as one of the “amazing libraries that could use better documentation".

Funding this effort would boost the production quality of several key projects in the Clojure ecosystem. Such improvements project confidence and reflect well on the community as a whole. These dynamics matter for sustaining interest in the language and attracting fresh talent. This connects directly to what the CT Member Survey identified as "the biggest challenges facing Clojure developers" (Theme: "Perception and Advocacy").

### Is there anything else you would like us to know?

I'm working fractionally, mostly straight up design these days, so plenty of headspace to do the best work possible on open source projects.

[Back to list](#applicants)

---

## Eric Dallo

**GitHub/Website:** [@ericdallo](https://github.com/ericdallo)

### What do you plan to work on throughout the year?

**clojure-lsp:** I want to add jank support, improving clojure dialects support, starting by segregating db analysis into multiple sources so according to the dialect we could do additional analysis, not only via clj-kondo, also I intend to improve even more performance with modes for different profiles of repos.

**ECA:** ECA exploded in quality, users and features in this year, the idea is to do a stable release and focus on giving more UIs and tools to developers to control multiple agents in clojure.

My focus will be on those 2 projects which are already huge and take lots of time, but new things may appear, especially related to dev tooling.

### Why is this work important to the Clojure community?

ECA is the most used AI harness made in Clojure and it's a really modular and extensive tool, especially now with REPL support to change it while running, there are tons of features and work to be done, especially keeping up with new models and features

clojure-lsp is the main source for editors having knowledge about Clojure used by Calva, lsp-mode and others, also used in CIs for linters and code quality.

### Is there anything else you would like us to know?

thank you for your awesome work!

[Back to list](#applicants)

---

## Dragan Djuric

**GitHub/Website:** <https://dragan.rocks/>

### What do you plan to work on throughout the year?

**Uncomplicate - AI Detector in Clojure**

In 2027 I want to build what doesn't exist yet in the open source world: a fast, transparent, locally-run detector for AI-generated writing - powered by high-performance Clojure! It's not a task for the faint of heart, so dedicated funding makes all the difference. I will use deterministic analysis of LLM internals (raw token probabilities, logits, signal patterns across sentences, etc.) to detect AI content, built on top of my already working high-performance CPU/GPU LLM engine (iLLaManati), and the rest of the battle-tested Uncomplicate stack (ClojureCUDA, Neanderthal, and other high-performance libraries).

My focus in this first phase will be to detect human and AI qualities in a text and provide ways to measure nuances, rather than just labeling something human or AI. This has a vast space of use cases, from easily filtering online AI slop, triaging issues and PRs, to detecting fraud in scientific papers. I already have a place to start in a detection method that does work (based on recently published research by other scientists) and ideas for improvements to push it further and make it work even with mixed or adversarial content (so it's not only an engineering project but genuine scientific research, too). With the help of high-performance Uncomplicate libraries, I plan to provide a practical tool for everyone! Clojurians get special bragging rights: Clojure proves it can enable hard-core, science-based AI engineering on bare-metal, not just wrap external services!

Old AI detectors were not very successful, but there's been huge breakthroughs recently.

For example, Pangram is highly accurate. It's a bummer that it's a black-box commercial service. I'm yet to find anyone that can fool it, so it proves it's possible to detect AI text extremely accurately. But you don't have to trust me; they published peer-reviewed research for their claims too. GPTZero is also accurate, they even offer a [bounty](https://gptzero.me/bounty) for anyone that finds a pre-AI text that tricks it. There's also a [3rd party bounty](https://x.com/max_spero_/status/2127543031503179814) for incorrectly classified human text, still unclaimed and currently at \$4100.

Pangram and GPTZero offer a great AI detection service, with many downsides: closed, non-transparent, limited and expensive. My secret sauce is in switching the perspective and posing the problem and the solution in a novel way that enables more nuanced measurements, interactive REPL forensics, and providing a free, transparent, and deterministic solution. The result is a useful open source tool that can be run locally, in the REPL or outside of it, which keeps privacy and trust, even for confidential or unpublished documents in completely offline environments. Instead of returning a black-box estimate of "78% AI", we will get a detailed fingerprint of the text as Clojure data - token-level signals, relevant metrics, and other estimates. We can inspect and slice these in the Clojure REPL, and see where the text loses the human pulse and slips into a synthetic average. I'm confident that I can create a working prototype, and then pursue a robust tool for everyday use.

Key deliverables:

1\. a functional open-source Clojure library with the baseline detector (mainly engineering);

2\. advanced metrics that improve on it (novel research);

3\. high-performance CPU and GPU implementation of these metrics;

4\. comprehensive benchmarks to demonstrate that it works on real text, including scientific papers;

5\. REPL tools for interactive inspection and UX;

6\. battle-tested improvements of the Uncomplicate stack.

My secondary goal in 2027 is to maintain the Clojure AI, ML, and high-performance

ecosystem of Uncomplicate libraries (Neanderthal and many more), on Nvidia GPUs, Apple Silicon, and traditional PC. I also plan to dedicate time to tutorials and a website for this project.

Important: this project is hand-crafted by a human, I do not use AI as a coding tool. Every line of code is pure Clojure poetry :) This text is also 100% written by me, not by AI.

I call this project Soul Detector. Its home will be at [github.com/uncomplicate/soul-detector](https://github.com/uncomplicate/soul-detector)

Projects directly involved:

[illamanati](https://github.com/uncomplicate/illamanati) - the Clojure LLM engine (CPU and GPU)

[diamond-onnxrt](https://github.com/uncomplicate/diamond-onnxrt) - the Clojure ONNX model runner (CPU and GPU)

[neanderthal](https://github.com/uncomplicate/neanderthal) - the Clojure matrix, vector and linear algebra workhorse (CPU and GPU)

[deep-diamond](https://github.com/uncomplicate/deep-diamond) - Clojure Deep Learning and Neural Networks (CPU and GPU)

[clojurecuda](https://github.com/uncomplicate/clojurecuda) - interactive GPU kernel programming in CUDA powered by Clojure (GPU, what else?)

[clojure-cpp](https://github.com/uncomplicate/clojure-cpp) - Clojure integration with the native world of C/C++

[fluokitten](https://github.com/uncomplicate/fluokitten) - Category Theory and Functional programming goodies in Clojure

### Why is this work important to the Clojure community?

There's a global tsunami of AI-generated content. Regardless of being thrilled or terrified by it, each of us wants to put control back in OUR hands.

This tool will be useful for all Clojurists, no matter whether they are skeptical or enthusiastic toward AI. We are overwhelmed with content of questionable source and quality, and we want to know whose voice we give our limited time to. Skeptics get a practical way to block AI slop in issues, PRs, feeds, articles, or blogs. Clojure programmers spot and handle AI-bloated PRs before wasting their afternoon. Enthusiasts get fine-grained information about authorship, AI-assistance, stylistic nuances, and overall level of humanness in a text, rather than a binary label. Instead of taking sides, I'll build a tool that stays neutral and gives objective measurements of what's in the text. This gives everyone actionable information without preaching, which enables ethical use, while protecting from unethical use of AI.

AI-generated content detection is currently a use case that is very relevant not only for the Clojure community, but also for the general population. In addition to the tool and library that helps us control AI, this will be a huge publicity opportunity for Clojure. Good results will certainly be noticed in the tech community, and increase Clojure's relevance by showing that it can throw punches in the real-world high-performance AI engines arena, beyond just calling the OpenAI API. Clojure will deliver something that even Python lacks for free!

This project will battle-test Uncomplicate libraries and make them even tighter. Uncomplicate is a de facto Clojure high-performance, ML, and AI stack, and it requires constant care. It grew to quite a few libraries: Diamond ONNX Runtime, iLLaManati, Neanderthal, Deep Diamond, ClojureCUDA, ClojureCPP, Apple Presets, ClojureCL, Fluokitten, Bayadera, Clojure Sound, and Commons. Some of these are quite big - just Neanderthal is 28,000 lines of highly-condensed, aggressively macroized, and reusable code - but very tiny and concise compared to equivalents in Python. They served the Clojure community for more than a decade, and will continue for decades to come. You stay in Clojure, and use REPL for Nvidia GPUs, Apple Silicon, or bare-metal PC - no Python rewrite needed!

The Clojure community gets:

1\. a practical tool for REPL-first inspection and detection of AI-generated content;

2\. an open source library to build upon for content filtering, moderation, or user-facing solutions;

3\. serious publicity for Clojure in the wider tech world by delivering an open-source remedy for the pain that everyone has;

4\. continued maintenance and development of the Clojure platform for deep learning, neural networks, GPU programming, high-performance numerical work.

### Is there anything else you would like us to know?

CT have already funded my projects several times, and I am very grateful for that! Thank you so much!

[Back to list](#applicants)

---

## Christophe Grand and Baptiste Dupuch

**GitHub/Website:** <https://github.com/cgrand> <span class="mark"></span><https://github.com/tensegritics>

### What do you plan to work on throughout the year?

[ClojureDart](https://clojuredart.org)

First, docs, docs and docs.

We’ve heard the same thing from quite a few users. They can get an app working quickly but miss out on useful or advanced features for months. Sometimes they’ve seen a feature in the cheatsheet or in a docstring, but they’re missing the context to understand what it does and when to use it.

Too often, that knowledge only exists as Slack lore. We should write it down.

We also have a cookbook with recipes ported from Dart’s own cookbook and original recipes from us and other contributors. We need to update them (some vintage code in there) and make their coding style and project layout more consistent. An automatically generated table of contents would be useful too.

We also want to finally have a browsable HTML API reference generated from docstrings. We’ll see what it takes to get cljdoc to handle .cljd namespaces, or use another generator if it fits better. Ideally linking to Cookbook recipes where it helps.

We’d also like to bring some of ClojureDart’s map work back to Clojure on the JVM. Rich Hickey asked for it one year ago but we didn't secure enough time for it. We have map implementations in ClojureDart that support faster merge and join operations. We’ll port the implementation to Java, run generative tests, and benchmark it against the current implementations. The goal being is to create a contribution we can submit upstream.

**Then there are two things in the compiler we’d like to get to the bottom of.**

**Expression lifting.** Clojure thinks in expressions. Dart sometimes wants statements. So we have to lift some expressions into assignments. This lifting concern is smeared across the whole first pass of the compiler (it has two passes: emit and write). Taking a leaf out of LuaJIT’s book, we want to flip the second pass so that it happens backwards. That would fix two awkward designs: the aforementioned pervasive lifting and the context (locus) we thread throughout the current write phase.

As a bonus this will give us some liveness and linearity analysis for free that could prove useful (eg local clearings or event automatic transient rewrites).

**Protocol dispatch.** Today, we test for a direct interface implementation and otherwise resolve an extension dynamically. We’d like to try something in the spirit of a polymorphic inline cache. Code often calls several methods from the same protocol on the same receiver, so we want to see whether those calls can share a resolved protocol implementation. We’ll benchmark it under Dart AOT before deciding what to keep.

The same mechanism could also apply to keyword lookups and multimethod dispatch.

We’ll run the regression suite and try the compiler changes on existing apps. We’ll also keep doing the regular maintenance that comes with targeting Dart and Flutter, including compatibility fixes and interop work.

### Why is this work important to the Clojure community?

ClojureDart gives Clojure developers a way to build mobile, desktop, and web apps with Flutter while keeping the language and the interactive workflow they already know.

We’ve seen people with no mobile development experience ship an app with it (including us!). We’d like their next step to be easier, too. If you run into a problem someone in the community has already solved, you should be able to find the answer, run the example, and get back to your app.

The map work gives something back to the JVM side of the community. A technique we developed for ClojureDart could make operations Clojure users already rely on faster without requiring changes to their code.

### Is there anything else you would like us to know?

[Back to list](#applicants)

---

## Bastien Guerry

**GitHub/Website:** <https://github.com/bzg>

### What do you plan to work on throughout the year?

My plans include working on Clojure tools for Org mode, a Clojure app for tracking bugs, patches and requests on mailing lists (BONE), and various other tools.

**1. Org mode for Clojure**

- [organ](https://github.com/bzg/organ): a library that parses Org mode text into an AST as plain EDN data.

- [hop](https://github.com/bzg/hop): a command-line tool built on organ that renders Org files to Markdown, HTML, Org, JSON, EDN, YAML and iCalendar.

- [orgy](https://github.com/bzg/orgy): a static site and blog generator for Org files, running on Babashka.

Plan for 2027:

- bring organ to a stable 1.0 API, with a documented AST;

- build a conformance test suite against Org mode's own syntax specs;

- make sure organ runs on the JVM, Babashka and, if useful, ClojureScript;

- document how to use organ as a library (docs, examples, a guide);

- keep hop and orgy as reference consumers of the lib and extend them.

**2. Email-driven collaboration tools**

- [BONE](https://github.com/bzg/bone): an email-driven report tracker, the one used for 4 years on [tracker.orgmode.org](https://tracker.orgmode.org). It reads mailing lists and Maildirs, turns bug reports, patches and requests into a queryable database, and exposes them as HTML, JSON, Org and RSS.

- [mailseq](https://github.com/bzg/mailseq): a Clojure lib for fetching and parsing emails from IMAP servers and Maildir directories.

- [gnaw](https://github.com/bzg/gnaw): a Babashka CLI tool to browse BONE reports.

- [gnaw.el](https://github.com/bzg/gnaw.el): an Emacs companion to BONE, similar to gnaw.

- [forge2mail](https://github.com/bzg/forge2mail): a Babashka script that projects GitHub and Forgejo issues, PRs and comments into Maildirs as plain email.

Plan for 2027:

- make BONE easy to deploy for other mailing-list-based projects;

- extract more parts as small libraries (e.g. the handling of email threading, patch detection/extraction);

- extend forge2mail to more forges (e.g. GitLab, SourceHut);

- write a manual for maintainers who want to adopt the workflow.

**3. Keep maintaining smaller libraries and tools**

I will maintain these other tools:

- [github.com/bzg/swhid-clj](https://github.com/bzg/swhid-clj)

- [github.com/bzg/subscribe](https://github.com/bzg/subscribe)

- [github.com/bzg/topics](https://github.com/bzg/topics)

- [github.com/bzg/trees](https://github.com/bzg/trees)

And continue to maintain the Datalevin pod on [github.com/babashka/pod-registry](https://github.com/babashka/pod-registry/).

### Why is this work important to the Clojure community?

Many Clojure developers live in Emacs and keep notes, documentation, literate programs and blogs in Org.

organ gives Org documents to Clojure programs as plain EDN. It aims at fidelity with Org's syntax and is faster than the existing Clojure Org parsers. It works from Babashka, so it fits scripts and static sites.

hop aims to become the "jq" of Org files: a versatile tool for common tasks when working with Org files from the CLI.

orgy is already used by some Org users and aims to become the de facto static blog engine for people who love both Org and the speed of Babashka tools.

With AI, some developers feel overwhelmed by PRs and try hard to focus on good communication: a mailing list helps. But email-based development is challenging when it comes to tracking bug reports and feature requests and managing patches. BONE is the Clojure application serving [tracker.orgmode.org](https://tracker.orgmode.org). It helps turn a mailing list into a bug/patch tracking system, without the burden of an additional "issue" database.

forge2mail converts issues and PRs into emails and patches that BONE can track. gnaw is a Babashka CLI to browse BONE reports.

About me: I have been a Free Software contributor for 25 years and the Org maintainer for 14 years. I have been writing Clojure since 2012. I launched the Open Source Program Office of the French Government.

### Is there anything else you would like us to know?

I've been supporting Clojure Together since its inception, congrats for the great work!

[Back to list](#applicants)

---

## Shantanu Kumar

**GitHub/Website:** <https://github.com/kumarshantanu>

### What do you plan to work on throughout the year?

I want to work on ongoing enhancements to [PluMCP](https://github.com/plumce/plumcp) with respect to the evolving Model Context Protocol (MCP) standard spec, and adjoining libraries for Agentic AI development in Clojure. PluMCP has been in active development and is currently used in production. Currently, I am working on dual-era support to accommodate breaking changes in the latest MCP protocol 2026-07-28 spec.

### Why is this work important to the Clojure community?

Agentic AI commands a strong momentum in software engineering today and MCP is a fast-evolving bridge to connect AI agents with business process and data. Clojure ecosystem needs first class, data oriented, idiomatic support system to readily uptake MCP and other Agentic AI integration.

### Is there anything else you would like us to know?

PluMCP has already received 2026 Q2 sponsorship from ClojuristsTogether. Due to the fast evolving MCP spec and Agentic AI landscape significant work is required in addition to my previous work.

[Back to list](#applicants)

---

## Casey Link

**GitHub/Website:** <https://casey.link>

### What do you plan to work on throughout the year?

I maintain three related projects:

1\. Clave, a pure Clojure implementation of the ACME client protocol for obtaining and renewing certificates from providers like Let's Encrypt

2\. Protocol53 an API and small (hopefully larger) ecosystem for managing DNS records. Clave uses it for DNS cert validation

3\. Busker, a ring web server built on h2o, fastly's native http server. It provides modern features like automatic HTTPS (via Clave) and http3 out of the box

**This year I have the following goals:**

Clave improvements: Renewal windows are shortening and Clave needs more testing in this area. I also need to implement the new DNS-PERSIST-01 challenge, a new extension to the ACME RFC.

For both Busker and Clave I need to do the work to ensure the post-quantum cryptography transition goes smooth. This includes shipping ML-DSA account keys for Clave, and add support for obtaining and renewing post-quantum certificates.

(draft-ietf-acme-profiles-03, draft-ietf-plants-merkle-tree-certs-09)

For protocol53 I will add support for common cloud providers, AWS Route53, Hetzer, and GCP.

For Busker I have so many plans, but realistically within the funding scope, I will keep Busker patched and up to date with upstream h2o and Boring SSL. This alone takes several hours every month.

On my blog I will write an update every Quarter regardless of I get the funding. And with the funding I will also produce written tutorials demonstrating how simple it can be to deploy your Clojure application with minimal moving parts on a simple Linux server without sacrificing production readiness. Anders Murphy has used several of my techniques and published about them with great success.

AI statement: I do not use LLMs for writing (exception: some docstrings and docs). I use LLMs for writing some, but not all of my code. I take full responsibility for everything I put into this world with my name on it.

Links:

Blog: [casey.link](https://casey.link)

Clave: [docs.outskirtslabs.com/ol.clave/next](https://docs.outskirtslabs.com/ol.clave/next/)

Protocol53: [docs.outskirtslabs.com/ol.protocol53/next](https://docs.outskirtslabs.com/ol.protocol53/next/)

Busker: [docs.outskirtslabs.com/ol.busker/next](https://docs.outskirtslabs.com/ol.busker/next)

### Why is this work important to the Clojure community?

The java web stack everyone in Clojure uses is built for the enterprise. It's slow to adopt new http features. It focuses on enterprise features that assume load balancers and tls termination. It assumes that you have an "ops team"

For many in the Clojure community that's not the case. It should be possible to deploy Clojure applications with just a vanilla Linux VM and an uberjar, while getting important features like http/2, http/3 and automatic HTTPs.

I want to open the Clojure to community to entrepreneurs, smaller orgs, and folks building on their own.

We value simplicity, but often accept unnecessary complexity in operations. There is another way!

### Is there anything else you would like us to know?

[Back to list](#applicants)

---

## Matt Parrett

**GitHub/Website:** <https://github.com/mparrett>

### What do you plan to work on throughout the year?

[let-go-wasmgc](https://github.com/mparrett/let-go-wasmgc), a compiler that turns let-go programs into small WebAssembly modules that run directly in the browser. let-go is a Clojure dialect written in Go, created and maintained by Marcin [Gasperowicz](https://github.com/nooga/let-go).

My initial interest in let-go was wanting to run it in the browser on lower-powered devices, which meant making it much lighter. My first step was adding TinyGo support to let-go for smaller WebAssembly and native builds, and I've since contributed hundreds of PRs to the project. My let-go-wasmgc grew out of that work: compiling straight to WebAssembly's built-in garbage collection was the natural next step toward small, fast browser builds.

It already runs a fair amount in the browser: a REPL, an Emacs-style editor, a roguelike game, and even the compiler itself. Each one is a small download, a fraction of the size of the standard let-go WebAssembly build. Everything is checked against regular let-go, and today it passes 184 of 241 files in jank's shared Clojure test suite.

This year I want to make the browser target something people can rely on for real programs beyond demos. Aiming for roughly one goal per two-month report:

1\. Close the biggest compatibility gaps the test suite shows, starting with numbers (big integers, ratios, decimals).

2\. Work toward running in Firefox and Safari, not just Chrome and Edge.

3\. Write a clear, reproducible guide from "hello world" to a full app, plus a starter template.

4\. Continue sending fixes upstream to let-go wherever they fit.

5\. Publish honest benchmarks: compile time and speed compared with native let-go and other dialects.

6\. Clean things up and cut a stable release.

### Why is this work important to the Clojure community?

It's another way to get Clojure-style code into the browser, as small standalone files with no virtual machine bundled inside, light enough for modest hardware. Every change is tested against regular let-go and measured with a test suite other Clojure implementations share. That makes it easy to see what works today, and easy for new contributors to reproduce a bug and help fix it. It's a great study in compatibility engineering, too, for current and future Clojure dialects!

### Is there anything else you would like us to know?

The project is a collaboration. Norman Nunley works with me on it and maintains a second target that compiles the same programs to native code through LLVM, and we both contribute to let-go itself, sending fixes upstream whenever they belong there. None of it would be possible without Marcin's let-go project and his support.

You can try the demos in Chrome or Edge at [matt.parrett.us/let-go-wasmgc](https://matt.parrett.us/let-go-wasmgc/) (the REPL, the editor, the game, and the compiler compiling your code in the page).

[Back to list](#applicants)

---

## Adrian Smith

**GitHub/Website:** <https://github.com/phronmophobic/easel>

### What do you plan to work on throughout the year?

[Easel](https://github.com/phronmophobic/easel)

I will be working on Easel, a free, open-source IDE written in Clojure. I'm already using Easel as my IDE, but it hasn't quite been ready for others to try. The work this year will focus on making Easel an excellent IDE for anyone developing software in Clojure.

**Roadmap**

Easel will enter public alpha at the beginning of 2027. For productivity tools, most users only use 20% of the features. Unfortunately, almost every developer uses a unique 20% of features. Until now, I have been working on the 20% of features required for me to be productive. The public alpha will focus on and prioritize the 20% of features that alpha users need to get things done.

After removing the initial barriers for alpha users, I plan to work with users to develop tools, guidelines, and documentation to ease extensibility. Clojure already has a toolbox for creating flexible, extensible programs, but there are still some open questions about what that might look like for Easel.

Once Easel becomes productive and extensible for alpha users, development will move onto integrating and improving developer tools like profiling, debugging, testing, linting, and data visualization.

### Why is this work important to the Clojure community?

The results of the most recent Clojurists Together survey showed that developer experience tools are a top priority. Some other priorities mentioned were error messages, IDE support, debuggers, tooling, and profilers. The IDE naturally finds itself at the center of improving developer experience.

As an IDE, Easel offers a unique approach:

- Clojure is the language for implementation and extension

- The UI library is written from scratch, in pure clojure, with strong support for REPL driven development

- Rather than target the lowest common denominator of languages or IDE capabilities, all tools are designed specifically to leverage the strengths of Clojure running on the JVM

- Live, interactive development is pervasive and strongly supported

- Free and open source

Simply put, Easel is written in Clojure for Clojure developers. I don't know about you, but I am much more likely to improve my tools when I can use my preferred libraries in my favorite programming language.

**Exploring, Explaining and Understanding**

A common misconception in software development that has become even more common is the idea that building software is just about producing code. However, this provides a claustrophobically narrow view of what it means to leverage a computer to solve problems. Developing software is more than just generating code. It requires modeling, debugging, prototyping, visualizing, inspecting, and learning. One of the surprises of working in Easel is that having a dynamic, interactive environment is really helpful for exploring, explaining, and understanding ideas. As long as people continue to work with other people, teams will need shared tools and understanding.

**Error Messages**

Error messages have long been a pain point for Clojure development. Many have blamed the language for the verbose and less than helpful stacktraces that are dumped when an error occurs. However, the information that is displayed on exception isn't dictated by the language, but by the tool. Since the IDE provides the user interface, the IDE can choose how to offer the most relevant and helpful info for diagnosing and fixing errors that occur during development. Easel aims to build on approaches like Sean Corfield's rephrase to make error messages in Clojure as joyful as the rest of the language.

**Compared with Popular IDEs**

Popular IDEs are becoming increasingly myopic. Many popular IDEs have been reduced to a code editor, a project navigator, and a console. Some IDEs have gone further and removed everything except for a chat window. Easel takes a more holistic approach. To be most productive, developers should have access to a wide variety of tools that can share data and work together. Additionally, these tools should be built for the benefit of the user, not some third party.

**Compared with Emacs**

Emacs is great. Conceptually, Emacs gets a lot of things right that many modern IDEs misunderstand. However, the problem for Emacs is that its technical foundation is outdated. The mission of Easel is to build a next generation lisp IDE on a modern foundation. Replacing elisp with Clojure on the JVM provides access to multi-threading, a world class garbage collector, and a large ecosystem of libraries. Additionally, Easel has support for 2d and 3d graphics and is not limited to terminal graphics.

### Is there anything else you would like us to know?

[Back to list](#applicants)

---

## Johnny Stevenson

**GitHub/Website:** <https://practical.li/> and <https://github.com/practicalli>

### What do you plan to work on throughout the year?

Practicalli Clojure Development With AI: [practical.li/clojure-ai](https://practical.li/clojure-ai/)

A practical guide to being productive with the support of 'AI' Services and related tools, helping anyone navigate the complexity (agony) of choices to create workflows that work for them.

Identifying where 'AI' can add the most value, as well as being cautious not to take away the motivation and creativity of software engineering teams.

Starting from the basics of using web-based and terminal prompts, gradually integrating services that proven their value into the development workflow.

Free 'AI' services will be used to remove the barrier to entry for all. Commercial services will only be used if the 'why' and 'where' a financial investment will return a greater value.

Concrete example of where 'AI' is an obvious win (e.g. software archaeology, maintenance, etc.) and where it can be detrimental to the human engineering team (striping away creativity and hammock time). Positioning the use of 'AI' is fundamental to applying it effectively.

The deep technical details of using 'AI' will be balanced with environmental and ethical dimensions.

Understanding the energy and environmental sustainability plans companies behind a service have adopted and care about ensures your choice has a positive impact. Is a company or its partners actively degrading the human environment (power, land, water, etc.) or contributing in a positive manner.

Understanding how to ensure the use of 'AI' ethically, avoiding breach of copyright and software licenses.

### Why is this work important to the Clojure community?

Increasing Adoption of Clojure. 'AI' is everywhere and having a good 'AI Story' removes barriers for those adopting Clojure and those wanting to introduce Clojure to their team or organisation

### Is there anything else you would like us to know?

[Back to list](#applicants)

---

## Nicholas van de Walle

**GitHub/Website:** <https://github.com/playplisp/plisp> and <https://playplisp.com>

### What do you plan to work on throughout the year?

p'lisp: a Clojure dialect in Rust that starts instantly and runs where the JVM and JavaScript don't fit.

Source: [github.com/playplisp/plisp](https://github.com/playplisp/plisp) (MIT OR Apache-2.0). Try it: [playplisp.com/try](https://playplisp.com/try)

The runtime works. What it lacks is users. This year is about making it easy to pick up and keep using.

**Where it runs today:**

- Desktop: the plisp command starts in 2.2 ms with 7.0 MB peak memory.

- Game engines: plugins for Godot, Unity and Unreal with live reload, plus an npm package for the browser.

- Boards: an ESP32-S3 with nREPL over USB and over signed Wi-Fi, a Coral Dev Board, Raspberry Pis down to the ARMv6 Zero W. The no_std core moved onto the ESP32 with very few changes.

- The browser workbench sends code to a board over WebUSB from Chrome on Windows, Mac, Linux, and Android.

- The edge: Ring-style handlers on Cloudflare Workers. playplisp.com/teapot is served by p'lisp.

**The plan, one block per report:**

1\. Months 1-2, Clojure fit. Close the gaps Clojure users hit first. Run the shared clojure-test-suite and publish the score next to our Babashka and JVM comparison.

2\. Months 3-4, the first ten minutes. A guided first lesson in the browser, plain errors with a next step, and a getting-started page per target.

3\. Months 5-6, engine plugins to 1.0. Stable APIs, tested on Windows, macOS and Linux, two example games each.

4\. Months 7-8, the edge. A plisp.ring starter for Cloudflare Workers and AWS Lambda, from template to deployed handler in one command.

5\. Months 9-10, boards. Plug-and-play setup on every OS, a page per board, and a porting guide.

6\. Months 11-12, editors. nREPL conformance tests for CIDER, Calva and Conjure, and a clj-kondo config.

Each report gives the numbers: test-suite score, functions supported, plugin installs, and what users asked for.

### Why is this work important to the Clojure community?

There are places where people would like to write Clojure but can't: inside game engines, on microcontrollers, and in edge functions with a few milliseconds of CPU. JVM Clojure takes 352 ms to start, and Babashka takes 11.4 ms. p'lisp takes 2.2 ms. Babashka, ClojureScript and jank (which this fund backs) cover desktops, servers and the web. p'lisp covers these smaller places.

It also brings in new people. A game modder, a maker or a student can meet Clojure inside a tool they already use. Their code moves to Babashka and Clojure when they grow, because Babashka is the reference that p'lisp's tests check against.

The funding goes to the parts that turn curious visitors into users: docs, a first lesson, installable plugins, starters and editor support.

### Is there anything else you would like us to know?

p'lisp went public with a soft-launch on r/Clojure on December 3, 2026: about 3.800 views and 27 upvotes. People find it interesting, and now it needs users. That is why the plan leads with docs and onboarding rather than more features.

Five minutes of looking:

- [playplisp.com/try](https://playplisp.com/try) runs a platformer you change from the REPL while you play.

- [playplisp.com/engines](https://playplisp.com/engines) has the Godot, Unity and Unreal plugins.

- docs/DIVERGENCES.md in the repo lists every difference from Clojure, with the reason for each.

[Back to list](#applicants)

---

## Jeaye Wilkerson

**GitHub/Website:** <https://github.com/jeaye>

### What do you plan to work on throughout the year?

**I will be working full-time on jank.** [github.com/jank-lang/jank](https://github.com/jank-lang/jank)

We'll start off 2027 with jank's beta release. From there, I'll fill in the remaining parity gaps of protocols and records. I'll also spend a good deal of time on both run-time and compile-time performance, including the addition of new compiler IR optimizations, improved code generation, escape analysis, etc. I will also investigate how jank can support registering interop shims such that Clojure JVM libraries can be used without porting. Parity, usability, performance, and accessibility will be the top focuses.

In 2027, the Clojure core team is expected to ship a new version of Clojure CLI which will address the existing usability concerns and unlock a rich UX for jank users. When this happens, we will port our existing Leiningen-based tooling to Clojure CLI. The new Clojure CLI workflow will be the blessed approach in all documentation, bringing jank closer to where most Clojure users are right now.

I will continue to work with the Clang/LLVM devs to get issues reported and fixed upstream. So far, every change jank has needed, which is a couple of dozen, has been upstreamed as of LLVM 23. We have more planned work for 2027 which will enable better jank usability on Windows, improve compile-time performance, and improve thread-safety for various LLVM JIT runtime APIs, all of which will target upstream LLVM.

I will also continue to lead the clojure-test-suite initiative, which provides thorough unit test coverage for all core Clojure functions and is currently serving (at least) Clojure JVM, Clojure CLR, ClojureScript, Babashka, Basilisp, Phel, Clojerl, and jank.

In 2026, I was mentoring four different open source contributors, who were learning to be compiler hackers, but I'm down to one now and I aim to build that back up during 2027. I'm specifically looking to add a Clojure lady to the gang, and I have been doing outreach for this, but I will be accepting all viable mentees.

Additionally, I will continue streaming on Twitch regularly, to raise Clojure awareness. I am one of only two Clojure Twitch streamers (the other is Janet Carr). I will use that time to either develop jank itself or to use jank to develop Clojure software.

Overall, my goal for EOY 2027 is production readiness for jank.

### Why is this work important to the Clojure community?

jank is now recognized and endorsed by Rich Hickey as \*the\* native Clojure dialect. With the native build system we added in 2026, jank now offers an incredibly seamless way of working with both C and C++ libraries, including local compilation from source.

Clojurians have demonstrated their desire for native executables with their use of GraalVM. Compared to Graal, jank already offers nREPL support, better performance, much better native interop, smaller binaries, less memory usage, and faster compilation times.

Furthermore, jank is positioned to bring in droves of new Clojure developers from the native world. We just need to make it happen.

### Is there anything else you would like us to know?

\<3

[Back to list](#applicants)

---

## Oleksandr Yakushev

**GitHub/Website:** [github.com/alexander-yakushev](https://github.com/alexander-yakushev)

### What do you plan to work on throughout the year?

This year I want to work on the following projects under [Clojure Goes Fast](https://github.com/clojure-goes-fast) umbrella and reach these outcomes:

**[clj-async-profiler](https://github.com/clojure-goes-fast/clj-async-profiler) (embedded high-precision profiler)**

- Fully transition to Java native profile format (JFR) which supports profiling for several events at once (e.g., CPU and memory).

- Wrap up the release of clj-async-profiler 2.0.0 that enables viewing the profiles on time axis.

- Implement dynamic time bucket clustering based on the duration of the profile.

- Reduce the file sizes of new time-based heatgraphs and improve their rendering speed and responsiveness.

- Add support for mixed CPU/memory profiles to clj-async-profiler's HTML renderer and allow switching between them.

- Add the converter between JFR and clj-async-profiler dense profiles, allowing to upload Java Flight Recorder profiles directly to Flamebin.

**Flamebin (pastebin-like storage for flamegraphs)**

- Add support for time-based heatgraphs from clj-async-profiler 2.0.0.

- Implement annotation tool for highlighting parts of the flamegraph that needs attention or comment.

- Improve UX of editing and saving flamegraph configuration.

**[clj-java-decompiler](https://github.com/clojure-goes-fast/clj-java-decompiler) (embedded Clojure-to-Java decompiler)**

- clj-java-decompiler: add support for alternative decompiler backends (e.g. Fernflower) and make the decompilers pluggable and auto-discoverable via dependencies.

**Clojure-goes-fast best practices library**

Over the years, I've accumulated a set of improvements to clojure.core functions that are now spread across different projects I developed and maintained. I plan to release it as a separate artifact (a library or an embeddable namespace) for others to be able to use these improved functions a la carte.

**Besides this, I contribute to contribute to CIDER and nREPL ecosystem, and particularly want to do the following:**

- Adopt and modernize refactor-nrepl - a widely used part of CIDER that doesn't receive proper support right now.

- Enhance CIDER inspector, improve feature discoverability.

- Integrate clj-memory-meter into CIDER inspector.

### Why is this work important to the Clojure community?

Being able to write high-performant Clojure code expands Clojure's reach as the production-ready day-to-day tool.

Having both the necessary tools and the knowledge how to use them and how programs work gives people the ability to use Clojure and save the oceans from boiling.

The more people rely on AI-written code that often checks the performance side last, the more important the performance measurement tools will become for both humans and agents.

### Is there anything else you would like us to know?

[Back to list](#applicants)
