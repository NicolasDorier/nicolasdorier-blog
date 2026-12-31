+++
title = "2026: A Maintainer's Burnout"
date = 2026-12-31T23:20:27+09:00
description = "After releasing BTCPay Server 2.5.1 just before Christmas, I took a break, exhausted and hollow. The very sight of GitHub disgusted me."
image = "/images/maintainers-burnout.webp"
images = ["/images/maintainers-burnout.webp"]
toc = false
+++

2026 has been an exhausting year for me as an open source maintainer.

The exploit of BTCPay Server in August was traumatic. My conscience is clear, as we did everything in our power to prevent this and protect our users. But it wasn't enough. This exploit ruined some businesses. I still think about it often. It kept me up at night.

Some developers would dream of getting paid to work on open source the way we do. I wish you every success. But in Bitcoin, where mistakes can ruin people's lives, heavy is the burden.

Being an open source maintainer is a long-term commitment to your project. You may want to do many other things, but when users depend on your work, they become the priority and you have duty to be there for them when things go wrong, as they always do, with potentially devastating consequences when you work on Bitcoin.

It's a very fulfilling role, though. I wouldn't trade it for a 9-to-5 job.

It's like having kids. If you're a parent, you've probably already caught yourself secretly thinking: "Damn, my life is miserable now. Best decision of my life. I want to do it again!"

Life isn't meant to be easy but fulfilling.

This is even more important now, when code is so cheap, the value of a project lies more than ever in the reputation and dedication of its team. Duty and commitment is more important than idea and execution.

In November, I was on the verge of throwing in the towel and rage-quitting Bitcoin development. I only calmed down when I learnt that the vulnerability exploited in November was the very one we'd fixed in August, and that it only affected people who hadn't updated.

Since September, my life has mostly consisted of going through hundreds of reports (soon thousands?) submitted by people scanning the code. While a few reports were actually important, 98% of them are about corner cases nobody cares about, are largely harmless, are too difficult to exploit, or are just duplicates. This goes for NBitcoin and NBXplorer as well as BTCPay Server.

I've burnt myself out going through them all, fixing issues just to get the report count down every day. All the while making sure the fixes don't introduce more problems than they solve.

Scanning and fixing isn't the hard part. Understanding the issue, deciding whether it's worth your attention and making sure the fix doesn't break something even more important is the hard part.

Sometimes, even after days of trying to salvage a feature, I still couldn't make sense of the proposed fix. I had no choice but to rip the whole feature out. (In case you were wondering why I dropped support for Payjoin.)

Sometimes, the fix reveals a fundamental architectural weakness that needs to be addressed across the board rather than patched in one place.

I was focused on getting that damn report counter down. Often dealing with a report I didn't care about, filed by someone who didn't care, about a bug nobody would ever see, in a feature nobody used.

After releasing 2.5.1 just before Christmas, I took a break, exhausted and hollow. The very sight of GitHub disgusted me.

## My resolution for 2027

My resolution for 2027 is to preserve my sanity and make my work as fulfilling as it used to be. I need to care again, and for that, I need to adapt my workflow to this new age.

I'll stop browsing GitHub to keep up with what's going on in the project. Instead, my agent will forward whatever needs my attention to me every morning at 9am.

1. First, it'll check whether you're a **real user** (a known contributor, plugin developer or merchant) trying to solve a problem you **personally care about**.
2. If not, it'll decide whether to bring it to my attention based on its own assessment of the severity of the report, issue or pull request.

Here's what I'll prioritize, in order:

1. Reports rated Critical or High by Anthropic's oss-scanner
2. Reports rated Critical or High by my own agent
3. Merchants
4. Plugin developers with real users
5. Myself, as a user of BTCPay Server
6. Straightforward fixes with no potential downside that my agent considers ready to merge

If you fall into one of those categories and I haven't replied within one working day, please reach out to me directly on X, Mattermost or Signal.

I'll keep adjusting my agent's instructions and environment to figure out how best to focus my attention.

For contributors with commit access: If you're fixing something you don't really care about, or something that doesn't need my attention, don't ask me for a review. Just hit the merge button. I'd rather not see it.

If you don't have commit access and you're trying to build up your open source credentials by fixing random stuff you don't care about, I probably won't even see your pull request unless the fix is straightforward.

## Happy new year!

Before 2026, AI was a cool tool. But 2026 has been a pivotal year, forcing us to rethink things we used to take for granted. My frustration is a healthy sign that I need to change.

As open source developers, we're facing this storm head-on. Our code is out there for anyone to scrutinise, whatever their intentions.

We still have a lot of soul-searching to do. In my case, that means keeping things that aren't worth doing out of my sight in the first place.

Happy New Year, everyone! These may be difficult times, but we're lucky to be alive at a time like this. I feel like my whole life up to this point has been nothing but preparation for what comes next.
