---
title: "Clojurists Together 2027 Annual Funding Announcement"
date: 2026-12-22T14:00:00+12:00
author: Kathy Davis
summary: "Clojurists Together is funding 4 developers $1.4k/month for 12 months"
draft: True


---

The votes are in!! Clojurists Together members have voted to to fund 4 developers $1,400 USD/month for 12 months ($67,200 USD total!).  
We're pleased to announce the following developers who will be funded:  

[Bozhidar Batsov](#bozhidar-batsov)   
[Michiel Borkent](#michiel-borkent)   
[Eric Dallo](#eric-dallo)   
[Jeaye Wilkerson](#jeaye-wilkerson)    
  
We are very excited to see what these developers will do over the next year. They will share updates of what they've been working on, 
and we'll post and email them as part of  our regular updates. You'll find summaries below of what each of these developers plan to work on 
(although they are just a starting points and they're free to change their plans as they see fit). If you want more detail, you can refer 
back to the proposals submitted on our [website](https://www.clojuriststogether.org/news/vote-on-2027-annual-funding/). 

Thanks to the all of you - the Members -  who took the time to review the applications and make the difficult decision to 
select just 4 from many excellent proposals. Congratulations are in order to Bozhidar, Michiel, Eric, and Jeaye! 
For everyone else who submitted their projects, there will be more grant opportunities in 2027 - so stay tuned.  



### Bozhidar Batsov  
https://github.com/bbatsov <br>  

I plan to continue my ongoing work on **nREPL, CIDER,** and their (growing) ecosystem of
projects. Some of the highlights will be:  
- finalizing the nREPL protocol spec and ensuring that all popular nREPL implementations
adhere to it  
- continue related work on proof (the official nREPL compatibility suite that I’ve developed
recently, with the support of Clojurists Together)  
- continue my work on neorepl (CIDER in a terminal REPL) - I see this project as a spiritual
replacement to the now defunct reply project and an important way to showcase the power of
CIDER and nREPL in an editor/IDE agnostic way  
- finish the migration of essential functionality from refactor-nrepl and clj-refactor.el to CIDER  
- improve essential CIDER features like the debugger, the test runner, the inspector, etc and
work towards the next big milestone (CIDER 3.0)  
- improve the ClojureScript experience in CIDER (and more broadly - the nREPL support for
ClojureScript and other Clojure implementations)  
- continue to refine and improve the core nREPL functionality  
- improve some of our more niche projects like drawbridge (nREPL transport over HTTP),
sayid, etc.  
- improve the documentation of all the essential projects in the ecosystem  <br?

**Why is this work important to the Clojure community?**  
Almost all Clojure development tools rely on nREPL internally, and many of them also leverage additional libraries like cider-nrepl, orchard, etc, that were originally developed for CIDER.   CIDER is still one of the most popular development environments for Clojure, and it's widely emulated by environments for other editors and IDEs. I see their continued maintenance and evolution as key to the long-term improvement of development tooling/experience for Clojure developers. <br>  

  
---

### Michiel Borkent  
https://github.com/borkdude  <br>

My main projects are clj-kondo, babashka / SCI, and squint/cherry.
Links:
- https://github.com/babashka/babashka
- https://github.com/clj-kondo/clj-kondo
- https://github.com/babashka/sci
- https://github.com/squint-cljs/squint
- https://github.com/squint-cljs/cherry
Here are the main items I want to focus on in 2027:

#### Babashka
- Improve delivery mechanism for pods and increase scope for FFI shared libraries
- Remaining work on babashka tasks (e.g. colored output for parallel tasks)
- Include (parts of) [bbin](https://github.com/babashka/bbin) (package manager for bb
scripts/projects) in bb itself
- Better support for self-contained binaries
- Compatibility with more Clojure libraries
- More libraries that use [babashka.ffi](https://github.com/babashka/ffi)
- SCI: make babashka scripts both load and run faster
- Babashka upgrade command (to upgrade babashka itself when not installed via package
manager)
- Performance and bugfixes

#### Clj-kondo
- Better support for setting the expected dialects in a .cljc file
- Better support for Clojure dialects, starting with ClojureDart and Jank
- Project configuration (rather than doing everything via command line arguments)
- Incremental analysis (not re-linting everything when switching branches or in case of minor
edits)
- More code metric / cyclomatic complexity related linters
- Run exported config/hooks directly from a classpath (depends on the previous point)
- Improvements to the type system
- Configurable linter messages
- Performance and bugfixes

#### Misc
- Squint: support for running HoneySQL
- Scittle2: [Scittle](https://github.com/babashka/scittle) but based on squint or cherry
- Clojure CLI: attend meetings of the Clojure CLI working group and provide feedback
- Overall: performance improvements and bugfixes of all my projects
Apart from these long-term goals, there are plenty of maintenance-type issues to work on.
Babashka consists of several libraries like SCI, fs, process, cli, deps.clj, http-client and
edamame that benefit not only babashka, but also the wider Clojure ecosystem. These
libraries all need some love from time to time.

**Why is this work important to the Clojure community?**  
Clj-kondo and babashka are used by a large portion of the community and available in
popular editors like Calva and Cursive. I think it's fair to say they are established projects and
lots of people rely on them from day to day. In the State of Clojure 2025 survey, 3 out of 5 respondents said they use babashka, ahead of ClojureScript for the second year in a row. Rich Hickey considers babashka an official Clojure dialect, alongside ClojureScript, ClojureCLR, ClojureDart and Jank. Babashka, clj-kondo and squint have 4.6k, 1.9k and 938 stars on GitHub respectively. The babashka and clj-kondo channels on Clojurians Slack have over 2000 and 1100 users.

Babashka consists of several libraries like SCI, fs, process, cli, deps.clj, http-client and edamame that benefit not only babashka, but also the wider Clojure ecosystem. Work on my projects also flows back upstream: in 2026 I contributed async/await support to ClojureScript, which benefits all ClojureScript users. <br>   

---

### Eric Dallo  
https://github.com/ericdallo  <br>

**clojure-lsp:** I want to add jank support, improving clojure dialects support, starting by segregating db analysis into multiple sources so according to the dialect we could do additional analysis, not only via clj-kondo, also I intend to improve even more performance with modes for different profiles of repos.

**ECA:** ECA exploded in quality, users and features in this year, the idea is to do a stable release and focus on giving more UIs and tools to developers to control multiple agents in clojure.

My focus will be on those 2 projects which are already huge and take lots of time, but new things may appear, especially related to dev tooling.
Why is this work important to the Clojure community?
ECA is the most used AI harness made in Clojure and it's a really modular and extensive tool, especially now with REPL support to change it while running, there are tons of features and work to be done, especially keeping up with new models and features

clojure-lsp is the main source for editors having knowledge about Clojure used by Calva, lsp-mode and others, also used in CIs for linters and code quality.


**Why is this work important to the Clojure community?**  
ECA is the most used AI harness made in Clojure and it's a really modular and extensive tool, especially now with REPL support to change it while running, there are tons of features and work to be done, especially keeping up with new models and features.    

clojure-lsp is the main source for editors having knowledge about Clojure used by Calva, lsp-mode and others, also used in CIs for linters and code quality. <br>  
  
---

### Jeaye Wilkerson    
https://github.com/jeaye  <br>

I will be working full-time on **[ClojureNative.](https://github.com/clojurenative/clojurenative)**
We'll start off 2027 with ClojureNative's beta release. From there, I'll fill in the remaining parity
gaps of protocols and records. I'll also spend a good deal of time on both run-time and
compile-time performance, including the addition of new compiler IR optimizations, improved
code generation, escape analysis, etc. I will also investigate how cljn can support registering
interop shims such that Clojure JVM libraries can be used without porting. Parity, usability,
performance, and accessibility will be the top focuses.

In 2027, the Clojure core team is expected to ship a new version of Clojure CLI which will
address the existing usability concerns and unlock a rich UX for cljn users. When this
happens, we will port our existing Leiningen-based tooling to Clojure CLI. The new Clojure
CLI workflow will be the blessed approach in all documentation, bringing cljn closer to where
most Clojure users are right now.

I will continue to work with the Clang/LLVM devs to get issues reported and fixed upstream.
So far, every change cljn has needed, which is a couple of dozen, has been upstreamed as of
LLVM 23. We have more planned work for 2027 which will enable better cljn usability on
Windows, improve compile-time performance, and improve thread-safety for various LLVM
JIT runtime APIs, all of which will target upstream LLVM.

I will also continue to lead the clojure-test-suite initiative, which provides thorough unit test
coverage for all core Clojure functions and is currently serving (at least) Clojure JVM, Clojure
CLR, ClojureScript, Babashka, Basilisp, Phel, Clojerl, and cljn.

In 2026, I was mentoring four different open source contributors, who were learning to be
compiler hackers, but I'm down to one now and I aim to build that back up during 2027. I'm
specifically looking to add a Clojure lady to the gang, and I have been doing outreach for this,
but I will be accepting all viable mentees.

Additionally, I will continue streaming on Twitch regularly, to raise Clojure awareness. I am
one of only two Clojure Twitch streamers (the other is Janet Carr). I will use that time to either
develop cljn itself or to use cljn to develop Clojure software.
Overall, my goal for EOY 2027 is production readiness for cljn. <br>

**Why is this work important to the Clojure community?** 
jank is now recognized and endorsed by Rich Hickey as *the* native Clojure dialect. With the native build system we added in 2026, jank now offers an incredibly seamless way of working with both C and C++ libraries, including local compilation from source. Clojurians have demonstrated their desire for native executables with their use of GraalVM. Compared to Graal, jank already offers nREPL support, better performance, much better native interop, smaller binaries, less memory usage, and faster compilation times. Furthermore, jank is positioned to bring in droves of new Clojure developers from the native world. We just need to make it happen. <br>  



### Thanks
Thanks again  to all of our members for selecting these developers. If it wasn't for your generous support, this wouldn't be possible.  
A special thanks goes to Latacora, Whimsical, Nubank, MetaBase, Roam Research, Cisco, JUXT, Solita, Nextjournal, Shortcut, Toyokumo, doctronic, Pitch, Jepsen, Xcoo, Sharetribe, Cognician, Biotz SL, Flexiana, Matrix Operations, Strategic Blue, Nubizzi, Oiiku, Singlewire Software, Ardoq, Bloom Ventures, Joshua Miller, Codesmith GmbH, Fincite Management BV, Mastodon C, Mediquest, ELiT Ltd, and Thorax . You all contributed significant amounts to Clojurists Together in 2026 which helped us award $67,200 in long-term funding to Clojure developers in 2027. And thank you to new members in this category who are committed to supporting the Clojurists community: TenkeKraft, Jomco BV, and tegonal Genossenschaft.   

