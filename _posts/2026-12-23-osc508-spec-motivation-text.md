---
title: The "Motivation" section of the OSC 508 spec
tags: [blog, accessibility]
layout: layout-post
description: Archive copy of a text I wrote for the OSC 508 spec
---

> This is an archive copy of [1.1 § Motivation](https://osc508.github.io/spec/#11-motivation)
> from the OSC 508 spec.
>
> A lot of the spec is managed by agents, as it relates to very precise
> technical details that sometimes change in response to esoteric screen
> reader behaviour differences various contrived scenarios.
>
> These opening words about why the document exists and what its aims are are
> all mine though. This is a piece of writing I'm relatively proud of and want
> to keep a copy of on my blog for safekeeping and to highlight it.

Accessibility in user interfaces depends on the tree-like semantic structure of an interface being made available to assistive technology. This availability requires two things: the underlying platform must expose functionality that enables programs to describe these trees, and program authors must use that functionality.

On paper the terminal has the potential to be a maximally accessible platform. At a cultural level there is a strong expectation (even among fully able bodied people) that the terminal is a text-only experience, despite innovations like the Kitty graphics protocol eliminating the technical limitations that used to make anything other than text content impossible. The WCAG documentation contains a quote that helps illustrate the accessibility advantages of a text-only environment.

> Electronic text has the unique advantage that it is presentation neutral. That is, it can be rendered visually, auditorily, tactilely, or by any combination. As a result, information rendered in electronic text can be presented in whatever form best meets the needs of the user. It can also be easily enlarged, spoken aloud so that it is easier for people with reading disabilities to understand, or rendered in whatever tactile form best meets the needs of a user.
>
> [Understanding Guideline 1.1: Text Alternatives](https://www.w3.org/WAI/WCAG22/Understanding/text-alternatives.html)

This potential has been held back by the absence of a means to express and transport the semantic structure of a terminal user interface so that it can be understood and conveyed to users with disabilities in ways that meet their needs.

The purpose of the OSC 508 spec is to define a way for the platform (terminal emulators) and the programs (terminal user interfaces) to agree on how to solve this problem and unlock the terminal’s accessibility potential.

