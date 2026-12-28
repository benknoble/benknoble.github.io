---
title: Friendly competition in open source
tags: [ open-source, git, rust ]
category: [ Blog ]
---

Thoughts from reading [jyn's "What should Rust do about AI reimplentations?"](https://jyn.dev/rust-llms-and-open-source-funding/).

I focused on 2 core themes from jyn's essays:

1. Open source is about human-to-human interaction (especially when that
   involves companies and money necessary to a project). _Community matters_ to
   Rust, and so does making useful things for people, including things that pay
   the bills.
1. Decoupled, decentralized extensibility breeds healthy competition. From that
   crucible, ideas and experiments beget innovation (avoiding stagnation).

The first theme reminds me a bit of [building on Git]({% link
_posts/2026-08-25-building-on-git.md %}): there I mentioned the difference
between features worked by paid contributors and those shepherded by volunteers.
I also emphasized working together, even when working differently:
interoperability is one technical facet of that, and staying focused on people
and their needs is one _human_ facet.

Today I want to focus a bit more on the second theme: it too reminds me of Git.

Git development was reinvigorated by healthy competition. Upstarts like Jujutsu
brought us `git-history`; pressure to scale is bringing us custom object
database backends via GitLab (who I emphasize are working to augment the common
technology rather than reinvent and displace). I still believe Gerrit, SourceHut
and others have something to teach us about code review and integration. And
even the AI-forward folks at GitButler are showing us a novel way of working
with Git (and proposing [a better `git-notes`, too](https://git-meta.com/),
though I still hope we might fix the old one).

Git has been extensible since its early days, being described by some *not* as
version control but as a toolkit for making version control. Today, Git features
lifecycle hooks, including those driven by config [and a whole host of other
extension
points](https://nesbitt.io/2025/11/26/extending-git-functionality.html). I just
mentioned pluggable ODBs, too. Libification via `libgit2` unfortunately has been
a failure, though. Other Git implementations, whether JGit or gitoxide, have
lamentably had to reimplement many features or accept a lack of parity; other
custom clients work by shelling out to Git. Happily, libification within Git
itself is ongoing, though `the_repository` and [`struct
repo_config_values`/`struct repo_settings` make things a bit
awkward](https://lore.kernel.org/git/anlmwaEtwcCPse1N@pks.im/)[^1]. As I have
some upcoming paternity leave, perhaps I'll take on the challenge of making more
sense of these structures? I'm also disturbed that the builtin implementations
(most of Git's subcommands) would not be part of a "libgit"---not because I
think they should be, but because they contain rather complex implementations
themselves, which a library consumer might want access to! That will have to
wait for another time, though, as I'm not sure how the community feels about
pushing more of those implementations into library code yet (and there's only
marginal payoff until further work libifying Git is complete).

In summary, I'm pleased to say that Git (contrary to jyn's evaluation of Rust)
is not stagnating, though we don't have the same RFC process or number of RFCs.
(We do lack for reviewer attention, though, so if please consider joining us on
the list.) I like to think we have embraced prototypes, libraries, and forks,
though the `libgit2` history suggests some harsh-won lessons. Pluggable ODBs
demonstrate that once-fundamental aspects of Git can be opened up as extension
points so that the core need not die a slow death of irrelevance.

Competition is healthy. Have we forgotten that in this political era? Probably,
but it's not too late.

## Notes

[^1]: See also [the freeze patch](https://lore.kernel.org/git/xmqq1p917kwl.fsf@gitster.g/).
