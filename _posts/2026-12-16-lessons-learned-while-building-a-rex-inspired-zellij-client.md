---
title: Lessons learned while building a Rex-inspired Zellij client
layout: layout-post
---

Last week’s [Our position on Rex and
Superlogical](https://zellij.dev/news/rex-closed-source/) post from the Zellij
project turned my life upside down for a while. I thought the post made some
strong points about the value of open source while missing much of the value in
Rex’s excellent design. That dissonance inspired me to try to build an (open
source) Zellij client that incorporates some of the design thinking from Rex.
That idea took over my life for a few days, and [Box](/box) was the end result.

<a href="/2026/12/16/box@1200x731.webp">
<img
  alt="Box, a dark-themed terminal app window. A sidebar on the left lists sessions grouped by project: box, api, website and dotfiles, each with agent sessions such as 'Remember collapsed sessions' and 'Steady tab spinners', plus git, cargo and zsh tabs. The middle pane shows an agent session where the agent has read some Rust files and is asking 'Where should Box keep the collapsed sessions?' with options window.kdl, config.kdl or type your own answer. On the right, a cargo pane shows 9 passing tests above a zsh pane showing git status output."
  src="/2026/12/16/box@1200x731.webp"
  width="1200"
  height="731"
/>
</a>

The experience was educational. Box was my first time fully vibecoding
something from the very start. One of my old prejudices about building stuff in
this way was that it would be impossible to be deeply involved in its inner
workings: its architecture, performance and so on.

And it did begin a bit like that, but only for the first day or two. Once there
were concrete bugs and performance problems to work on, it was as natural as
breathing to shift gear and start refining the data model to make the app’s
behavior more predictable and easier to debug.

One important change was the transition from imperative function calls to
dispatching “actions” when handling user interactions. This made it easier both
to log events for debugging purposes and to expand the functionality available
in the command palette. The fact that it’s possible to arrive at insights like
those while managing the code through agent sessions instead of a text editor is
a huge deal to me, because those eureka moments are the fun part of the work,
and I’d begun to worry they might be gone forever.

Another fun revelation was when I started unlearning some obsolete limitations
on what’s possible or “worth the effort”. Sometimes I would stumble on minor
latency issues between Box and the Zellij server, and it felt like a
visualization would help me understand the problem better. When coding by hand,
I’d need those latency problems to be way more severe to be worth building that
kind of tooling, but with Box it was just a few minutes of prompting away.

<a href="/2026/12/16/latency@1320x1066.webp">
<img
  alt="A Box window titled 'Latency box:debug' showing a chart of Zellij call latency p95 over the last 10 minutes on a logarithmic scale from 1 ms to 10 s, with a red line marking 1 s. Near the right edge, green and pink lines for two sessions spike repeatedly between about 25 ms and 240 ms. A legend below reads 'no session: p95 up to 51 ms, 2 calls in the last minute', 'amber-otter: p95 up to 239 ms, 56 calls in the last minute' and 'fuzzy-comet: p95 up to 237 ms, 5 calls in the last minute'."
  src="/2026/12/16/latency@1320x1066.webp"
  width="1320"
  height="1066"
/>
</a>

Getting the latency of all Zellij actions plotted on a live-updating graph gave
me an important window into Box’s performance. I could try things like holding
⌘T to create loads of new tabs, watch the line spike, and it would fill my head
with ideas. Making that same data available as JSON for agents meant it was easy
to plan optimizations too. The app’s performance came on in leaps and bounds
thanks to this work and it helped me realise that one of the most impactful
mindset changes for me is letting go of old instincts about what’s difficult or
time consuming that are grounded in years of experience of coding by hand.

Annoyingly, the one thing the experience didn’t leave me with was any kind of
certainty about a strong preference for Zellij or Rex. Life would feel that much
simpler if I could arrive at that magic moment of deciding to go “all in” on a
single tool.

But the source code access to Zellij while working on this really brought home
the value of open source tools. Being allowed to look inside things and change
how they work is fun, and more importantly, it’s very useful. I think the
upsides of source code access are likely to be on their way up in magnitude
thanks to agents, too. I learned a bit about how Zellij works internally from
the experience, and grew to like it more.

And at the same time, mimicking some of the superficial aspects of Rex’s slick
design only served to give me more time to reflect on all the deeper ways in
which Rex’s usability runs rings around Zellij’s. Like the way Rex has Tailscale
built in, so you can reach your terminal from the mobile app without sending all
your other traffic through your tailnet.

In the end I think I’m likely to bounce around between Zellij, Box, and Rex a
bit for the foreseeable future and that’s fine. Given the pace of change at the
moment it seems best to be thankful there’s still work to do in the first place.
