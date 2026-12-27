---
title: OSC 508 is my attempt to fix TUI accessibility
layout: layout-post
---

For years now I’ve been hung up on the accessibility problems with terminal user interfaces. Terminal programs draw their UIs as a grid of characters and symbols, and screen readers have no semantic leverage for understanding the structure or content of what’s being displayed. It makes TUIs basically useless to screen reader users and it’s bothered me for a long time because I think it’s such a solvable problem. OSC 508 is my attempt to solve that problem.

The "508" in the name is a callout to [Section 508 of the Rehabilitation Act](https://en.wikipedia.org/wiki/Section_508_Amendment_to_the_Rehabilitation_Act_of_1973) by the way. If you're a terminal person you might not have heard of Section 508 but in accessibility circles the number 508 is basically magic. The "OSC" part is part of the naming convention for these kinds of terminal escape sequence protocols. A well known contemporary example is [OSC 7501](https://mitchellh.com/writing/program-status-osc7501). My hope is that the name is recognisable enough to both groups (accessibiility people and terminal people).

Here it is in action. The screen recording below shows versions of lazygit and Ghostty that have been patched to support OSC 508. Instead of the usual silence a screen reader user would get from the sequence of interactions in the video, VoiceOver narrates what's happening in real time. And for the many screen reader users who have some vision, even VoiceOver's focus highlights follow the TUI's own internal focus around the UI.

<figure>
 <video
  poster="/2026/12/21/osc508-poster@1776x1168.webp"
  src="/2026/12/21/osc508@1776x1168.mp4"
  title="OSC 508 demo"
  controls
  preload="none"
  playsinline>
 </video>
</figure>

I'm actively working on refining the spec along with some proofs of concept and reference implementations. All the work is completely public on [osc508.github.io](https://osc508.github.io).

Outreach to maintainers of terminal emulators and terminal programs about adding support will be an important part of the process later on. I want to get the spec really tight first, and have (for example) working proofs of concept on at least two different operating systems. I'm expecting adoption to be quite an uphill struggle, and to rely heavily on visible demand from screen reader users.

By the way, on the OSC 508 site itself I'm not mentioning Mitchell Hashimoto's Lobsters comment or Orhun Parmaksız and his molerat project, because I don't want to create a false impression of endorsement. But those are the inspirations behind OSC 508 and I wanted to have this on the record somewhere, so here it goes.

Mitchell wrote about this topic on Lobsters back in May 2026.

> Second, there are no terminal sequences or initiatives at all for TUIs to communicate AX information to the emulator, so the emulator itself can't do much more than display a blob of text to AX tooling. We need the equivalent of ARIA-style annotations but for terminal cells, runs, and regions. No such initiative exists.
>
> [https://lobste.rs/c/awixrd](https://lobste.rs/c/awixrd)

I actually replied, too.

> I think very often about this exact unfilled need. It's something I wish I had more of the necessary skills to work on personally.
>
> [https://lobste.rs/c/8a88g0](https://lobste.rs/c/8a88g0)

Then a couple of weeks ago in early December, Orhun announced molerat.

> I'm excited to announce "molerat" 🐀🧀
>
> TUIs can now be used by agents & screen readers!
>
> Release post: https://blog.orhun.dev/introducing-molerat/<br />
> Try it out: https://github.com/orhun/molerat<br />
>
> #ratatui #terminal #accessibility
>
> [https://bsky.app/profile/orhun.dev/post/3n4am4q7m7c24](https://bsky.app/profile/orhun.dev/post/3n4am4q7m7c24)

I also replied to that!

> I ruminate often about TUIs and the accessibility tree and think this is just about the most exciting new computers thing I’ve seen in absolutely ages. Can’t wait to get some time to sit down and check it out more closely.
>
> [https://bsky.app/profile/henry.catalinismith.se/post/3n4aprucg722r](https://bsky.app/profile/henry.catalinismith.se/post/3n4aprucg722r)

When I finally got my chance to sit down properly with molerat, I realised Orhun had done about half of Mitchell's suggestion from the Lobsters comment. It reminded me of my reply to Mitchell and got me thinking. Back in May I was still feeling shitty about AI and trying not to use it, but I'm past that now and have been actively working to rethink my outdated notions of what problems I'm capable of solving. This seemed like a perfect example. I think accessibility specialists shy away from this problem space because TUIs feel so unfamiliar compared to e.g. front end web retrofitting. And from the issue trackers I've read, I get the impression that accessibility feels just as unfamiliar to a lot of terminal emulator people. So who knows! Maybe I'm just about the right combination of [accessibility nerd](/2023/01/14/my-cpwa-experience/) and [terminal nerd](/2026/12/16/lessons-learned-while-building-a-rex-inspired-zellij-client/) to take a swing at this.

Molerat and OSC 508 share the core idea that the TUI generates an accessibility tree representing its UI. Where they differ is how that tree gets from the TUI into the hands of the screen reader. The molerat way requires the TUI to be running on the same computer as the screen reader driving it. OSC 508 takes the base concept and makes it work remotely and cross-platform. The vision is that a macOS user using VoiceOver should be able to drive a TUI that's running on a Linux server through an SSH connection.

I'm very fascinated by Orhun's point that screen reader accessibility can also be helpful to make TUIs easier for agents to drive. Once I'm happier with the accessibility side of the spec I think it might be an idea to invest more time into that side of the story. Like if I can come up with some benchmarks showing that OSC 508 support reduces token consumption and increases agentic success rates I expect that could drive a bit of adoption.

OSC 508 is by far my most ambitious technical work ever and so far the proofs of concept I've come up with suggest very strongly that this idea is viable and that a TUI accessibility solution is finally within reach. I'm ridiculously excited about it!

If you're excited too and want to support the initiative, just spreading the word about it a little would be a big help. I've nuked my social media accounts so many times over the years that I don't have much of a platform any more to get the word out about an idea like this. Some word of mouth would probably help me out a lot.

https://bsky.app/profile/henry.catalinismith.se/post/3n56jueszbk2i
