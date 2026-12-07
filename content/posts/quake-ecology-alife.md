---
date: '2026-12-08T08:10:57+11:00'
title: 'Quake Ecology ALife'
---

A long long time ago, I developed a little ecology alife mod for quake2:

* [Ecosystem: Constructing a simple self-perpetuating society of adaptable agents](https://web.archive.org/web/20080624004102/http://www.ict.swin.edu.au/personal/jbrownlee/other/ecosystem/index.html), 2003.

I was thinking about it again today.

It was [resistance](/blog/posts/new-project-ideas-are-resistance/), my mind trying to give me cool projects to work on, taking me away from the hard work of finishing my [How Quake Monsters Work](https://jasonbrownlee.me/HowQuakeMonstersWork/) book.

Specifically, I was thinking about the idea of having plants grow and evolve in a deathmatch map cycle, spreading seeds by using players or physics that are carried across maps, allowing a different ecosystem in each map in the cycle.

You can then layer in herbivores and carnivores.

I worked with Claude and developed a whole brief for the mod, although in quake1 instead of quake2.

Here's a terse summary:

> Imagine a Quake 1 deathmatch map where something is quietly growing in the corners. **Evolving Ecology** drops a living, evolving ecosystem into a multiplayer map: plants, herbivores and carnivores, each with its own small genome that mutates and is passed on to offspring. There's no scripted behaviour to balance by hand. Plants offer you health in exchange for carrying their seeds like pollen, mimic item pickups to lure you in, or bite when you get close. Herbivores graze and flee, spreading seeds as they go, and a few rare, smarter carnivores learn to stalk and corner them. Players are the fourth force in the system, and every choice they make, whether to trade with a plant, hunt a herd or ignore it all, becomes selection pressure.
>
> The appeal for a programmer is how little you have to write to get something that surprises you. Each species is a handful of simple rules and a short list of genes, and the interesting behaviour comes from how they collide: a plant evolves a disguise, herbivores evolve to see through it, carnivores learn to wait where the herbivores gather. Because every gene pool is saved as plain text, you can open the files after a night of matches and see what evolution actually did, then tweak the rules and rerun the experiment. The creature brains are deliberately tiny, so it's the kind of project where you can understand every line, and still be unable to predict what the ecosystem will do next.
>
> What makes it exciting is what happens over time. Each map in the rotation grows its own lineage, so a cramped corridor map breeds ambush specialists while an open arena breeds fast, long-range seeders. Seeds carried by players can ride the level change into other maps, so you can start the ecosystem in one map and watch for the moment it escapes into the others. Because it's built as milestones, you can have a playable plant-only prototype quickly, then add the herbivore and carnivore one at a time and see what each does to the balance. Nobody knows in advance whether the three species settle into a stable ecology or wipe each other out, and that is exactly what makes it worth building.

Man it sounds fun.

I will probably develop this. And probably as a series of tutorials along with the mod.

