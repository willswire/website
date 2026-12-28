---
title: "Speaking for myself"
description: "My coding projects used to speak for themselves. But now that code is cheap, I think it's more important that I speak for myself."
date: 2026-12-28
---

My coding projects used to speak for themselves. But now that code is cheap, I think it's more important that I speak for myself.

Among my side projects, I have several apps on the App Store, which I perform annual maintenance on each year when Apple holds their WWDC event and announces new frameworks and APIs. For [AFI Explorer](https://afiexplorer.com), one of my most popular applications, I would typically spend 3 to 5 months chipping away at feature updates.

This past summer, my wife surprised me when she said that she noticed my updates to my apps didn't take nearly as long as they had in the past. I made some significant changes for the latest version of iOS, and it was in the midst of some heavy security and feature updates that I experienced the light bulb moment. Code started to feel cheap.

I got some of my summertime back, but I also experienced some negative emotions around losing the craftsmanship, and losing the deep knowledge of APIs. That's engineering, that's science: to try to understand the construction of the reality that we live in, and to explore it.[^1] I began to realize I was missing the exploration. I was missing the chase.

There are three levels of warfare: tactical, operational, and strategic.[^2] My career path has been grounded in the tactical action of writing code, and that pillar had been knocked clean off its base. Now that some of the more tactical implementation details were no longer as expensive, I began to climb the abstraction chain, to figure out if I could find the chase at a higher level. That meant questioning and discovering the truths that exist in more transcendent realms, like philosophy and theology. Those negative emotions didn't go away, though. I was still lamenting the loss of the craftsmanship.

I reached for two books to help me find some tools to navigate this higher level space: John Ousterhout's [_A Philosophy of Software Design_](https://search.worldcat.org/en/title/1411972002) and Pope Leo XIV's _Magnifica Humanitas_. They both contributed really helpful ideas. I really like Ousterhout's understanding of pushing complexity down into a deep module with a thin interface. That has practically been helpful for me, and it's made it into my [skills repository](https://github.com/willswire/skills).

In _Magnifica Humanitas_, Pope Leo writes:

> In one sense, technological innovation can represent human participation in the divine act of creation. Developers, therefore, bear a particular ethical and spiritual responsibility, for every design choice reflects a vision of humanity. Just as the creator of an artistic or literary work must consider the values it conveys, so developers are called to embed values in their projects with due seriousness: with transparency, responsibility toward affected communities and careful attention to ensuring that what is being cultivated is a genuine good. ([111](https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.pdf))

Transparency, responsibility, and careful attention. I think that those three things together are examples of ideals that exist in [Platonic space](https://new.life.com/stories-details/michael-levin-consciousness). As image bearers, made in the image of God[^3] (the _Imago Dei_), human beings have the ability to tap into them in a way that machines never will. Human beings are conductors for the Platonic space, distinct from other created things. That's even more important now, as we navigate guiding the AI systems to implement the code changes themselves.

With some new tools in my tool belt, I had to dive right back down to the tactical level. I worked with another member of my team to create the [Compose Bridge for UDS](https://github.com/defenseunicorns/compose-bridge-uds), so that software development teams could make a [UDS package](https://uds.defenseunicorns.com/) without the need for any Kubernetes knowledge or Helm expertise. We used AI to create it, but the bridge itself is not AI in nature. Using AI to create the Helm chart and the UDS package would have been lossy, and we wanted something deterministic and lossless. I found some irony in that. I had climbed up the abstraction chain, only to come back down and create a bridge for abstractions.

The Compose Bridge was something I built. Linear, the issue tracker, was something I observed. In the late summer our team transitioned from Jira, and every little feature that I reached for was there. There was this anticipatory, user-centered design that I found beautiful, because I felt cared for. I felt prioritized as a user. That confirmed for me that the Platonic ideals of truth and beauty are truly at the center of good software. It also tied back to Ousterhout's idea of powerful functionality behind a simple interface. Other human beings are the epitome of that deep module.

For the first time, I'm starting to realize that the satisfaction I was able to tap into in all of my side projects was really just experiencing the beauty and truth that was built into the code by the human beings themselves. Code never spoke for itself. It was always someone speaking through it. As I navigate the ever changing landscape of software engineering, I need to continue maturing and growing my skill set in this higher philosophical realm. John Calvin wrote that "nearly all the wisdom we possess, that is to say, true and sound wisdom, consists of two parts: the knowledge of God and of ourselves."[^4]

The language I write the code in matters less now. It's always been about the most effective way to communicate the ideals. With the advent of AI, we have a new tool that, if guided correctly, will write a lot of the code for us. But I think the work that we're doing is actually harder. As we move into 2027 and start to use these AI tools even more, it's going to be super important that I first think for myself. And then, in order to leverage these tools, I actually have to speak for myself.

---

**AI use disclosure:** I wrote this post by talking it through with Claude, Anthropic's AI model. It interviewed me by voice and put together a first draft, but that draft sounded more like Claude than like me, so we rewrote it section by section. I said what I wanted to say, and Claude shaped it into sentences. Some of the phrasing is Claude's. It also suggested cuts and looked up sources for the links and footnotes. The stories, the convictions and the final say are mine. It's a human speaking through a tool.

[^1]: "It is the glory of God to conceal things, but the glory of kings is to search things out." [Proverbs 25:2](https://www.esv.org/verses/Proverbs+25:2/) (ESV)

[^2]: See "Levels of Warfare" in [Air Force Doctrine Publication 1](https://www.doctrine.af.mil/Portals/61/documents/AFDP_1/AFDP-1.pdf).

[^3]: "So God created man in his own image, in the image of God he created him; male and female he created them." [Genesis 1:27](https://www.esv.org/Genesis+1:27/) (ESV)

[^4]: John Calvin, _Institutes of the Christian Religion_, 1.1.1.
