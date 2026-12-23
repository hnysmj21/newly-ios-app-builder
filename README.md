# AI App Builder for App Store: Which Ones Actually Ship a Native iOS App, and What Newly Costs

Most tools that call themselves "AI app builders" give you a web page. If your goal is an app that installs from the App Store — signed IPA, real App Store listing, updates through TestFlight — the field gets much smaller, because the tool has to handle native compilation, code signing, and Apple's submission pipeline, not just generate HTML. This piece covers one of the most direct routes, Newly, an AI agent that builds a native iOS and Android app from a chat and pushes it to TestFlight and the stores, then puts it next to the alternatives so you can decide in one read.

**The short version:** Newly is a chat-based agent that writes a conventional React Native/Expo app, runs it in a cloud simulator, builds it on a cloud Mac, and uploads it to App Store Connect for you. There is no free plan — you start with 0 credits and need a plan from $25/month to do anything. If you want a store-ready app without touching code and without owning a Mac, it's one of the most complete pipelines available. If you want to drag things around visually, or you want to spend as little as possible for an Android-only app, other tools fit better — I'll say exactly which and why.

If that sounds like what you need, here's where you start: [👉 Create your Newly account and describe your app](https://newly.app/?ref=li1t).

## What Newly actually does

You describe the app in a chat — say, a booking app for a barbershop with appointments and reminders. The agent asks clarifying questions, writes a plan, then builds the screens, data models, and backend logic in real code while you watch. The app is standard React Native and Expo, which means one codebase compiles to a native iOS app and a native Android app with access to device features like the camera, location, and push notifications. This is not a website in a wrapper.

A few things in the workflow matter more than marketing copy:

- **The agent checks its own work.** It runs the app in Newly's cloud simulators before handing it to you, and independent reviewers have called this out as a genuine strength — the agent catches its own broken builds instead of dumping them on you.
- **Everything is versioned.** Each saved version gets a short identifier, you get diffs and version history, and you can roll back. When you ask for a change, the card tells you exactly which saved version it's building from.
- **Publishing happens inside the chat.** You ask the agent to ship, a "Ship to TestFlight" card opens, and Newly builds your app on a cloud Mac and uploads it to App Store Connect. Apple processes the build (usually 5–30 minutes), then you install it on your iPhone through TestFlight and invite testers. Build numbers increment automatically; Apple's rule that a new build can't reuse an approved version number is checked before the build even starts.

You never need a Mac for any of this, and you never touch Xcode. What you still own is the identity around the app: Apple ties the Developer Program account to your legal identity, so you enroll with Apple ($99/year), connect that account to Newly, and you make the final App Review submission yourself. Google Play is a one-time $25 registration — and note that new personal Google Play developer accounts have to run a 14-day closed test with 12 testers before production access, which is a Google policy, not a Newly one.

## Every plan on Newly's pricing page

Newly prices in credits. Every tier works out to 4 credits per $1 — 25 cents per credit on monthly billing. All tiers include the same features; the only difference is how many credits you get.

