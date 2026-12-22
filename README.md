# Best AI App Builder 2027: What Newly Actually Costs, What It Builds, and When to Pick Something Else

Most "best AI app builder" articles rank by whatever the author found easiest to test. That's why they disagree. The question that actually decides your purchase is different: where will your app live — a browser tab or someone's home screen — and what will it cost by the time real users, store review, and a second change request show up. I'll answer both for [👉 Newly](https://newly.app/?ref=li1t) and for the tools it usually gets compared against, including the details each one buries in a FAQ.

One disclosure up front, because you'd find it anyway: the Newly links on this page are affiliate links, and I earn a commission if you subscribe through one. That's exactly why this page leads with what most affiliate reviews skip — no free plan, monthly credit expiry, a slow first APK build. A reader who buys the wrong tool asks for a refund; a reader who buys the right tool renews. Both of us are better off with the second outcome.

## The short answer

If you want a real iPhone or Android app — something that installs from TestFlight, sits on the home screen, and can reach the App Store and Google Play — and you don't write code, Newly is one of the most direct routes available. You describe the app in chat, an agent builds it as a conventional React Native + TypeScript project on cloud iOS and Android simulators, and the pipeline takes it to TestFlight and the stores. You own the generated code.

Pick something else if any of these describe you: your app is web-only, your team thinks in Flutter, you refuse to pay before trying a tool, or what you actually need is a client portal with logins and permissions. Details on all of those below.

## Every plan, in one table

Newly has no free plan. A new account starts with 0 credits, and the agent won't build anything until your balance is positive. Every tier carries the same feature set — the Newly Agent, iOS and Android builds, publishing to TestFlight, App Store and Google Play (with your own Apple Developer and Play Console accounts), landing pages and domains, human chat support, cancel anytime. The only variable is credits per month, and every plan gives 4 credits per $1 — 25 cents per credit on monthly billing.

