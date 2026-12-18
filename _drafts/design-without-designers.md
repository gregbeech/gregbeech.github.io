---
layout: post
title: Design without designers
date: 2026-12-13
tags: [AI, Teams]
author: gregbeech
---

In [The line has moved]({% post_url 2026-10-22-the-line-has-moved %}) and [The production gap]({% post_url 2026-10-27-the-production-gap %}), I wrote about non-engineers crossing into engineering, with our growth lead shipping pull requests and our CEO vibe coding a web crawler. It turns out the line has moved in the other direction too.

We've just rebranded [Jitty](https://jitty.com/), with some fairly big changes to the site. A contract designer worked with us on the new brand colours and logo, and from there we built the rest ourselves. Our CEO designed most of the new homepage, and I designed the new listing page, both working alongside AI. Neither of us is a designer.

What surprised me wasn't that we could produce something passable, though I think the homepage and listing page turned out pretty well. It was how much of the work felt like software engineering.

## Design feels a lot like engineering

As part of the rebrand I reworked a lot of the things on the site I didn't like, which was most of it. The deeper I got into it, the less different it felt from my day job.

A surprising amount of product design comes down to information architecture and consistency. What matters most on this page? What should a user see first, and what can sit quietly further down? What means what? One of the changes I made consistent across the site was using chips only for clickable things and labels for non-clickable ones. Once you settle rules like that, a lot of the actual visual design falls out of them.

Even typography and imagery mostly follow from the same thinking: highlighting what you want to highlight and keeping everything else out of the way. There are plenty of visual rules around spacing, proportions, and type hierarchy that I don't know, and AI knows them well enough to fill in the gap.

The catch is that AI also has visual habits that give it away immediately, such as all-caps eyebrows repeating the heading below them, boxes nested inside boxes, and horizontal lines between every row. Dealing with those works the same way as managing coding agents. You look at the output, figure out what annoys you, and feed it back as guidelines to strip those tics out.

I also suspect engineers have always done more design than we give ourselves credit for. In small and mid-sized companies---and even at Deliveroo scale---designers rarely drew the messy edge cases. You got idealised desktop and mobile renders with flattering photography and tidy text, and engineers made the decisions about poor photos, missing fields, and awkward viewports in code. Working with AI mostly removes the handoff at the front of that process.

Engineers can question the user's mental model too. On our old listing page, the mortgage calculator was designed by a human designer, and it used a two-step wizard followed by a popup showing the cost breakdown. In the redesign I replaced it with a single realtime input, and brought the result together with our existing cost data in a new running costs section on the page. It's simpler and more cohesive, and it came straight out of thinking about how the pieces fit together rather than starting in Figma.

## Where I run out of depth

In [my last post]({% post_url 2026-10-27-the-production-gap %}), I wrote about the gap between a proof of concept and a production system: all the things an engineer knows to worry about that a non-engineer doesn't even know exist. So the obvious question is what I'm missing about design.

I can't fully answer that, because if I could see everything a good designer sees, I'd be a designer. But I can see where I hit the wall, because it's sitting in plain sight on our search page.

I'm pleased with the new homepage and the listing page, which both have the warmer, more editorial feel we were after. The search page is the weak link. Jitty originally grew out of something that looked a lot like "Airbnb, but in purple", and a fair bit of that DNA still sits on the search cards. Worse, the filter bar still sucks. Huge filter bars don't really work anywhere on the web, and neither I nor any AI has come up with a good way to fix ours.

That looks like the boundary of what information architecture and AI can carry on their own. When the problem is presenting structured data cleanly or stripping unnecessary steps out of a flow, engineering instincts and a model get you most of the way there. To be honest, most commercial sites designed by humans end up as Airbnb in their own brand colours anyway, so the everyday bar isn't always as high as people assume.

Where I run out of road is when there isn't a good existing pattern to borrow, or when a dense, utilitarian screen needs to carry the same editorial feel as the rest of the product without becoming harder to scan. I can see the gap on the search page; I just don't know how to close it.

## The arbiter of taste

There's another catch to doing design without designers, which is that a lot of engineers don't have much visual taste. Neither do plenty of other people who are now shipping UI changes with AI.

Before AI, that problem announced itself straight away, because an engineer with no taste built something obviously ugly and everyone agreed it needed help. With AI, the output looks polished enough to pass a casual eye test. Everything lines up, the padding is tidy, the brand colour is in the right places, and yet the whole component sits in boxes-in-boxes with all-caps eyebrows and looks nothing like the rest of the site.

> TODO: Add a mocked-up before/after example here showing the classic AI visual tics (eyebrows, boxes-in-boxes) and how correcting them without a written guide tends to swing into a different set of tics (such as hairline dividers everywhere and overusing the serif font).
{: .prompt-warning }

Because I did a lot of the rebrand, I've somehow ended up as the de facto designer, giving feedback on other people's UI work. Without a designer on the team, someone becomes the arbiter of taste, and it feels slightly weird that it's me.

Part of that is my own fault, because I haven't consolidated everything into a proper design system and style guide yet. The rebrand is still settling, and tidying up the myriad button styles, label styles, and small inconsistencies across the site has needed far more attention than the initial redesign did. That work really *is* engineering: paying down debt and encoding decisions into shared components and written rules, so an agent can catch a rogue button style or an all-caps eyebrow before a human has to look at it.

Still, a style guide only enforces rules you've already written down, in the same way a code review skill only catches the mistakes you've already seen. Somebody still has to decide what goes into it, when to bend a rule, and when a page follows every guideline and still feels wrong. If there isn't a designer, that job falls to whoever cares most.

## What is left for design

In [The line has moved]({% post_url 2026-10-22-the-line-has-moved %}), I argued that you can no longer build a career just turning tickets into pull requests, because writing code stopped being scarce. The design equivalent---turning product specs into standard wireframes and mockups---looks like it's heading the same way.

There's a hopeful side to that, just as there is for engineering. If designers aren't spending most of their week mocking up routine screens, they finally have room for the problems they rarely had time to tackle: unsolved interaction problems like our filter bar, keeping the whole journey coherent across pages, and setting the visual direction and guardrails everyone else works inside.

It also makes me think about user research, which feels more necessary than ever. What I like on a page isn't the same as what real users like, and the numbers are the real tell. Some of that is iterative behavioural optimisation rather than design. We tried a mini-map on our search page, saw that it got people playing with the map instead of clicking into listings, and changed it because that wasn't the behaviour we wanted. Analytics catch that sort of thing well enough.

What analytics don't tell you is *why* people were reaching for the map in the first place, or what confuses someone who doesn't stare at your product every day. When everyone on the team can design and ship so much more, it's even easier to build the wrong thing quickly. Working out what people actually want and understand still needs real humans being asked questions, mostly by real humans.

I'm still not sure what the future of design looks like, or where it's needed most. I suspect small teams will hire fewer designers, and hire them later, while asking much more of the ones they do hire. The search page is proof enough that I'm still missing a big chunk of what good designers bring.