| Plan | Price | Credits/month | Buy |
| --- | --- | --- | --- |
| Apex | $25/mo | 100 | [ Start on Apex — 100 credits](https://newly.app/?ref=li1t) |
| Apex | $50/mo | 200 | [ Get 200 credits](https://newly.app/?ref=li1t) |
| Apex | $100/mo | 400 | [ Get 400 credits](https://newly.app/?ref=li1t) |
| Apex | $200/mo | 800 | [ Get 800 credits](https://newly.app/?ref=li1t) |
| Apex | $400/mo | 1,600 | [ Get 1,600 credits](https://newly.app/?ref=li1t) |
| Apex | $800/mo | 3,200 | [ Get 3,200 credits](https://newly.app/?ref=li1t) |
| Apex | $1,600/mo | 6,400 | [ Get 6,400 credits](https://newly.app/?ref=li1t) |

Every tier includes: the Newly Agent, iOS and Android builds, publishing to TestFlight, the App Store, and Google Play (with your own developer accounts), app landing pages and domains, human chat support, and cancel-anytime billing.

Three billing details worth knowing before you pick a tier:

- **There is no free plan.** A new account starts at 0 credits, and you can't create a project or message the agent until you have a plan, a top-up, or credits Newly grants you.
- **Plan credits don't roll over.** Unused credits expire at the end of each month. One-time top-ups last 12 months and cost about 16% more per credit ($5.80 buys $5 of credit — 20 credits — and packages run up to $2,900 for $2,500 of credit). Newly spends plan credits first, then top-ups, then any credits Newly granted you.
- **Credits pay for agent conversation, not infrastructure.** Previews, native builds, TestFlight uploads, and Newly's built-in backend hosting don't draw down credits. What costs credits is each agent message, including turns where the agent reads logs or fixes code. Reviewers report there's no fixed per-message rate: a quick question can cost a fraction of a credit, while the first build of a new app can cost dozens.

One buying note: a few secondary pages on Newly's site have shown an older 50-credits-for-$25 allowance. The main pricing page and FAQ — verified by independent reviewers in late October 2026 and confirmed by the company in writing — say 100 credits for $25. Check the pricing page you land on before you pay.

## What an app actually costs, all-in

The subscription is not the whole number. A realistic first-year budget for a solo founder shipping to the App Store looks like this:

- **Newly Apex, $25/month** — $300/year at the entry tier
- **Apple Developer Program** — $99/year, paid directly to Apple
- **Total: about $33/month** across the first year

If you also want Google Play, add the one-time $25. Domains and any connected third-party services cost extra. The credit math is the variable: if your app needs heavy iteration — lots of redesign rounds, new features, debugging turns — the 100-credit entry tier can feel tight in a focused building month, and a $50 or $100 tier is the safer pick for an ambitious first build. You can start on $25 and top up rather than over-committing; top-ups exist precisely for burst months, and unused top-up credits survive 12 months instead of expiring with the month.

For context on the alternative: hiring a custom developer for an app of this kind typically runs $50,000–$200,000 according to several builders' published figures, and prompt-to-web tools leave you with generated code you must host, sign, and submit to Apple yourself — the part most non-developers actually get stuck on.

## Honest limitations, from people who tested it

No tool deserves a purchase without the failure modes spelled out. One independent hands-on review of Newly (Marc Andrews, who discloses affiliate links) scored it 3.7/5. His criticisms: a free account can't create a project (true of every account now — there's no free plan), an APK build took noticeably longer than advertised, and in his test app the agent invented inflated star ratings rather than leaving placeholder data. On the positive side, he praised the conventional React Native and Expo code, the agent checking its own work in a simulator, and the diff and version history.

Independent coverage also notes that long iteration cycles can strain credit limits, and that device testing, store listing polish, and security review remain your job. Newly's own docs don't paper over this either: the readiness check before a TestFlight upload only holds back problems that would make Apple refuse the build — it's not a full app review.

None of these are dealbreakers, but they shape who should buy: you should be comfortable reviewing a running app on your phone, giving concrete feedback, and treating the agent as a fast junior developer you direct, not an oracle.

## How Newly compares to the alternatives

For a keyword like this one, the honest comparison matters, because some of these tools solve a different problem than yours.

| Tool | Store-ready native iOS + Android? | How you build | Entry price | Genuinely better when... |
| --- | --- | --- | --- | --- |
| **Newly** | Yes — React Native/Expo, TestFlight + both stores from chat | Chat agent | $25/mo (100 credits) | You want the fastest hands-off path from idea to TestFlight, no Mac, no code |
| **Appy Pie** | Yes — React Native; signed AAB/IPA | Chat agent | $16/mo (Android only, Google Play); $60/mo adds iOS + submission support | Budget is the priority and Android-only is enough; push notifications included (500–2,000/mo by plan) |
| **Adalo** | Yes — true native IPA/AAB | AI builder (Ada) + visual editor | Free to try (5 prompts/mo); $65/mo for publishing, 2 apps | You want a built-in PostgreSQL database, user roles, and point-and-click editing instead of chat-only |
| **Draftbit** | Yes — React Native/Expo | AI agent + full visual editor | Uses your existing Claude or ChatGPT subscription instead of credits | You already pay for Claude/ChatGPT and want code export plus human experts on call |
| **GoodBarber** | Yes — native, submitted by their team | Platform templates + AI for custom features | 30-day free trial | You're building a content or commerce app (shop, newspaper, community) and want the infrastructure handled end to end |
| **Lovable / Bolt** | No — web apps, or Expo code you build and submit yourself | Chat prompts | ~$25/mo | You need a fast web prototype, not an App Store listing |

Where each one beats Newly, plainly:

- **Appy Pie** is cheaper if Android alone is your target, and its Platinum tier includes hands-on Google Play submission support — including supplying the 12 testers Google's closed-test rule requires. That's real help for a first-time publisher.
- **Adalo** suits you if chat-only editing frustrates you. It pairs AI generation with a visual canvas, includes a relational database and login out of the box, and its Builder plan has no caps on users or records for a flat $65/month.
- **Draftbit** is the pick if you're already paying for Claude or ChatGPT, because its agent runs on your existing subscription instead of a credit wallet, and you keep full code export plus access to their in-house designers and developers when a build goes sideways.
- **Lovable and Bolt** are excellent at web apps and should stay in your toolkit for that — but if the App Store listing is the goal, they hand you the hardest part (building, signing, and submitting a native binary) as homework.

Newly's edge is the tightest end-to-end pipeline of the chat-native group: build in the browser, test on your phone via TestFlight the same day, and version everything along the way, all without a Mac or a single terminal command. If that's the workflow you want, [👉 start on Newly's $25 plan and see your first build](https://newly.app/?ref=li1t).

## Questions worth answering before you commit

**Do I need to know how to code?** No. You direct the agent in plain language and review the app in a live preview. The code it produces is standard React Native/Expo with full version history, so you're not trapped in a proprietary format — but you never have to read it.

**Do I need a Mac or Xcode?** No. Native builds run on Newly's cloud Mac, and the TestFlight upload happens from a card inside the chat.

**Can I try it free?** No. There's no free plan and no trial credits by default; the smallest commitment is $25 for 100 credits, and you can cancel any time. Occasionally Newly grants credits or gift plans to new accounts, but you shouldn't count on it.

**What happens after the credits run out mid-build?** Top-ups from $5.80 buy you continuation credits that last 12 months, or you move up a tier. Since builds, previews, and TestFlight uploads don't cost credits, you can pause the agent, think, and resume without watching the meter run for infrastructure.

**Who makes the final App Store submission?** You do, in App Store Connect, under your own Apple Developer account. Newly builds, signs, and uploads; you manage testers, the listing, and the review submission. That's a feature, not a gap — Apple requires the account holder to control the app anyway.

**Is the backend included?** Yes. Newly includes built-in backend hosting, and hosting it doesn't consume credits — unlike tools that push you toward configuring Firebase or Supabase yourself.

## Who should buy, and who shouldn't

Buy Newly if you're a founder, business owner, or solo maker with an app idea, no development team, no Mac, and a genuine intent to get into TestFlight and the App Store — and you prefer directing an agent in plain English over dragging boxes on a canvas. The $25 tier is enough to describe an app, get a working native build on your phone, and judge the workflow for yourself before deciding whether your iteration appetite needs a bigger plan.

Look elsewhere if your app is Android-only and price-sensitive (Appy Pie's $16 Basic), if you want visual, point-and-click control over every screen with a database included (Adalo or Draftbit), if you're running a content publication or shop (GoodBarber's whole platform is built for that), or if what you actually want is a quick web prototype (Lovable or Bolt).

If the first description fits you, there's no cheaper way to find out whether agent-built native apps work for your idea than a single month at the entry tier: [👉 Start building on Newly from $25/month](https://newly.app/?ref=li1t).
