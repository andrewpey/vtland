---
title: "How the Rails and Roads Rework is coming along"
thumb: /assets/posts/rrr-year-end-update/02-interchange.png
layout: post
style: post
permalink: /devlog/rrr-year-end-update/
date: 2026-12-23
unlisted: true
---

Hey!

Here's what's been happening with the **Rails and Roads Rework** (RRR), our big overhaul of how you build transport networks in Voxel Tycoon.

At the time of our [July devlog](/devlog/rrr-closing-the-gaps/), we could build individual stretches of track, but many parts of the new system still worked in isolation. Now we can lay out an entire route from start to finish and test how it all works together in the game.

{% include img.html src="/assets/posts/rrr-year-end-update/02-interchange.png" %}

If you're new here, you might be wondering what it takes to get something as simple as a level crossing into the game.

In the current version of Voxel Tycoon, the same system handles rails, roads, and conveyors. Over the years, it's gotten harder to add new features to it. Just to let a road and a railway cross at the same level, we had to rethink how tracks are built and how they connect.

And then there are mods. What if the road comes from one mod and the rails from another? The crossing has to work just as well as it does with tracks from the base game.

That's how RRR started. We're rebuilding the system to give you more freedom when laying tracks and to make room for features we've wanted to add for years.

It's taken us a few tries to get here. We'd get stuck on a problem we didn't yet have the experience to solve, work on something else, release it, then come back to RRR with fresh ideas. This time, we think we've got what we need to see it through.

## Planning mode

While reworking the track system itself, we've also been looking for ways to make building easier.

Ever built a bridge only to find there's no room to get back down to ground level on the other side? Right now, you build and pay for one section at a time. By the time you spot the problem, you've probably spent a fair bit of money.

That's why we changed how refunds work a while back. If you build something while the game is paused and tear it down before you unpause, you get a full refund. You still have to redo the work, though, and you don't get back what you spent on terraforming.

With planning mode, you can lay out several connected sections and see how the whole route fits the terrain before you build anything.

Drag a control point to adjust the height of a section, or try a different type of bridge or tunnel. If you don't like the result, you can undo the change right there in the plan.

{% include video.html src="/assets/posts/rrr-year-end-update/03-planning-v105845d9ab94.mp4" %}

Once you're happy with the plan, confirm it to build and pay for the whole route in one go. The same tool works for roads and conveyors, too.

## More flexible tracks

When you're laying track through the landscape, you might need a tight curve in one place and a wide, sweeping turn in another. With RRR, you can choose how tight a curve is and how gradually the track transitions into a slope.

{% include img.html src="/assets/posts/rrr-year-end-update/02-curves.png" %}

Construction still follows the grid, so it’s easy to line up tracks with buildings and city streets. And if you’ve ever built a railway from both ends only to find that the tracks are one voxel out of alignment where they meet, we’ve got you covered!

Giving you that much freedom while keeping everything on the grid turned out to be quite a challenge. We had to make sure differently shaped sections could join up, and that turns, slopes, and crossings worked together in all sorts of combinations. You don't often see this much flexibility in grid-based construction. We think we know why now!

{% include img.html src="/assets/posts/rrr-year-end-update/Screenshot-2026-12-23-211348-vdfd1318c3387.png" %}

All this flexibility comes at a cost: the new system uses more memory. When we wrote the July devlog, we hadn't tackled memory use yet. We've made some progress since then, but we'd still like to bring it down further, especially on large networks.

## Bridges and tunnels

What if you need to turn halfway across a valley? Right now, bridges in Voxel Tycoon can only run in a straight line. With RRR, both roads and railways can curve on the bridge itself, so you can come out facing the right way on the other side. You can even build junctions on bridges, so elevated routes can branch off in different directions.

While building the system, we've been experimenting with different bridge designs, including cable-stayed and suspension bridges, some wide enough for multi-lane roads. They're helping us see how the new system handles different structures. We'd love to see these bridges and roads in the game, but we're still figuring out whether they'll make it into the first RRR update.

{% include img.html src="/assets/posts/rrr-year-end-update/Screenshot-2026-12-23-183744-v67f3755ded6a.png" %}

Tracks can even cross and branch off inside tunnels, so you can bring a tunnel out in whichever direction you need. This could also come in handy for metro systems in the future.

{% include img.html src="/assets/posts/rrr-year-end-update/07-tunnel.png" %}

## Where tracks meet

In RRR, the game generates junctions procedurally, taking into account how wide the roads are and the angles at which they meet.

Getting different types of roads to line up neatly took us quite a while. With Voxel Tycoon's crisp lines, even a tiny mismatch stands out. We can't just blur the edges to hide it, as is often done in games with photorealistic graphics.

