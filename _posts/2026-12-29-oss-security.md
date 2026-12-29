---
title: Open source security
tags: [ open-source, git, rust ]
category: [ Blog ]
---

Synthesis of my own experience and what I hear from others. These ideas are not
new; maybe repeating them in a different format will help others hear them. I
doubt the folks causing problems will, though.

Please keep in mind that open source is drowning in security reports, many of
which are of low quality or not part of the project’s security model even if you
have reproducible evidence that something goes wrong. (ReDoS is a good example:
that’s a CVE category that probably should never have been invented. It’s not
the library’s fault if you shove humongous data quantities or untrusted REs at
it and it fails spectacularly.)

Folks are stressed, overworked, and underfunded (and you [don’t really pay for
open source](https://jyn.dev/open-source-projects-are-both-gifts-and-transactions/#you-cannot-pay-for-free-software),
anyway---[not in the sense that it gives you some ownership](https://latenightlinux.com/linux-dev-time-episode-164/)[^1]
over direction, most of the time). Many have to had to stop their bounty
programs.

Please make sure to manage your own back-pressure and honor the open source
social contract: what matters is communities of people working together to build
stuff. Write your submissions like a human. Talk to the folks behind the
projects you care about (and consider focusing your security efforts only on
such projects, where you are doing so to participate in that community—letting
folks know you’re interested in security work on a project is also a good idea).
Don’t be another viral JS CVE issue I come across at my workplace.

## Notes

[^1]: "Best to think of it as saying thank you for stuff that's happened in the
    past rather than having control over the future."
