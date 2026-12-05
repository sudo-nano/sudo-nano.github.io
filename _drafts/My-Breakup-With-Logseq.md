---
layout: post
title: "My Breakup With Logseq"
date: 2026-11-14 22:00:00 -0700
tags: software note-taking latex logseq obsidian
category: drafts
hidden: true
--- 

Logseq, short for "logical sequence," is a markdown-based note taking app whose 
primary feature is the ability to link notes to each other. 
I started using it in sophomore year of college, when my friend Tucker introduced 
me to it. 
Studying CS meant I had to take notes on math, and embedding inline LaTeX in markdown 
was a hell of a lot better than writing raw LaTeX live during a lecture.[^1]
My elevator pitch for Logseq is that it's like Obsidian, but open source and crunchier.
Many of Obsidian's most popular plugins are implemented as core features in Logseq, 
a decision which was well intentioned but probably overly burdensome for their small
volunteer team.
Seeing how easily this could become like a second brain, I was wary of using something
closed source for my notes. 
Obsidian was popular enough that if it died, people would definitely replace it,
but why take that risk in the first place? 

Being a younger and less mature piece of software than Obsidian, I was willing to forgive
a few rough edges. 
I dutifully filed detailed reports for every bug I ran into. 
Flash cards had an issue with [not trimming trailing whitespace on categories.](https://github.com/logseq/logseq/issues/11284)
That issue was auto-closed by the stale bot before the developers even responded.
Text highlighting [was not preserved in exported text.](https://github.com/logseq/logseq/issues/8663)
That issue was open for 3 years, and only got fixed because a community member did it.
Footnotes-- god damn it, people are gonna think this is slopwritten if I use the pattern
of three examples to increase rhetorical weight. I wrote this with my own two hands,
minus my left index finger because I cut it a week ago and it's not healed yet. Anyway.
Markdown footnotes would [render improperly if they started with an open bracket,](https://github.com/logseq/logseq/issues/3622) 
which is a huge problem because that's how you start both web links and internal links.
That last one became a sticking point for me because I ran into it often, and it's a bug
in the core markdown parser. 
You'd think it'd be a priority to fix, but it's been open since 2021 and is still open as
of November 2026.
Still, I was willing to put up with that. 

In 2024, they announced a major refactor: Rather than keeping markdown files as the
canonical storage format, [they would refactor to use a database.](https://discuss.logseq.com/t/why-the-database-version-and-how-its-going/26744)
Frankly, I found this terrifying, but they said it was to shed an unsustainable technical
debt load. I certainly believe that, as the app's performance was awful compared to
Obsidian, so I was willing to entertain the idea as long as they showed they would end
this refactor with a reasonable maintenance burden and their priorities straight.
Supposedly, the new version would have a "markdown mirror" that automatically maintains
markdown files based on the database, and the markdown-based version would go into 
maintenance mode and become "Logseq OG." 
I struggled to swallow their claim that the markdown mirror would maintain feature parity
with the DB version, and especially the maintenance mode claim, since they still hadn't
fixed the core markdown parsing bug I previously mentioned. Maybe they would do a round 
of bug fixes on OG before going all in on the DB version.[^2] Still, I carried on and 
completed my bachelor's thesis using Logseq as my primary note taking app.

Later, several things happened in quick succession: they decided to switch the database 
version into the main branch of
the main repository (a semantic choice that surely has archivists tearing their hair out), 
they chose to do this before their own tool for importing markdown graphs to DB even
worked, and I learned they were vibe coding the rewrite. The cherry on top was that 
Obsidian's importer for Logseq worked better than Logseq's own. There was a minor bug
with namespaces, but I filed a report and it was fixed in 3 days. I was absolutely
blown away by the turnaround. 


## Footnotes
[^1]: To those who ask "why not handwrite," I have an eye issue where looking up and down between my notes and a blackboard or projector screen makes my eyes take longer to refocus. Touch typing is the best way I've found to mitigate this. Even though writing raw LaTeX live is insane, I type at 110 WPM, so it's manageable.

[^2]: This was, in retrospect, nuclear grade copium.