{% include img.html src="/assets/posts/rrr-year-end-update/08-junction-transition.png" %}

We've shown you level crossings before. Since then, we've added the option to build them without barriers, too. You can choose whether to add barriers right in planning mode.

We're still tuning how vehicles behave at crossings. We want crossings to work safely without causing traffic jams.

## Crashes

Of course, level crossings also give you a few more opportunities to crash. We suspect some of you have been looking forward to that part, too!

A train can now keep going after hitting a road vehicle, slowing down as it pushes the wreck along. You'll see sparks, bits of metal, and flakes of paint flying everywhere.

{% include video.html src="/assets/posts/rrr-year-end-update/10-wreck-v09ef69c82312.mp4" %}

And when two trains collide, the train can now fold up like an accordion, making crash scenes look more realistic. This is possible because we simulate the couplings between cars, which can also break under a hard enough impact.

{% include video.html src="/assets/posts/rrr-year-end-update/10-wreck-v1970e5f5afbd.mp4" %}

{% include img.html src="/assets/posts/rrr-year-end-update/train-collision-v27654914ac66.png" %}

## What else will RRR make possible?

We'll use the same construction system for pipelines, which we've wanted to add to the game for a long time. Pipelines, in turn, will let us introduce liquids.

{% include img.html src="/assets/posts/rrr-year-end-update/12-pipes.png" %}

Many of you have been waiting for blueprints — reusable templates that let you save part of what you’ve built and recreate it elsewhere. That could be a rail junction you’re particularly happy with or an entire production line. We’re waiting until we finish RRR to tackle blueprints. That way, we can design them around the new construction system from the start.

## What's next for RRR

Before the first RRR beta, we still have some work to do on how vehicles move around the new networks. We also need to iron out a few tricky construction issues and improve performance on large networks. In the meantime, we're bringing the rest of the game's features over to the new system.

We'll spend the next few months getting ready for that first beta. It'll be a long-awaited milestone for us and, we suspect, for many of you too!

We try all sorts of things in our own worlds, but we're pretty sure you'll find ways to combine roads, tracks, and production lines that never occurred to us. We can't wait to see what you build and hear what works well and what still needs improvement.

RRR is a big update in its own right, but we're even more excited about what we'll finally be able to work on once it's done. And there's quite a list!

## In the meantime, a new build on the beta branch

A new Voxel Tycoon build is available on the [Steam beta branch](/beta). **This build still uses the existing construction system for rails, roads, and conveyors. RRR will come to the beta branch later.**

Remember those other things we worked on whenever we got stuck on RRR? By now, we've got enough of them for a whole separate build.

We're releasing them early so we can get your feedback and fix bugs before RRR arrives. That should also make it easier to tell which issues actually come from the rework.

Some of these additions should come in handy in everyday play. Others let you take a break from laying tracks and see your world from a different angle. We’ll leave those for you to discover!

{% include img.html src="/assets/posts/rrr-year-end-update/Screenshot-2026-12-23-005635-ve32c108727d3.png" %}

We’ve also made performance improvements across the game, so your worlds should run more smoothly in general. The difference can be especially noticeable in large worlds. In one of our largest test saves, the frame rate **nearly tripled** at maximum game speed. New regions should also unlock faster, and the game should load faster overall. We’d love to hear how your worlds run in the new build!

The new build is compatible with older saves, so you can pick up where you left off. And if you decide to start a new game, you'll notice some changes to world generation. We've adjusted the balance of biomes, resources, and towns to make exploration and development more interesting.

We'll keep updating the beta branch, so keep an eye on it if you'd like to follow the changes as they come. For now, you can get a first impression of the build; we'll publish a changelog a little later. And if you run into bugs along the way, please let us know on [Discord](https://discord.gg/voxeltycoon).

## One More Thing

{% include video.html src="/assets/posts/rrr-year-end-update/20261220-1725-36-3871550-v342c1de6f6ba.mp4" %}

We know many of you have been waiting a long time for level crossings. What we learned working on RRR helped us find a way to bring them to the game ahead of the rework. YES, YOU READ THAT RIGHT. **Level crossings are available in the beta build right now!**

The other RRR features we've shown will have to wait for future updates. In the meantime, we hope level crossings give you something new to try in your worlds!

## Happy Holidays!

{% include video.html src="/assets/posts/rrr-year-end-update/14-winter.mp4" %}

It's been a busy year for Voxel Tycoon, and we're glad to finally share how far we've come. Thank you for playing, sharing your worlds, reporting bugs, and sticking with us all this time. Your support means a lot to us 💜

We wish you a cozy holiday season and a happy new year! See you next year! 🎄🚂✨
