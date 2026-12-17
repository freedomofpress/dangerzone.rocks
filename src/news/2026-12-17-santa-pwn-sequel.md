---
title: "Pwning Santa before the bad guys do: The sequel"
date: 2026-12-17
---

<figure>
<img src="/assets/img/dz-treasure-medium.png" alt="A sleeping dragon wearing a Christmas hat protects a treasure chest from a wandering adventurer.">
<figcaption><a href=https://www.davidrevoy.com/article858/the-treasure>"The Treasure"</a> by David Revoy (adapted by FPF)</figcaption>
</figure>

> TL;DR: We are kickstarting our Christmas-themed bug bounty/CTF challenge for a
> second year. Craft a naughty letter that breaks Dangerzone’s sandbox, capture
> one (or more) of three flags we’ve planted, and earn up to $4,500:
> [https://github.com/freedomofpress/santa-pwn-dangerzone/](https://github.com/freedomofpress/santa-pwn-dangerzone/)

About seven months ago, [we started seeing](https://dangerzone.rocks/news/2026-05-06-april-is-the-cruelest-month/)
the rise of AI-assisted security findings, and learned how Dangerzone narrowly
avoided some of them. Since then, we’ve published:

* Two security releases,
  [0.11.1](https://dangerzone.rocks/news/2026-10-22-0.11.1/) and
  [0.11.2](https://dangerzone.rocks/news/2026-10-22-0.11.2/); the latter as part
  of the [Patch the Planet](https://patchtheplanet.org/) initiative.
* Five security vulnerabilities and their corresponding advisories on
  [Oct. 22](https://docs.dangerzone.rocks/latest/advisories/2026-10-22/) and
  [Dec. 9](https://docs.dangerzone.rocks/latest/advisories/2026-12-09/).

Ouch.

Well, we find some solace in the fact that everyone seems to be under attack
nowadays, from airports to gyms, from big software projects to small. Wait a
second, though. Aren’t we forgetting someone 🎅? ...

[Last year](https://dangerzone.rocks/news/2025-12-10-santa-pwn/), we hosted a
limited bug bounty program for Dangerzone. The premise was that Santa is reading
letters coming from emails, and his cybersecurity team sanitizes them with
Dangerzone first. However, they want to be sure that Dangerzone is bug-free, so
that the world’s supply chain of Christmas gifts remains secure.

To this end, they have set up a cybersecurity challenge: Craft a document that
breaks Dangerzone’s sandbox, capture one (or more) of three flags we’ve planted,
and earn a bounty.

Unsurprisingly, the bug bounty was never captured. This *miiight* have to do
with the fact that we are a niche project asking for cybersecurity researchers
to burn an exploit worth six figures for a mere $3,000.

This year, though, things are different. Sure, we are raising the bug bounty
from $3,000 to **$4,500**, but it’s still effectively nothing by spyware-firm
standards (it’s a lot for us, though!). What seems to be different this year is
that the effort — and possibly expertise — to find the bugs we’re looking for is
lower.

So, come at us, either AI-assisted or not, and take your best swing:
[https://github.com/freedomofpress/santa-pwn-dangerzone/](https://github.com/freedomofpress/santa-pwn-dangerzone/)
