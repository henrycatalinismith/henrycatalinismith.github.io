---
title: My AI usage in the OSC 508 project so far
layout: layout-post
---

A week or two ago [I was inspired](/2026/12/21/osc-508-is-my-attempt-to-fix-tui-accessibility/) to shoot my shot at fixing the (somewhat notorious) problems with accessibility in terminal user interfaces. The [OSC 508](https://osc508.github.io) project was born. The problems with accessibility in the terminal are structural, and the entire terminal ecosystem needs fixing, so this is ambitious stuff. As a result, I decided early that the problem called for me to think big, and to dare to push my boundaries a bit with AI. So I bought my first ever month of Claude Pro to work on OSC 508. Here’s how that’s played out.

Let’s first set the scene a little by describing the kinds of tasks that working on OSC 508 actually involves. Far and away the most important and common and time consuming work is screen reader testing: determining the output of input sequence P from program Q in terminal emulator R on operating system S in screen reader T. In second place is creating and tweaking OSC 508 patches for various programs and terminal emulators. Then there’s a fair bit of recording and editing videos, some light webdev, and a bunch of research of various specs and guidelines such as ARIA, WCAG, ECMA-48 and so on.

The vast majority of the screen reader testing is automatable and parallelisable. It’s possible to run NVDA, JAWS, Narrator and Orca in virtual machines. You can even get the transcripts of the screen reader announcements out as text. The upshot of this is that given a particular program and a clearly expressed idea of how a specific interaction with that program should sound in each screen reader, the question “Does this program-and-terminal-and-screen-reader combination work right yet?” is possible for an agent to answer independently.

QA automation on this scale would be theoretically _possible_ to set up by hand. My estimation is that it would have taken me several months, and that once ready, the maintenance work for it would eat most of my free time thereafter. A key moment in the development of the agent-driven QA workflow I have now was when I stopped letting my own knowledge of what was possible limit my ambitions, and dared to simply _ask_ for my dream fully automated luxury setup. It bloody worked!

Then there’s the proof of concept patches. This is a BIG job. In order to really prove the viability of OSC 508 as a concept, truly cross-platform support needs to be demonstrated. That means several terminals, several operating systems, and several programming languages. The scope here could be reasonably described as delusionally ambitious, if the plan was to produce all these patches by hand. I’m an _okay_ software engineer, but I’m not about to magically become a semi-expert developer in five new languages, learn my way around a couple of dozen enormous codebases, and write several thousand lines of patches that may never even land in the upstream projects.

So an interesting paradox emerges between the QA automation and these proofs of concept I’ve been putting together. On the one hand, of all the lines of code that have ever had my name in their commit messages, these PoC patches are surely the ones I’ve read the least. And on the other hand, in terms of test executions per line of code, this is by _far_ some of the most carefully tested code I’ve ever created in my entire career.

I’m intentionally trying to hold my focus on the actual accessibility aspect of the project rather than indulging my love of getting distracted by fun technical challenges. One way I’ve done that is by having an agent edit together a gigantic hour-long video demo showing different permutations of screen readers, terminal emulators, operating systems and programs. Here’s the latest one at the time of writing.

<iframe width="560" height="315" style="max-width: 100%; height: auto; aspect-ratio: 16 / 9" src="https://www.youtube.com/embed/CjojAM1xKI0?si=Wh08rSUetb77wsu1" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Opening it at a random time and watching for a minute is a great way to go looking for potential accessibility improvements. Another way, though, is to ask an agent to review the transcripts for problems. The first time I did that, 20 were found in moments, and every single one of them was a valid problem worth fixing.

Finding a bunch of problems leads to tweaking code in a bunch of different repositories, which in turn leads to another round of automated QA on that code. The process ends up taking on a very distinctive loop shape, with each iteration polishing the accessibility of the solution and capturing a little bit more information about the problem space.

And interestingly, while Opus has an encyclopedic knowledge of the ARIA spec and the WCAG guidelines and so on, when it comes to taste, it has the accessibility chops of a backend dev. So having someone at the wheel with a bunch of retrofitting experience and a couple of IAAP exams under their belt seems to be genuinely impactful. Hurray for feeling useful!

Many of the upstream projects prohibit AI-generated code contributions, which is a stance I have a lot of respect for. Right now my main goal is to finish exploring the problem space. Later when OSC 508 is more finished, I’ll worry about upstreaming. And in the meantime it’s always an option to offer downloads of patched terminal emulators and programs, which could also be an interesting way to quantify demand.

My perspective on what’s possible with this kind of very hands-off workflow has changed significantly. A few months ago I’d have sworn up and down that the only kind of work you can produce if you’re not deeply involved with every line of every diff from day one is slop. Now I think maybe slop might be a more appropriate term for several decades’ worth of human-created terminal user interfaces that are inaccessible to a sizeable minority of the humans who want to use them. And there’s a weird irony in the arrival of agents potentially being an enabling factor in fixing that.

<img
  alt="Usage page for the OSC 508 project. Activity: 86 threads done, 1 artifact, 105 files. Tokens: 1.8 billion in total, made up of 1.9 million input, 8.7 million output, 53.7 million cache write and 1.8 billion cache read. The five threads listed are 'Test every PoC in every screen reader' with 6 files, 103.6 million tokens and a 6% share; 'Improve what screen readers say in demos' with 86.1 million and 5%; 'Test OSC 508 with JAWS on Windows' with 9 files, 85.3 million and 5%; 'Add OSC 508 support to opencode' with 68.4 million and 4%; and 'Audit libraries against the OSC 508 spec' with 57.6 million and 3%."
  src="/2026/12/27/usage@1517x1105.webp"
  width="1517"
  height="1105"
/>
