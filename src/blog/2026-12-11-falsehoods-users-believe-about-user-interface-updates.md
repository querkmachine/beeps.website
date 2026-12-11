---
title: Falsehoods users believe about user interface updates
date: 2026-12-11
tags: [design, web development, technology]
metadata:
  description: "Or: how I learned to stop worrying and be fine with change."
cssComponents:
  - character
  - blockquote
  - code
  - figure
---

In September, [Mozilla launched Nova](https://www.firefox.com/en-US/blog/new-firefox-design-is-here/), a project that overhauled the user interface of Firefox, as part of a strategic goal to draw in users who had drifted to competing browsers, which included [a new wordmark and mascot](https://rebrandlog.com/rebrand/firefox/) and a (decently well received?) [advert spot ridden with meme royalty](https://www.youtube.com/watch?v=E2AoYIKwJqM).

This change was [telegraphed a few months in advance](https://www.firefox.com/en-US/blog/new-firefox-design/) and [feedback from the public openly solicited](https://connect.mozilla.org/t5/discussions/sharing-more-about-project-nova/td-p/125996) during the development process and multiple public betas.

Of course, once it actually launched, people were quick to talk about how much they _hated_ it. Some went as far as to vocally complain about tiny changes, like [the addition of a history icon to history entries](https://www.reddit.com/r/firefox/comments/1wux8vi/comment/pdagg0y/).

This discussion quickly devolved into some people harassing and posting insults at the designer behind the change, who had gone above his job description to provide context on why the changes were made.

This month, [Mastodon 5.0 launched](https://blog.joinmastodon.org/2026/12/mastodon-5.0/) with a lightly overhauled user interface, in response to research that found prospective users were confused by the old interface and Mastodon’s numerous post settings, and a strategic goal to surface features more unique to Mastodon that were otherwise buried in parts of the user interface.

Like Firefox Nova, this change was [telegraphed months in advance](https://blog.joinmastodon.org/2026/08/5.0-laying-the-foundation/) and [feedback was openly solicited](https://community.joinmastodon.org/c/app-feedback/ux/6), at least some of which was [taken on board and directly addressed](https://blog.joinmastodon.org/2026/10/5.0-a-closer-look/).

And like Firefox Nova, once it launched, there was an outcry from people who _hated_ it. Some users went so far as to harass Mastodon’s head of design, maliciously interpreting her portfolio of work and writing about the redesign.

Some spread conspiracy theories that the Mastodon project had been given a sizeable donation on the explicit condition that they change their UI, for reasons no one can offer a cognisant motivation for.

As a critter who works in the UI/UX design space, this kind of discourse is _exhausting_. I’ve even seen similar vitriol in response [my own work](https://beeps.website/blog/2025-06-25-the-not-quite-new-govuk-brand/), though thankfully that didn’t devolve into online insults. Not direct insults, anyway.

So, to save me repeating it all in 300 character chunks for the upteenth time, a list of things people often fail to think about when user interface changes appear in a piece of software.

---

Right into it, point the first, **organisations don’t spend a bunch of money and resources doing UI overhauls for laughs.** There are always reasons for them, which unless the organisation (or intrepid critters with blogs) tell you about, you will likely never hear about.

Common reasons are:

- User research, market research or user testing have identified problems with the user interface, and they’re systematically trying to fix them.
- The existing UI has accumulated sufficient technical and design debt that doing a soft ‘start over’ is easier than fixing the current one.
- The existing UI is unsuitable or too inflexible to accommodate new features currently in the pipeline.

It’s not terribly unlikely that, by the time a UI team have gotten the budgetary and resource sign offs to perform an overhaul, all of the above are true and have been for some time.

It’s true that in profit-making organisations, the impetus for those changes might be in the interest of profit margins, rather than users, that’s why [dark patterns](https://deceptive.design/) exist, but that isn’t going to be the case for non-profits. They have no reason to implement changes liable to alienate existing users unless there is firm evidence that the changes are needed to better support a wider group of people.

---

This might be hard for some of you to hear, but **the people who complain are (almost) always a tiny minority of users**. A loud minority, but a minority nonetheless.

And that’s where the cost-benefit calculus, whatever you want to call it, comes in.

If a change has been made, enough people have determined that the benefits of making the change (be they tied to user research findings or long-term strategy) outweighs the ire that will come from that minority of users.

Just because a change may not be to your liking, doesn’t mean it’s a bad change, it might just be in aid of people who aren’t you.

---

One analogy that has been brought up to me is that UI changes feel ‘like someone snuck into my house and remodelled things whilst I wasn’t looking’.

I don’t like this analogy very much because, unless you’ve gone through the effort of running your own platform or building your own software, **this is not your house, you’re a tenant in a house share**.

The interfaces you are using aren’t yours and yours alone; you share them with thousands, maybe even millions, of people.

You shouldn’t go into these things assuming every decision your ‘landlord’ makes is going to be centred solely around you, or that you’ll never be required to compromise your personal comforts to accommodate the comforts and needs of a different housemate.

If a new housemate moves in with a severe nut allergy, your response should be to stop bringing nuts into the house, not telling that person to fuck off and live somewhere else.

---

In the Firefox and Mastodon examples above, both redesigns had the explicit goal of better accommodating new or returning users: people who have either not used the platforms before and aren’t familiar with how they work, or people who had previously used them and stopped for some reason.

This leads to a lot of presumption that the people ‘in charge’ don’t care about existing users and are only chasing growth metrics or something similar.

That... isn’t quite right, but it isn’t quite wrong either. Part of it is that cost-benefit calculus again, but there’s usually much more nuance involved than that.

---

> Old Thing wasn’t difficult to use or understand! I liked it! Everyone I see talking about New Thing hates it!

It wasn’t difficult for _you_ to use, because you had already gone through the friction of learning and become comfortable in how Old Thing works.

The people you see dunking on New Thing? Also already gone through the friction of learning and becoming comfortable with Old Thing.

**You, the existing user, are the subject of [survivorship bias](https://en.wikipedia.org/wiki/Survivorship_bias).**

The people who found Old Thing difficult to use and understand gave up and left a long time ago. That’s why you don’t hear their voices in the discourse about New Thing.

And just because they gave up before doesn't mean they won't come back if New Thing appeals to them. They were interested before, they can be interested again.

When a UI change seems to be oriented towards new or inexperienced users over existing, experienced ones, it’s seeking to reduce the early friction that caused others to leave.

Can this create friction for experienced users? Yes. But an experienced user has already gone through the majority of the friction. They know what the system is capable of, where things are, how they’re labelled, and what they can do with it. Their friction is only in acclimating to what has changed. It's a molehill that, with a little bit of time and patience, will be flattened.

New users have none of that. They need to learn everything from scratch. Their friction is a mountain, and the only thing we can do as UI folks is try to make that mountain less steep for every single user still to come.

---

And now for Donald Trump’s least favourite concepts: accessibility and inclusion.

In technology, these terms are typically interpreted to mean things like users of screen readers and people from social minorities.

Those people are important, of course, but these terms also include **people with low technical literacy and low technical capability**.

A tech literate user will know there’s a settings panel they can dig into, they know there’s a bunch of hidden options in `about:config`, they might even have the capability to use userstyles and userscripts to further tweak their experience. Even if they don't know those things, they probably know how to find out.

Someone with low tech literacy doesn’t necessarily know those things exist, let alone how to use them.

Creating a user interface that is simple and easy to use accommodates these users better. That interface being the default experience is effectively a requirement because it’ll be the _only_ experience a user with low tech literacy will have. If they can’t use that, they can’t use the system at all.

The benefits for users with low technical capability are fewer, but still exist. A simple interface is (usually) a less resource-intensive interface, making it more suitable for use on older devices and slower internet connections.

And yes, a simpler interface can often be better for screen reader users too.

{% character character="ash", variant="thinking" %}
I use the word 'simple' here to really mean uncluttered, easy to use, not blasting the user in the face with complex functionality from the moment they first open a page.

{% figure caption="Mastodon 4's post composer is one of the first things you see as a new user, featuring 25+ buttons (several of which lack visible text labels), 7+ text inputs, 4 popovers, 2 dropdown inputs, 2 character counters, 2 things that look like radio buttons but aren't, 2 filterable selection lists, 2 non-filterable selection lists, a modal dialog, and the thing that lets you choose an images's crop focus that no one ever uses." %}
{% image "/images/mastodon4composer.png", "A collage of screenshots from Mastodon 4's composer UI." %}
{% endfigure %}
{% endcharacter %}

---

Many folks ask why UI changes can’t simply be implemented using opt-in/out toggles, or with some mechanism to retain an old UI indefinitely.

The short answer to that is ‘effort’, and the very slightly shorter answer is ‘money’.

Keeping older versions of a user interface around indefinitely, even small parts of one, means maintaining it indefinitely.

Maintaining it indefinitely means having to account for it in in every new feature, every bugfix, and every release. It means slowing down the entire development process, making work more laborious for maintainers and harder for new contributors to get involved. It means your attack surface by malicious actors is larger than it needs to be.

And for what? So that this tiny, loud minority can use the exact same feature as everyone else but have it look a little different?

That just isn’t something that non-profit and volunteer-driven projects can afford, in both money and in developer goodwill. It’s the cost-benefit calculus.

{% character character="ash", variant="tongue" %}
You know what would make that easier and more cost effective, though? Getting generative AI to do it.

[I don't want them to do that](https://beeps.website/blog/2026-10-02-ai-will-kill-open-source/), and I'm pretty sure you don't want that either.
{% endcharacter %}

It’s absolutely possible for a project to have hotswappable user interfaces, like phpBB (remember phpBB?) but they need to be built with that in mind, which again, is effort and money that’s hard to prioritise when more pressing concerns exist.

And perhaps crucially, phpBB doesn’t maintain multiple user interfaces. They make one theme. If you choose to use a different one, keeping it updated with new features and bugfixes is entirely on you.

Also having toggles doesn’t even work because that’s exactly what Firefox did and people are still mad about it. ¯\\\_(ツ)\_/¯

---

This isn’t all pure speculation on my part.

I _know_ people who have stopped using services like Mastodon and Cohost because they found the user interface too difficult to use.

I _know_ people who are millennial and zoomers with low tech literacy skills.

I _know_ people who would prefer to switch to libre and decentralised software, but consider the friction of doing so too high (hell, I’m probably one of those people when it comes to some things, that’s why my gaming computer still runs Windows).

Don’t get me wrong, **enshittification is very much a thing** in profit-driven organisations. It’s entirely understandable why some people might have developed a Pavlovian response to change as an omen of worse yet to come, but you shouldn’t assume that _every_ decision a software project makes is done with malicious intent, _especially_ in open source projects.

And for the love of god, **don’t harass designers for doing their jobs**. [I don't know how to explain to you that you should care about other people.](https://www.huffpost.com/entry/i-dont-know-how-to-explain-to-you-that-you-should_b_59519811e4b0f078efd98440) If you’re a reasonable enough person to not shout insults at a supermarket cashier, you should be capable of not slinging insults at UI designers over the internet. (Yes, even the ones not directly @-ing them.)

---

Will this post change any minds? Eh, probably not.

Have I forgotten some things? Probably.

Is your sense of grief about [new thing] valid? Of course. Friction is still friction, but [friction is also necessary sometimes](https://dair-community.social/@alex/116851811681183163).

But hopefully, hopefully, having some context of the whys and the hows is enlightening to those of you who aren’t familiar with the world of UI design and development. New perspectives and all that.