| Plan | Price / month | Credits / month | Per credit | Subscribe |
| --- | --- | --- | --- | --- |
| Apex — 100 | $25 | 100 | 25¢ | [ Start on the 100-credit plan](https://newly.app/?ref=li1t) |
| Apex — 200 | $50 | 200 | 25¢ | [ Get 200 credits a month](https://newly.app/?ref=li1t) |
| Apex — 400 | $100 | 400 | 25¢ | [ Get 400 credits a month](https://newly.app/?ref=li1t) |
| Apex — 800 | $200 | 800 | 25¢ | [ Get 800 credits a month](https://newly.app/?ref=li1t) |
| Apex — 1,600 | $400 | 1,600 | 25¢ | [ Get 1,600 credits a month](https://newly.app/?ref=li1t) |
| Apex — 3,200 | $800 | 3,200 | 25¢ | [ Get 3,200 credits a month](https://newly.app/?ref=li1t) |
| Apex — 6,400 | $1,600 | 6,400 | 25¢ | [ Get 6,400 credits a month](https://newly.app/?ref=li1t) |

The signup flow currently walks you through the $25 and $50 tiers first; the full ladder comes from Newly's billing docs. Annual billing takes roughly 20% off — the $25 tier has been listed at $240 a year — but credits still arrive and expire monthly, so the discount buys a cheaper rate, not a bigger bank. Confirm the exact figure for your tier at checkout.

**What credits buy, and what they don't.** Agent messages are the billable unit, and Newly doesn't publish a fixed rate per message. Reviews that tracked spending describe a quick question costing a fraction of a credit and the first build of a new app costing dozens. The things that bill you on other platforms — previews, native builds, TestFlight uploads, Newly's built-in backend hosting — reportedly draw nothing from the balance. Unused plan credits expire at the end of each month. They do not roll over.

If you run dry mid-project, one-time top-ups run from $5.80 for $5 of credit (20 credits, about 29¢ each) up to $2,900 for $2,500 worth. They cost roughly 16% more per credit than plan credits, last 12 months, and only get spent after your plan credits run out. Newly sometimes grants free credits or a gift plan — gifts need no card, work only on accounts without a plan, and their links expire after 30 days.

One billing quirk to know before you invite teammates: only the organization owner can buy credits or change the plan. Admins can manage projects and people but see no Billing option at all.

## What you're actually buying

The code is the part worth understanding before you compare prices. Newly doesn't generate a proprietary runtime you're stuck renting — projects come out as standard React Native and TypeScript that any developer can open in an editor and keep building. An independent reviewer who scored it 3.7/5 highlighted exactly this: conventional Expo-based code, an agent that checks its own work in a simulator before reporting back, and diff and version history so you can see what each message changed.

The agent also behaved more carefully than most in one specific test: when the reviewer's own brief contained an ambiguous figure ("2,500 a month" with no currency), Newly flagged it and refused to guess rather than silently filling in an answer. Small thing, but it tells you what the agent does with uncertainty — and in an app that displays numbers to real users, that matters.

## The catches, stated plainly

**There is no free way in.** No trial credits, no free tier, no free project. That's the single biggest difference between Newly and every tool with a generous free plan, and it's a hard filter: if you won't pay before seeing output, this isn't your tool.

**Credits expire monthly.** Buy a big plan and go quiet for three weeks, and most of that month's credits are gone. Frequent short sessions suit the model better than occasional marathons.

**First builds can be slow.** The same reviewer timed an APK build at 35 minutes and 38 seconds against a marketed 2–5 minutes — 13 minutes queued, then compile time. Later iterations are faster than a first build, but budget a coffee, not a minute.

**Apple publishing asks for your Apple ID and password.** To publish to TestFlight, Newly's web form requests your Apple credentials, states the pair is used once to create an App Store Connect API key and never stored, lists every object it will create in your Apple account, and offers a "use your own Apple key" alternative. If handing over a password to any web form makes you uneasy, take the API-key route or handle submission yourself.

**Spot-check what the agent invents.** That same reviewer caught Newly's agent inserting inflated star ratings into a test app. Any AI builder can embellish; Newly isn't exempt. Review anything that displays numbers before users see it.

Also worth noting: Newly's billing docs don't spell out a refund policy, so treat your first month as the trial you're not getting for free.

## When a different builder is the better call

No affiliate links here — these are just the honest forks in the road.

**Your app is a web product.** Lovable is the most polished web-app builder, with a free plan granting 5 build credits a day capped at 30 a month, paid plans from about $25 a month, and GitHub sync on every tier. Its mobile support is still beta. v0 by Vercel is the pick if your team already lives on Next.js.

**You want to try before paying anything.** Bolt.new has the most generous free tier in this space — a million tokens a month, hosting, unlimited databases — and Pro costs $25. The trade-off: the build runs in your browser, and mobile builds happen on your own computer through Expo's EAS CLI, meaning you handle certificates and store submission yourself.

**You want build, hosting and shipping in one workspace, iOS only.** Replit's Agent does all three; Core runs $20 a month, and the Launch flow uploads to App Store Connect and TestFlight. Google Play isn't documented as a route yet.

**You want fully native Swift and Kotlin.** Rork generates SwiftUI and Jetpack Compose apps, submits to TestFlight and the App Store for you, and runs Pro at $20 a month for 100 credits. Its free plan is design-only.

**Your team thinks in Flutter.** FlutterFlow puts a visual editor over real Flutter code; the Basic plan at $39 a month unlocks both store deployment and code export.

**You're building a client portal or internal tool, not a store app.** That's a different category entirely. Softr has a genuinely free tier, handles permissions and user groups on the first build, and connects to Claude or ChatGPT; Glide suits spreadsheet data; Bubble gives designers the most front-end freedom. None of these publish to the app stores, which is the point.

## What the first year actually costs

Budget three line items, whichever builder you choose. Newly itself: $300 on monthly billing, or $240 on the annual rate for the 100-credit tier. Apple's Developer Program: $99 a year. Google Play: $25 once. Two store-side surprises catch first-timers: new personal Google Play accounts must run a closed test with at least 12 testers opted in for 14 consecutive days before production access — pad two weeks into your timeline — and Apple reviews every submission, so give the reviewer a demo account, and if people can create an account in your app, let them delete it inside the app too.

## Questions people ask before paying

**Is there a Newly free plan?** No. New accounts start at 0 credits, and you need a positive balance before creating a project or messaging the agent.

**Can I leave with the code?** Yes. Projects are standard React Native + TypeScript you own and can run anywhere — no proprietary runtime, no lock-in clause.

**Will Apple approve an AI-built app?** AI-built apps go through the same App Review as anything else. What gets rejected is a repackaged website with no real features; what gets approved is an app that does something.

**Who on my team can buy credits?** Only the organization owner. Admins and members can't see Billing at all — plan your purchasing accordingly.

**What happens when I run out of credits mid-build?** Buy a top-up; it takes effect immediately and gets spent after your remaining plan credits.

## The verdict

The 2027 question isn't "which AI builder is best" — it's "which one matches where my app lives." For a web dashboard, that's Lovable or v0. For a free first taste of vibe coding, Bolt. For a client portal, Softr. But if the deliverable is a native iPhone or Android app, built from plain English, with code you own and a working path to TestFlight and both stores, Newly does the most of that journey for you — and the price of entry is knowing, before you click, that it starts at $25 with no free tier and monthly credit expiry.

If that trade makes sense for what you're building, [👉 start on Newly's 100-credit plan](https://newly.app/?ref=li1t) and spend your first credits on the smallest version of the app you'd actually ship. You'll know within a build or two whether the agent fits how you work — and since the plan is cancel anytime, the honest experiment costs less than most people spend finding out the hard way.
