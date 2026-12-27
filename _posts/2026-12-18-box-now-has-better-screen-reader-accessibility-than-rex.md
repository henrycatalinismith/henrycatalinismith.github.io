---
title: Box now has better screen reader accessibility than Rex
layout: layout-post
---

After a few hours of good honest retrofitting work tonight, my native macOS terminal [Box](/box) now delivers screen reader accessibiilty that's superior to Superlogical's [Rex](https://www.superlogical.com/rex). I'm proud of this and want to boast about it a little bit.

For the sake of a demo, I've run the same sequence of user goals in both applications. Those goals are as follows.

1. Find out a couple of simple facts by running some commands
2. Invoke a command palette action
3. Click a button in the sidebar

## Rex

1. It's possible to run the commands in Rex, but the output is not announced by VoiceOver.
2. And it's possible to open Rex's command palette, but the combobox implementation is broken in a way that prevents the names of actions from being announced, which makes it impossible to know which one is active.
3. And finally, the sidebar is impossible to interact with at all in VoiceOver. It's as if it isn't there. Everything from 00:38 onwards in the video is me tabbing around trying in vain to find a way into the sidebar.

<figure>
 <video
  poster="/2026/12/18/rex-poster@1280x772.webp"
  src="/2026/12/18/rex@1280x772.mp4"
  title="Rex screen reader demo"
  controls
  preload="none"
  playsinline>
 </video>
</figure>

## Box

1. Both the commands and their outputs are announced by VoiceOver.
2. The command palette is a fully working combobox with the activedescendant name announced correctly.
3. VoiceOver can navigate into the sidebar and interact with all elements within.

<figure>
 <video
  poster="/2026/12/18/box-poster@1280x772.webp"
  src="/2026/12/18/box@1280x772.mp4"
  title="Box screen reader demo"
  controls
  preload="none"
  playsinline>
 </video>
</figure>

## What this involved

The starting point was just to go through all of Box's UI and apply the new AccessKit stuff in GPUI v0.3. The focus order needed a little bit of tweaking after that too.

A small detail I'm especially proud of is that Box avoids sending keypresses to the terminal when the screen reader focus is elsewhere. Not even the stock Terminal.app in macOS gets that detail right, and I think it's actually quite important: imagine you have a half-finished command typed in your shell and you stop to check on another tab. Why should a stray `Enter` keypress execute that unfinished command in a UI element that doesn't even have focus right now?

Echoing back the user's typing and then announcing the output of commands was the tricky part. It needed a bit of output detection code comparing screens across redraws (only when VoiceOver is running). I thought this was especially interesting in the context of a comparison with Rex for two reasons:

1. because Rex has a very performance-centric value proposition, with extra emphasis on the elimination of so-called "double parsing", yet this terminal accessibility work seems to require a willingness to make the performance tradeoff in the opposite direction by adding a third parse step, and
2. because Rex's long term product strategy is to move beyond the terminal use case into a more general purpose remote computing too. Mitchell has stated for example that the "Rex Server has no concept of a terminal. There's nothing directly in the Rex Server that has ANY awareness of terminals, ptys, vt streams etc". So it would seem unlikely for the company to dilute that product vision by making terminal-specific tweaks throughout their stack.

## A potential niche for Box?

Given that Box is based so heavily on Zellij (it is really just a Zellij client at its core), and that Zellij's accessibility story is effectively nonexistent (100% TUI-based UI), this has all made me wonder if Box might be able to carve out an interesting niche for itself here.

There is a lot of hype about Rex right now. It's one of the most exciting up-and-coming devtools of the last two months of the agentic development hype cycle. But I suspect its design philosophy and business priorities will get in the way of the kind of compromises necessary for it to realise its full potential in terms of accessibility. And Zellij is great but it's a very pure and typical artefact of TUI culture where accessibility is simply never on the agenda.

## Molerat

So once I got the basics sorted tonight I began experimenting with adding [molerat](https://github.com/orhun/molerat) support to Box. Molerat is an accessibility layer for Rust TUIs. It's from Orhun Parmaksız (a lead maintainer of Ratatui), and its core idea is to give TUIs a way to expose their semantic structure to the accessibility tree that screen readers work with.

Here's a proof of concept where I browse my shell history in [atuin](https://atuin.sh) using VoiceOver. Once atuin is running I use the arrow keys to arrow up through my recent commands. Normally that kind of TUI interaction is completely opaque to a screen reader, but in this demo video, the list of commands is announced as an actual list, and as focus moves through the list, the newly focused item is announced intelligibly each time.

<figure>
 <video
  poster="/2026/12/18/molerat-poster@1280x772.webp"
  src="/2026/12/18/molerat@1280x772.mp4"
  title="molerat demo"
  controls
  preload="none"
  playsinline>
 </video>
</figure>

That's just one program, but imagine if `lazygit` worked in VoiceOver, and Neovim's telescope plugin, and `mutt`, and so on. What if we could fix it all?

Molerat is so experimental that I didn't just have to tweak Box to make this demo, but also GPUI, Molerat itself, and atuin. The entire terminal-based devtools ecosystem needs to move in order to deliver an accessibility revolution of this magnitude and it would be just about the coolest thing ever to me if Box could be one of the early dominoes in that sequence. I'm going to have a little thing about potential next steps and in the meantime just needed to get this first iteration written down and out of my head.
