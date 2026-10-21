<!--
MAINTAINER NOTE — not for the client. This file is the single source for Simran's Sunday
progress email, so it must stay in plain English: outcomes, not mechanics. No file/class names,
no code, no build/release jargon (those go in docs/PROGRESS.md). Update it as part of "done":
whenever a build is released, a phase item closes, a decision lands, or we hit a blocker.
Newest week at the top. Keep the "What we need from you" AND "What's coming" sections current —
between them they are the most useful part for the client. "What's coming" is high-level pointers
only, in rough order, and carries NO dates: this file has never promised a date and must not start.
Move an item out of it and into a week the moment it ships.

STANDING RULES FOR THE WEEKLY EMAIL (set 3 August 2026, apply every week from now on):
- Recipients: Simran.manocha123@gmail.com AND vastufirst13@gmail.com — both on the To line as
  normal recipients, every time. Not CC.
- Send from the alias connect@aakashpahuja.in — NOT the default Gmail account. The Gmail
  connector cannot set the sender, so this is a manual step: switch the "From" dropdown in the
  Gmail compose window before sending. Always say so when handing over a draft.
- Do NOT state a day or time for the client call. The meeting schedule is not settled.
  Sign off with "Hopefully talk to you soon, when the stars align." — never "Talk at 11 on Sunday".
- Do not lead on or count down to a delivery date unless asked.
-->

# VastuFirst — Weekly progress for Simran

Your Vastu home-scoring app: draw or pick a home, mark which way it faces, and get a Vastu score and a report. It works fully offline, and the score is worked out on the phone itself.

**The first delivery was on 4 August 2026.** The app is now being finished for the Play Store, and the iPhone version is being built.

You can install and try the latest version on an Android phone at any time — just ask for the current link, and the newest build is always ready.

---

## 🙋 What we need from you

These are the things only you can decide or provide. Everything else is being finished on our side.
_Updated 15 October 2026._ The two accounts (items 1 and 10) take days for Google and Apple to check,
so they are the ones worth starting first.

1. **A Google Play developer account.** It costs **$25 (about ₹2,100), once**, at
   `play.google.com/console`, on the Google account you want to own this app forever. Google checks
   your identity, which can take a few days — so this is the one worth starting today. Tell us the
   email address on it, and **the name customers should see as the seller** (your own name, or a
   registered business).
2. **Twelve testers.** Google requires a new personal account to run a closed test with at least
   **12 people for 14 days in a row** before the app can go public. We need **12 Gmail addresses**
   — family, friends, early customers — each with an Android phone. We set up the test and send them
   the link.
3. **Your testing and feedback.** Install the latest version (the "Try it" link in the newest entry
   below) and use it as a customer would: add your own home, read a plan, set North and the front
   door, and read the report. Then tell us what is confusing, what looks wrong, and what is missing —
   a screenshot and one sentence each is plenty, to `contact@vastufirst.com`. Your eye as the owner
   decides what gets polished before launch.
4. **Approve three drafts.** We have written them; they need your facts and your yes:
   - **Terms of use** — they need the seller's legal name, a postal address in India, and the city
     whose courts would hear a dispute.
   - **Refund policy** — how long after buying someone may ask for their money back, and whether you
     refund as goodwill when someone simply disagrees with the tradition.
   - **The store listing** — the app's name on the store, its two descriptions, six pictures made
     from the app's own screens, and the banner.
5. **How the ₹699 is collected.** Google does not allow other payment services for something sold
   and read inside a Play Store app, so the checkout is built on Google's own — which means Google
   keeps about ₹105 of each ₹699. The alternative is selling the report on a web page instead, where
   you keep all of it but the customer has to pay on a website first. We have built the first; say
   the word if you'd rather have the second. **The iPhone has the same rule:** a report sold inside
   the iPhone app must use Apple's own checkout, and Apple also keeps a share (15 % for a small
   business that joins Apple's small-business programme, so about the same ₹105).
6. **What one payment unlocks.** Today one payment unlocks the full report for **every home** on
   that Google account, while the pay screen says "this home, forever". Pick one and the words and
   the product will match it: **every home on the account** (simplest; Google restores it after a
   reinstall) or **one home per payment**.
7. **The plan-reading service in your name.** Reading a photographed plan uses a paid AI service
   (about 30 paise a plan, measured this week — each plan is read twice; the price moves a little
   month to month). Before launch it should be billed to you: an account at openrouter.ai with your
   card and a monthly spending limit. We move the reading onto it on our server, so phones need no
   app update for it.
8. **Two names for the front door.** Two of the 32 door positions — **E7 and S7** — have no
   traditional name in our sources, so the report says it will not invent one. If your Vastu expert
   can name them, the report will use those names.
9. **The real-phone check.** Run the checklist we send you on three Android phones (a small, older
   one; a mid-range one; a new one if you can borrow it), and tell us anything that looks wrong, with
   a screenshot and the row number. It now includes the new "Show us on your plan" card.
10. **For the iPhone: an Apple developer account.** It costs **$99 (about ₹8,700) a year**. You join
   through Apple's "Apple Developer" app, signed in with your own Apple account — on your own iPhone,
   or any iPhone or iPad you can borrow for the few minutes it takes. Use your legal name on the Apple
   account, or Apple delays the approval. **You do not need a Mac:** the iPhone app is built, and
   will be sent to Apple, from a Mac we rent in the cloud at no cost. Tell us the email address on
   the account once Apple approves it.
11. **One iPhone for a final check.** Before the iPhone launch, someone installs the test version
   through Apple's TestFlight app and walks the same checklist. Any iPhone works — yours, or a family
   member's. Nothing needs to be bought.

**Already settled:** the address customers write to is `contact@vastufirst.com`; the privacy policy
is live at **www.vastufirst.com/privacy**; and every disputed Vastu question has a ruling (the prayer
room is ideal in the north-east, and no position counts as a fault).

---

## 🔭 What's coming

The plan for this app has six stages. **Stages 0, 1 and 2 are finished** — the scoring engine, drawing
a home, the compass, the free score and the paid report. That was the 4 August delivery.

**We are in stage 3 now: real-world testing.** Its finish line is written down rather than felt — no
serious bugs left open, and every main journey working on three real phones. We are fixing from your
feedback continuously; the three-phone pass still has to happen.

**Stage 4 is the largest piece still ahead.** In rough order:

- **Reading a plan without ever falling back to a grid.** When the app can read your room names but
  not work out where they sit (about one plan in six), you can now show it each room by tapping your
  own plan. Still ahead: room sizes taken from the plan as well, so less is left to set by hand.
- **The Vastu assistant** — ask a question, get an answer drawn only from the rule set, with the
  source named, and an honest "the texts do not say" when they do not.
- **A polish round** — the score reveal, the empty screens, the finish of the thing.

**Stage 5 — money and iPhone.** The ₹699 payment is built and switched off, waiting on your decision
about how it is collected. A shop for remedies is planned. **The iPhone app opens and works** in
Apple's iPhone simulator: the same screens, the same scoring (your sample home scores exactly what it
scores on Android), drawing, North, the report, and choosing a plan from Photos, Files or the camera.
What is left needs your Apple account: installing it on a real iPhone, then Apple's own checkout.

**Stage 6 — launch.** The disclaimer, the privacy policy and the sources page are in the app. The
terms of use, the refund policy and the store listing are drafted and waiting for your approval (item 4
above). The data-safety and content-rating answers are ready. The file Google Play needs for an upload
is now produced with every build.

**No dates on any of this.** Several of them move only when a decision above lands.

## Week of 19 – 25 October 2026

### Wednesday 21 October — "Try a sample plan" now shows a real plan

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.41.0/vastufirst-v0.41.0.apk
**This is the one to install.**

**The sample is now a real floor plan, read the way yours would be.** Until now "Try a sample plan"
loaded a home drawn on the grid, so the first thing a new person tried showed coloured room boxes —
something a home read from a plan never shows. It now opens a sample floor plan exactly as if it had
just been read: "We read 8 rooms", North set on the plan's own picture, and then the report, with the
plan picture and its front door on it. It still takes two taps, needs no internet, and nothing is
sent anywhere.

**The sample's score is different, because it is a different home:** 4.5 out of 10, with two rooms
already right and five that need fixing — a fair showcase of the remedies in the full report. Homes
you draw yourself are unchanged.

## Week of 12 – 18 October 2026

### Wednesday 14 October, late — place your rooms by tapping your own plan

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.40.0/vastufirst-v0.40.0.apk
**This is the one to install.**

**When the app reads your rooms but not where they go, you can now show it on your plan.** About one
plan in six comes back this way: every room named, none of them placed. Until now those rooms arrived
as a row of equal squares at the top of the grid, and you had to drag each one across a grid that looks
nothing like your sheet. Now the same screen shows **your own plan photo** in a card called "Show us on
your plan". It asks for one room at a time, in the words your plan prints — "Tap your plan where it
says MASTER BEDROOM" — and puts a small dot where you tap. "Skip for now" moves a room you cannot find
to the end, and "Undo last tap" takes a tap back.

**When every room has its dot, one button — "Put them on the grid" — places them all,** each in the
part of your home where you tapped it. From there it is the normal drawing screen: drag any room to
fine-tune it, then carry on to the front door and North as usual. Nothing the app read is dropped,
renamed or changed into another kind of room, and dragging rooms on the grid still works exactly as
before for anyone who prefers it.

**This is the first version.** Rooms land at a standard size, because a plan that comes back this way
usually has no reliable room sizes; you set the sizes on the grid. Placing rooms this way, straight onto
the plan, is the first part of the stage 4 item "reading a plan without ever falling back to a grid".

### Wednesday 14 October, evening — the plan-reading key no longer travels inside the app

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.39.0/vastufirst-v0.39.0.apk
**This is the one to install.**

**Reading a plan now goes through VastuFirst's own small server.** Until this build, the key that
pays for reading a plan photo was inside the app file itself, and anyone with the app file could
take it out and spend on that account. Now the app carries no key at all. It sends the plan picture
to our own server, which keeps the key, checks the request, passes it on and hands the rooms back.
Both app stores expect this before launch.

**It also puts a ceiling on the bill.** The server allows a few reads a minute from one phone and a
fixed number a day in total, so a misuse can never run up a large charge. The daily number is set
well above today's use and is raised before launch.

**Nothing changes on screen,** apart from one line: the consent card before a plan is read, and the
privacy policy, now say that the picture passes through our own server, which keeps nothing. A test
plan was read through the new route before this build: every room and every printed size came back,
in about ten seconds.

### Wednesday 14 October, later — share your report as a PDF, and the iPhone app opens

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.38.0/vastufirst-v0.38.0.apk
**This is the one to install.**

**Your full report can now go to your architect.** At the end of the full report there is a new
button, **"Share this report as a PDF"**. It makes a clean A4 document — the score, where to start,
the front door, every room with its reason, the shape of the home, where the schools disagree, and
what could not be checked — in exactly the report's own words, and opens your phone's share menu, so
you can send it on WhatsApp, by email or save it. Nothing goes through us. The free report does not
have the button; it comes with the full report.

**A way back on every screen.** Four screens had no back arrow and relied on Android's own Back
button: Add a home, the grid where you place your rooms, the unlock screen, and the welcome screen
when you open it from your saved homes. They now have the same small arrow as every other screen.
This matters most for the iPhone, which has no Back button at all.

**The privacy policy says more, in plainer words.** It now names the service that reads a plan
picture (a relay called OpenRouter, passing it to a model from OpenAI, sometimes Google), says that
the app checks once a day for newer Vastu rules without sending anything about you, and says the
phone's own backup no longer copies your homes. The same words are in the app and on the website.

**For people who use a screen reader:** the small arrow and pencil buttons are now read out by their
name only ("Back", "Rename"), not with the drawn symbol added.

**The iPhone version now opens and works** in Apple's iPhone simulator: the same screens, the same
scoring, drawing, North, the report and this new PDF, and the menu for choosing a plan from Photos
or Files. The next step needs an Apple account (see "What we need from you").

### Wednesday 14 October — ready for the Play Store's new rules, and nothing leaves your phone

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.37.0/vastufirst-v0.37.0.apk
**This is the one to install.**

**The app now meets the Play Store's newest rules.** Since the end of August, Google Play only takes
apps built for Android 16, and only with its newest payment system. This build is both. Nothing you
see changes: every screen was drawn again and compared with the last build, dot by dot, and none of
them moved.

**Your homes stay on your phone — now without exception.** The privacy screen has always said that
everything you draw and every report is saved only on this phone. One thing did not match: Android's
own automatic backup could copy the app's saved homes and plan photos to the phone owner's Google
Drive, and onto a new phone. That copy is now switched off, so the privacy words are true word for
word. "Delete all my data" still removes everything.

**The checkout is readier for the day payments switch on.** Payments are still off in this build and
the report still unlocks free. Three things in the checkout are fixed for when they go on: the pay
screen now shows Google Play's price as soon as Google answers; a payment made in cash at a shop
counter now says it is waiting, and unlocks the report by itself once Google confirms it; and a
dropped connection to Google Play no longer makes the next payment fail.

**The iPhone version has started.** The first step was this build: the newer tools it uses are the
same ones the iPhone app needs.

## Week of 28 September – 4 October 2026

### Wednesday 30 September, late — directions stay, and a shorter privacy screen

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.36.0/vastufirst-v0.36.0.apk
**This is the one to install.**

**The direction trial has ended. Directions stay, and they are now the only way your plan shows a
room.**

The "Directions / Boxes" choice under your report's plan is gone, and the old boxes with it. Nothing
else about the plan changes: it opens clear, the room you pick shows its direction in short in the
middle of the room — **NE**, **SW**, **C** — and its full name is in that room's card below. Nothing
about your score changes either.

The label has not moved. It still sits in the middle of the room, and covers the room's name printed
on your plan while that room is picked; where it should sit is still being decided.

**The privacy screen before your first scan is much shorter.** "Your plan leaves this phone" used to
show five paragraphs before you reached the button — what we send, who reads it, what we ask it, what
we keep, and who works out your score. They are now folded under one line, **"What happens to your
plan (5)"**, and one tap opens them, word for word as before. The headline, the **"I agree — read my
plan"** button, the note that you can turn it off in Settings, and the choice to draw on a grid instead
all stay on the page. Nothing new leaves your phone, so nobody who already agreed is asked again.

**Counted, not guessed:** that screen used to show 172 words before any scrolling; it now shows 80,
and its button is on the first screen even with double-size text. A first scan of a plan that prints
its entrance now has about 370 words to read across its six screens, down from about 460. Your report
has two fewer buttons.

**The website says the same thing now.** Its line "You check every room before anything is scored"
described the checking screen that went in the last build. It now reads **"You can correct any room
before your score."**

### Wednesday 30 September, evening — fewer screens between your plan and your report

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.35.0/vastufirst-v0.35.0.apk
**This is the one to install.**

**A scanned plan now reaches its report three screens sooner, with about 40 % less to read on the
way.**

The "Check what we read" screen is gone. It listed your rooms a second time, between the North compass
and the report — and the report lists them again, with their directions — so the same rooms were shown
to you three times over. Now:

- **"Upload a plan" opens your phone's own file picker straight away**, and a new **"Photograph your
  plan"** choice opens the camera. The extra screen that asked "PDF or photo?" a second time is
  skipped; its tips on what reads best are one tap away, behind the small **i**.
- **The result says "We read 11 rooms" and asks which way is North on the same screen**, on your own
  photograph. Your rooms are folded under one line — "Rooms we read (11)" — which also says how many
  the app was unsure of. Tap it to see them, and to change what kind of room one is.
- **If your plan prints its entrance, the next screen is your report.** If it does not, you mark the
  front door first, as before.
- **The first screen takes one tap:** choosing why you are here moves you on. There is no separate
  Continue button.

Nothing you could do before has gone. Where your front door was read from is now behind the **i** on
"Your front door" in your report, and "Change front door" still moves it. The four optional questions
— water tank, sump, a big tree, the road — are offered on your report, where they always were too.

**Counted, not guessed:** for a plan that prints its entrance, a first scan used to take 9 screens and
10 taps, with about 780 words to read across them. It now takes 6 screens and 6 taps, with about 460.

**Two fixes found on the way:** on a phone turned sideways, the North compass and the front-door plan
now fit on the screen — before, each was nearly twice the screen's height. And "Change North" on a
scanned home's report now shows your own plan, not our drawing of it.

The direction labels are still a trial: the "Directions / Boxes" choice under your report's plan is
unchanged, and nothing about your score changes either way.

### Wednesday 30 September — your plan stays clear until you pick a room

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.34.0/vastufirst-v0.34.0.apk
**This is the one to install.**

**Your plan no longer carries a label on every room. It opens clear, and shows one direction at a
time — for the room you pick.**

Until today every room on your plan carried its direction all the time, and the room you tapped
spelled its direction out in full, on the plan. On a busy plan that was a lot of labels on one small
picture, and the long names reached over the rooms around them. Now the plan opens with nothing
written on it — just your own photograph. Tap a room in the list below it, or on the plan itself, and
that room's direction appears in short in the middle of the room: **NE**, **SW**, or **C** for the
centre of the home. The full name — **"North-East"**, or **"North-West · crosses the centre"** for a
room that reaches into the next direction — is in that room's card below, and only there. The label
is also a fifth smaller than before.

Because the label now sits in the middle of the room, it covers the room's name printed on your plan
while that room is picked; the card below names the room. Your report's photograph works the same way.

It is still a trial: the choice under the plan between "Directions" and "Boxes" is unchanged, and
nothing about your score changes either way.

### Tuesday 29 September, later — a room that crosses a line shows where most of it is

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.33.0/vastufirst-v0.33.0.apk
**This is the one to install.**

**A room that reaches a little way into the next direction now shows the direction most of it is
in.**

Plenty of rooms sit mostly in one direction and cross a short way into another — very often into the
centre of the home, which Vastu keeps clear. Until now the label on your plan named the part the room
crosses into: on our sample plan the living room and both bedrooms all read **C**, although most of
each is somewhere else entirely. Now each one shows where most of it is — the living room reads
**NW** — and when you tap it, it says both: **"North-West · crosses the centre"**. The room's row, on
"Check what we read" and in your report, says the same words.

Your score does not change, and the report still tells you about the part that crosses the line — only
the label moved. The sentence on the North screen that helps you check which way North is ("your
kitchen is in the south-east") now names where most of each room is, too.

**A correction to 19 September:** we wrote that a room put in the wrong place can be moved on "Check
what we read" — it cannot; that screen lets you change what kind of room it is and move your front
door, but a room stays where we read it.

### Tuesday 29 September — every room shows its direction on your plan

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.32.0/vastufirst-v0.32.0.apk
**This is the one to install.**

**Your own plan now shows which direction every room is in — N, NE, SW and so on — written right on
the room.**

On "Check what we read", and on the photograph in your report, tapping a room used to draw a box over
the part of the picture where we read it. Those boxes were never exact: every builder draws a plan a
little differently, and our reading of where one room ends and the next begins is the least reliable
thing we do. But Vastu does not need the box. It needs to know which direction each room is in.

So this version tries it the other way. Every room on your plan carries a small label with its
direction — **N**, **NE**, **SW**, and **C** for the centre of the home. Tap a room — on the plan or in
the list below it — and its label lights up and spells it out: **"North-East"**, **"South-West"**,
**"Centre"**, in exactly the words its row and your report use. It is still your own photograph
underneath; nothing about it is redrawn.

**This is a trial, and you can compare the two.** Just under the plan there is a choice marked
**Trial**: "Directions" or "Boxes". Flip it to see the old boxes on the same plan. Nothing about your
score changes either way — only what your plan shows.

## Week of 21–27 September 2026

### Sunday 27 September — the front door moves with your finger

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.31.0/vastufirst-v0.31.0.apk
**This is the one to install.**

**Put your finger on the E and drag it. It now follows your finger all the way round your home.**

The E on your plan marks your front door, and it is the single biggest thing in your score. Moving it
used to be awkward in three ways. It did not move while you dragged it — it jumped to wherever you let
go. It would not leave the wall it was on. And on some screens it only moved after you had tapped it
first, or pressed a button.

Now, on every screen where you set the front door — "Check what we read", "Where is your front door?"
and drawing your home by hand:

- **Press and drag, straight away.** No tap first, and no button.
- **It moves with your finger the whole time.** It slides along the wall under your finger, and round
  the corner onto the next wall if you keep going.
- **When you let go, the door is set right there**, and your score is worked out from it.

**Tap the E to see what it is.** A small note opens: that it is your front door, which wall it is on,
and — when we read it from your plan — that it came from the entrance your plan prints. The card, the
extra line and the sentence about the door that used to crowd the "Check what we read" screen are all
inside that note now, one tap away. Nothing was taken out; it waits until you ask.

**The "Move the front door" button on the drawing screen is gone**, because the E itself moves now.

## Week of 14–20 September 2026

### Friday 19 September, evening — a quieter app: less to read, nothing lost

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.30.0/vastufirst-v0.30.0.apk
**This is the one to install.**

**The app had too much to read on it, so the reading has moved out of the way — without taking a
single sentence out of the app.**

Almost every section of the app used to print a heading and then a line of instruction under it.
"Worst first. Tap one for where and why." "Both readings, no winner, and which your score follows."
"Neither passed nor failed." Each one helps the first time somebody sees it, and each one is in the
way every time after. There were eleven of them, and together they are what made the report feel
heavy.

Every one of those lines now sits behind a small **i** beside its own heading. Tap it and the
sentence appears exactly where it used to be; leave it alone and the page is a page of your own
home instead of a page of instructions. **Nothing was deleted** — that is checked automatically
now, on every build, both ways round: a sentence that creeps back onto the page fails the check,
and so does one that goes missing altogether.

**Two long lists at the end of the report are now closed until you want them.** "Where the schools
disagree" and "We couldn't check these" used to sit open, and between them they were around three
screens of text you had to scroll past to reach the end. Each is now a single bar that tells you
what it is and how many are in it — **Where the schools disagree (2)** — and opens on a tap. Both
sides of every disagreement, and every line about what we could not check, are untouched inside.

**Smaller things, same idea.** The two buttons under your plan — change which way North is, change
where the front door is — were two full-width bars stacked on top of each other; they are now two
small buttons on one line. On a narrow phone, or with large text switched on, they go back to
stacking, because that is the right shape at that size. The screen that asks the four optional
questions used to open with four and a half lines of preamble before the first question; on a flat
it was seven. It opens on the first question now.

### Friday 19 September, later — every plan is now read twice

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.29.0/vastufirst-v0.29.0.apk
**This is the one to install.**

**The app now reads your plan twice and keeps whichever reading found more of your home.**

We found the need for this the hard way. The same photograph of the same flat, read twice a few
minutes apart with nothing changed, came back two different ways: once with twenty rooms including
four balconies, and once with fourteen rooms and no balconies at all. The second reading had quietly
missed them, and nothing about it looked any less certain than the first.

That is the worst way this can go wrong. A room put in the wrong place is on the "Check what we read"
screen, and you can move it. **A room that was never found is not on the screen at all** — so there
is nothing to notice and nothing to correct, and the score then gets worked out for a home missing a
quarter of itself.

So the same picture now goes out twice and the fuller reading wins. The two readings happen at the
same time, so you do not wait any longer than before.

**The screen that asks your permission now says so.** It already told you what is sent, who receives
it and that we keep nothing. It now also says we ask twice and keep the fuller reading.

### Friday 19 September — a balcony no longer reaches across the living room

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.28.0/vastufirst-v0.28.0.apk
**This is the one to install.**

**When you photograph a plan, the balcony we highlight now stays on the balcony.** Many homes have a
balcony along the top wall and a second one down the side wall, and the two meet at the corner. The
app was reading them as one long balcony — and it draws a balcony as a single rectangle, so a
rectangle stretched around both arms of a corner also covers everything between them. On a real four
bedroom plan that was half the living room: the "Check what we read" screen showed a balcony sitting
over the sofa and the dining table, and the score counted one balcony where the home has two.

They are two balconies again, facing two different directions, each highlighted on itself and each
getting its own reading in the report — which matters, because Vastu treats a balcony in the
north-east and one in the east as two separate things. A balcony that genuinely is one long strip
labelled in three pieces, which is how most Indian plans dimension them, is still read as one room
exactly as before.

**How we checked it.** The app keeps every plan it has ever been asked to read. All of them were
re-read against the new rule without sending a single new photograph anywhere, and the balcony we
draw is now on the balcony on every one of them. Your own plan was also marked up by hand, room by
room, so from now on a change can be scored against where the rooms really are rather than against
an average.

**Still true, and worth saying plainly:** on a photographed plan the highlighted boxes are close but
not exact. Rooms with four solid walls — bedrooms, bathrooms, balconies — land on themselves.
An open living-and-dining space that flows into a kitchen has no wall to stop at, so its box can run
a little long or a little short. That is why the screen asks you to check what we read.

## Week of 7–13 September 2026

### Sunday 13 September, evening — the drawing screen is tidier below the plan

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.27.0/vastufirst-v0.27.0.apk
**This is the one to install.**

**Below the plan, the room list now comes first.** It is the thing you use most on that screen — once
for every room — and it sat beneath the plot-size keys, which most people never touch. The list also
fades out softly at its right edge while there is more to scroll, so it no longer looks cut off.

**Plot size is a small centred block, the same shape as the room's size inside the room panel.** The
two rows now line up with each other; before, "8 wide" and "8 deep" were slightly different widths,
so the two "+" keys sat a few pixels apart and the whole thing hung on the left with the rest of the
line empty.

**The note under the plan is two lines instead of three,** and says the same thing: we score your home
as a full rectangle unless you leave a corner empty, in which case we ask.

### Sunday 13 September, later — drawing a home by hand now walks you to the front door

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.26.0/vastufirst-v0.26.0.apk
**This is the one to install.**

**When you draw a home on the grid, the front door is now a step of its own, not a button to spot.**
The big green button under the plan reads "Next — set the front door" until a door is on the plan,
and opens the door step. Before this, a home drawn by hand could go straight from the rooms to North
and on to a report with its heaviest reading — the front door — missing, and nothing had asked. You
can still carry on without one: inside the door step the button says "Skip the door", and the screen
says in plain words that the score will note it. That is the same choice, in the same words, that a
photographed plan already offers when no entrance is printed on it.

**Tapping a wall now answers you in words.** The line under the heading changes to "Your front door is
on the north wall. Tap another wall to move it." Before, the little mark appeared and the instruction
kept asking for a tap, as though nothing had happened.

**A key that cannot act now says so.** Select a room that touches a wall and press the arrow or size
key pointing into that wall: a short "no" buzz, the same one you already get when the plot size is
pressed past its limit. Those keys used to do nothing at all, which looks exactly like a broken button.

**After you place a room, the screen says how to add the next one** — press Done — because the room
list steps aside while a room is selected, and nothing had said where it went.

Two states of this screen are now photographed on every build for the first time: placing a room,
and the door step before a door exists. Anything that breaks there is seen before it reaches you.

### Sunday 13 September — you can change the app yourself now, and phones pick it up

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.25.0/vastufirst-v0.25.0.apk
**This is the one to install.**

**There is now a Control Room for the app, at https://admin.vastufirst.com.** It is a private web
page with its own sign-in — Aakash has yours. Everything in it used to need a developer.

**You can change a Vastu rule and watch what it does before anybody sees it.** Move a weighting and
four real homes re-score in front of you, using the very same scoring the phone uses — not an
approximation of it. If a change would stop the app working, it is refused and told to you in plain
words rather than reaching anybody. Every change you publish can be put back with one press, and
nothing is ever deleted from the record.

**And you can now set the plans and the prices.** Each plan has a name, a price, how many homes it
covers, how many plan readings it includes and how many full reports — plus the words a customer
reads before deciding. Three are set up to start with: one home at ₹699, three homes at ₹1,499, and
ten homes at ₹3,999. They are starting numbers and they are yours to change.

**One thing to know about the price, because it is easy to be caught out by.** Google does not allow
anything except its own checkout for something bought and read inside a Play Store app. So the day
payments are switched on, the price a customer is actually charged is the one in your Google Play
listing, and the Control Room cannot change it. What the Control Room sets is what the app **says**
— which today, with payments switched off, is everything a customer sees. The screen says exactly
that where you type the price, so it cannot surprise you later.

**The app takes all of it without a new version.** When a phone opens the app it quietly asks whether
anything has been published, checks that it really came from us, and uses it the next time the app is
opened. A phone with no signal, or one that is handed something it cannot check, carries on exactly as
it does today on the rules and the price built into it — there is no way for a change made here to
stop somebody's home scoring.

### Tuesday 8 September — the app now reads the walls, so a room's box sits on the room

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.24.0/vastufirst-v0.24.0.apk
**This is the one to install.**

**The highlight on "Check what we read" now ends at the wall.** You showed us a bedroom whose box ran
a fifth of the room's height past its bottom wall, out over the balcony. The reason is that the AI
reader is very good at reading names and printed sizes off a plan and only rough at drawing the
rectangle around a room. Until now that rough rectangle was all the app had.

**It now looks at the picture itself.** On every plan the walls are the thick grey lines. For each
side of each room, the app finds the nearest line that really is a wall — long, grey, thick — and
moves the edge of the box onto it. Floor-tile lines are far too thin to count, furniture is coloured
so it never counts, and a rug has no dark edge so it never counts either. Because "thick" is judged
against that plan's own outer wall, the same rule reads a thin-lined architect's drawing and a
heavy-walled builder's render. Where no wall can be found near an edge, the box stays exactly as the
reader drew it, so a room can never come out worse than before.

**The score follows.** The grid the app builds, and therefore the score and the report, are made from
the corrected rectangles, not the rough ones — so the picture you check and the number you are given
describe the same rooms.

**Measured, not assumed.** On a sample drawing whose true room positions are known to the pixel, the
boxes went from covering 79 % of their rooms to 97 %; on a compressed copy of it from 73 % to 97 %; on
a photograph of it taken at an angle every box moved toward a wall and none ran wild. On your own
render, the bedroom's box now ends at the wall above the balcony and sits on the wall it shares with
the dining room. We have checked four kinds of picture so far; running it across the whole set of
sample plans is next.

**Update, Thursday 10 September — checked across the whole sample set.** We have now run the wall
reading over all 32 usable sample plans and looked at every moved edge. On architects' line drawings
and clean coloured renders — the kind your own plan is — it does what it should: boxes that hung out
over a neighbour or stopped short of a wall now sit on the room, and no plan of that kind came out
worse. On two kinds of picture it is not yet reliable: grey builders' renders where beds, counters
and wardrobes are drawn as dark blocks, where a box can settle on a bed's headboard or a kitchen
counter instead of the wall behind it; and thin-line drawings with a tiled balcony, where a tile
line can pass for a wall. On those a room can come out a little worse than the reader drew it. We
have marked the true rooms on two more plans by hand so the next round is measured rather than
guessed, and teaching the app to tell furniture from a wall is the next piece of this work.

### Tuesday 8 September — the icon fits its tile, and the app opens on its own mark

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.23.0/vastufirst-v0.23.0.apk
**This is the one to install.**

**The app's icon no longer has its corners cut off.** On the home screen, the square of the mark ran
past the edge of its tile, so every phone trimmed it a little differently and the grid looked cropped
rather than drawn. The mark is now sized to sit whole inside the tile on every kind of phone — whether
the phone draws its icons as circles, rounded squares, or the shape in between. Same mark, same
colours; it simply fits.

**The app now opens on its own mark, on every Android phone.** Newer phones already showed the mark
for a moment while the app started. Older ones — Android 8 to 11, still common — opened on a plain
cream page and then flicked to the first screen. Every phone now shows the same opening picture, and
it stays up until the app has decided where to land: your saved homes if you have any, the first
question if you do not. So the first thing you see after it is a real screen, never a blank one.

Nothing about scores, reports or plan reading changed in this build.

## Week of 17–23 August 2026

### Sunday 23 August — a flat is finally read as a flat

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.22.0/vastufirst-v0.22.0.apk
**This is the one to install.**

**Until today the app read every home as though you owned the whole building.** Nobody was ever
asked whether their home was a house or a flat, so everybody got a house's advice. Somebody in a
seventh-floor flat was told to square off the missing corner of the building, to move the front
door along the wall, to shift the water tank to the other side of the roof, and to plant a buffer
against the road outside. Not one of those is a thing a flat owner can do. It was the widest gap
between what this app promises and what it did.

**You are now asked, once, when you add a home: is it a house or a flat?** It sits on the same
screen where you choose to photograph a plan or draw one, and it starts on "a house", which is what
every home has silently been until now — so nothing changes unless you say so. Your report shows
which of the two it used, so you can see it and correct it.

**For a flat, seven findings now say whose they are.** The shape of the building, the front door in
a wall shared with the lobby, the water tank, the underground tank, the road at the gate and the
tree in the compound. Each one still appears in your report, still counts towards your score and
still explains itself in full — nothing is hidden or dropped. What changes is the advice: instead
of an instruction you cannot follow, the report says the thing belongs to the whole building, and
offers what you genuinely can do about it. The one exception is a staircase inside your own flat,
which really is yours to move, so that advice stays.

**Your score is the same either way, and that is deliberate.** A toilet in the north-east is exactly
as much of a problem seven floors up as it is in a bungalow. Scoring a flat differently would mean
deciding something no Vastu authority has decided for us. What we can honestly change is what we
tell you to do about it, so that is what changed.

**Where two readings disagree, your report now says which one your score follows.** It was showing
you both views of, say, a toilet in the east — one calling it a fault, one allowing it — while
quietly marking it down, and saying nothing about which it had gone with. It now tells you. Showing
both sides and staying silent about your own number is half an answer.


### Sunday 23 August — plans that share a page with a picture, and homes drawn the right shape

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.21.0/vastufirst-v0.21.0.apk
**This is the one to install.**

**Builder sheets that put a picture beside the plan now work.** Plenty of marketing sheets show a
large three-dimensional cutaway of the flat on one side, the ordinary flat plan on the other, and a
numbered list of the room names down the edge. The app was judging the whole page, deciding it was a
three-dimensional picture, and turning the sheet away — even though it had already found the flat
plan and read all fifteen rooms and their printed sizes off it. It now judges the drawing it is
actually measuring. A sheet that shows nothing but an angled picture is still turned away, which is
right: rooms seen at an angle cannot be measured.

**Every home is now drawn the shape it really is — and this is the bigger of the two.** The app was
working out how wide or tall a home is from the whole page it was printed on, not from the drawing on
that page. Nearly every builder's sheet has a margin, a title block, an area table or a legend around
the plan, so nearly every home was coming out the wrong shape: a tall narrow flat drawn square, a
wide one drawn tall. **Rooms drawn the wrong shape sit in the wrong Vastu direction, and direction is
what the score is made of.**

Three of the plans we hold print their own overall size, so the right answer was on the paper — one
says 25 feet by 40 feet, and the app had been treating it as square. The clearest proof is a flat we
hold two copies of: the same 336 sq ft home on a branded sheet and on a plain one. The app read the
two copies as two different shapes and drew one of them wide and squat. It now reads both as the same
tall narrow flat the paper shows. Across every plan on file, twenty homes are now drawn a different
shape, five keep a room they had been losing, and none lost one.

**A room that is listed but never drawn is no longer invented.** One sheet's list names seventeen
rooms while only fifteen appear on the drawing — the last two, a staff room and a staff toilet, are
printed in the list and nowhere else. The app used to place both, stacked on top of each other in a
single spot. It now reports what the drawing contains.

Every one of the sample plans we hold was re-read and the result looked at side by side with the
sheet before this went out.

### Wednesday 19 August — your own plan comes back with you

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.20.0/vastufirst-v0.20.0.apk
**This is the one to install.**

**Pick up a home you photographed and you now see your own plan again.** Before this, if you
photographed a plan and stopped part way through — at the compass, say — coming back to it later
showed you the app's own drawing of your rooms as plain coloured boxes instead of your sheet. Your
rooms and their names were all correct, but the page in front of you was not the one you had
photographed, and it looked like being sent back to the draw-it-yourself grid. Your photograph is now
kept with the half-finished home, so carrying on puts you back on your own plan, with the rooms
outlined on it and your entrance marked where you left it. Your finished report shows the same
picture.

**A reading is no longer thrown away if you walk off after taking it.** Photograph a plan, look at
the list of rooms we found, then leave — and the whole reading was gone, so you had to do it again.
That reading now saves itself the moment it finishes, and the home is waiting for you under "still to
finish" like everything else.

**"Change where the front door is" opens your photograph.** On a home you had come back to, that
button used to open the draw-it-yourself grid, which is not where you marked your door in the first
place. It now opens your own plan, the same as everywhere else.

**About the photograph itself:** it stays on your phone and is never sent anywhere or kept by us. It
is removed the moment you finish that home, throw it away, or use "delete all my data" — the same
promise as the rest of your data, now covering the picture too.


### Tuesday 18 August — one entrance mark, one button width

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.19.0/vastufirst-v0.19.0.apk
**This is the one to install.**

**Your front door is now marked the same way everywhere — including on your report, where it was
not marked at all.** The same door was being drawn four different ways depending on which screen you
were looking at: a tiny unlabelled dot when you placed it yourself, a large green circle with an E on
the checking screen, a gold circle with a D on a home you had drawn by hand, and nothing whatsoever
on the finished report. So the one thing that moves your score most was invisible on the very page
you pay for. There is one mark now, on every screen: a green circle with an **E** in it, the same
size each time. It is also about a third smaller than the largest of the old ones, which crowded a
detailed plan.

**Buttons that sit one above the other are now the same width.** On "check what we read" the green
button ran the full width while the two under it stopped short, so the page ended in three different
places and looked unfinished. The same thing was happening on the opening screen. Every stacked
button now lines up.

**The optional extra questions are a real offer instead of a footnote.** They were one line of the
smallest grey text on the page and a small button, sitting last, underneath the big green button
that ends the screen. Now they are a card that says what they are worth — "4 more things could
change your score" — which four things they are, that each takes one tap, and a button the width of
every other button. The same card appears on your report, so the two cannot say different things.

**And a crash that had never happened yet.** On a phone with large text turned on, the size of that
entrance circle was worked out in a way that could fail outright and close the checking screen. It
was a hair away from doing so. It cannot now.

### Monday 17 August — fifteen things you asked for, all in

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.18.0/vastufirst-v0.18.0.apk
**This is the one to install.**

**Your floor plan is roughly twice the size on the "which way is North" screen.** It used to be
fitted into a small square inside the compass ring, so a tall builder's page came out about as wide
as your thumb. The plan now fills the whole control and the compass is drawn over the top of it, and
a tall page gets a taller control to sit in. Nothing about direction changed — the compass turns
around the same centre it always did.

**That screen is also shorter and calmer.** The colour key ("ideal, fine, not ideal, defect") has
gone: it explained colours on a screen that scores nothing. So has the little box with the up and
down arrows — the dial and the slider already set North, and three controls for one number was two
too many. And the sentence that asks you to double-check your North is now three separate lines you
can agree or disagree with one at a time, instead of one long sentence with commas in it.

**The entrance mark is a fifth smaller, sits on the wall, and says E.** It used to float in the
margin beside your home as an unlabelled green dot. It now straddles the wall it names, with the
letter E inside it, and the first time we find your entrance for you the app says so in a message
you can dismiss — including how to move it if we got the wall wrong.

**Two lists stopped jumping under your finger.** Tapping a room in the list on your report used to
scroll the page. It no longer does. Tapping a room on the picture still brings its row into view —
and now lands on the right one, which it did not once you had paid, because a paid room opens onto a
lot more reading and the page had already moved by the time it scrolled.

**The line above "Unlock the full report" now says what is locked, not what is extra.** It read
"4 more problems" while you could count more than four warnings on the screen — the four were the
locked ones and the rest were the free rooms, but nothing on the page said so. It now says "still
locked", which you can check by looking.

**Opening a locked room gives you the unlock button right there.** Before, it gave you one grey
sentence and nothing to do about it.

**"Not rated" now explains itself.** Two different things were wearing that label. A laundry or a
utility room really is not rated — our rules place no such room — and the screen now says that
plainly instead of leaving you to wonder. Your entrance was never unrated at all: it is judged as
your front door, at the top of the same report, and the label now says so.

**Press and hold a saved home to delete it.** If you have paid to unlock that home, the app warns
you first that the paid report goes with it.

**One payment unlocks one home.** It was possible, by going backwards through the app and starting a
second home, to have that second home come out already unlocked — and worse, to have it overwrite
the first one. Both are fixed. The price itself is still a placeholder.

**Three smaller ones.** Reopening a home you have already scored no longer replays the "reading your
home" animation — it was read days ago. "Carry on" on a half-finished home you had photographed no
longer drops you into the hand-drawing grid, which is a screen that flow does not use. And the
optional extra questions — your water tank, a big tree, the road outside — are now offered at the
end of "check what we read" as well as on the report, in plainer words.

## Week of 10–16 August 2026

### Sunday 16 August — your front door is on the plan, and tall plans can be made bigger

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.17.0/vastufirst-v0.17.0.apk
**This is the one to install.**

**Your front door is now drawn on your own plan.** It is the single most important thing the app
looks at — no other part of a home moves the score as much — and about half the time the app works
it out for you, by reading the word your builder printed on the drawing: ENTRY, FOYER, PORCH. Until
now it never showed you where it had decided that was. It said so in a line of small grey writing
below the room list, and nothing was marked on the picture at all. You could not see what the app
believed about the most important thing in your home.

There is now a clear mark on the plan, big enough to find at arm's length. Tap it and the app tells
you, right there under the picture, that this is your main entrance and which wall it is on. Drag it
and you move it, on that same screen, without going anywhere else. And once you have moved it the
app stops saying it read the door from your plan — it says you put it there, which is the truth.

**A tall plan can now be made bigger.** Builders' plans come in two shapes. A wide one fills the
screen. A tall one — a portrait page — has always been squeezed into whatever width its shape
allowed, sometimes barely a third of the screen, with no way to enlarge it. Checking what the app
had read off it was guesswork. You can now pinch to zoom in, drag to move around, and double-tap to
jump in and back out.

We chose zooming rather than turning the picture sideways on purpose. Turning it would have filled
the screen, but this app is about direction: you tell it which way your home faces on the screen
before this one, every room is labelled with its direction, and the front door is described by which
wall of the drawing it sits on. A picture quietly rotated a quarter turn would have made all of that
wrong, with nothing on screen to warn you.

**Tapping a room in the list no longer moves the list.** Tapping a room to check it made the whole
list jump, and the room you had just tapped was thrown off the top of the screen. It now stays
exactly where your finger left it. Tapping a room on the picture still scrolls its row into view —
that is the one case where it is needed, because the room you touched may be off the bottom of the
list — and it now scrolls to the right place, which it had not been doing.

**A flat in a tower is no longer thrown away for naming its own lift.** If a plan printed the word
LIFT anywhere, the app decided the sheet showed a whole floor of several flats rather than one home,
and refused to read it — it asked you to draw the home by hand instead. That is wrong for exactly
the customers this app is for. Three of the four plans we hold that name a lift are single large
apartments beside a tower's lift core. Those now read properly: three more plans out of every set we
test are understood without anyone drawing anything. The lift itself is still never scored as a room.

**And a guest toilet was being missed.** Plans often shorten "powder room" to PWD. The app did not
know that word, so on those plans the toilet nearest the front door was skipped entirely and never
scored — and where a toilet sits is one of the heaviest things in the whole reading.

**The paid report was giving part of itself away.** The free report shows every room and its verdict,
with the entrance, kitchen and toilets explained in full; the rest of the reasoning is what the ₹699
buys. A card at the top of the report, "Start here", was showing the single most useful fix in the
whole document without checking whether it had been paid for. On any home whose worst problem was in
a bedroom, the living room or a staircase, that fix was being handed over free. It now shows the
problem, as it always did, and keeps the fix for the paid report.

### Saturday 15 August, evening — the highlight now sits on the room you tapped

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.16.0/vastufirst-v0.16.0.apk

After you photograph a plan, the app shows you what it read and lets you tap any room to check it.
Tap one and it lights up on your own drawing. On some rooms — nearly always the small ones, a toilet
or a kitchen — that highlight was drawn the wrong way round: turned across the room, reaching into
whatever sat next to it. It looked as though the app had misread the home. It had not. It had
mis-drawn it.

The cause was a decision made last week that was right for one job and wrong for another. Most plans
print each room's size beside its name, and those printed numbers are far more dependable than
anything read off the shapes, so we use them to work out the home. We had also begun using them to
draw the highlight — and **a builder's drawing is not always drawn to its own printed sizes.** One
real plan prints a toilet as 8 foot by 5 foot 5 and then draws it the other way up, taller than it is
wide. Across every plan we hold, one room in three is printed one way and drawn the other.

So the highlight is now taken from the picture, and the printed sizes keep the job they are good at:
working out the home and its score. Nothing about the score changes.

We settled it by marking, by hand, where the rooms actually are on two real plans, and then scoring
each room. On the two worst rooms the highlight now covers nearly all of the room, where before it
covered about half. Every earlier measurement had compared the highlights only against each other,
which cannot answer the one question that matters — is it on the room?

### Saturday 15 August — three things the app was doing quietly, made honest

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.15.0/vastufirst-v0.15.0.apk
**This is the one to install.**

All three of these were the app doing something silently. None of them lost anybody's work. All
three made the app say something that was not quite true about a person's own home, which is the
one thing an app like this cannot afford.

**Two saved homes could be given the same name.** The list of your homes then showed two rows nobody
could tell apart — same name, same date, often the same score. Opening the right one, or deleting
the right one, was a guess. The rename box now refuses a name another home already has, says so in
the box you are typing in, and keeps Save switched off until you choose a free one.

There were two ways into that, and the second was invisible. The app names new homes "Home 1",
"Home 2" and so on, and it only recognised that exact spelling. Rename one to lower-case "home 4"
and the app no longer saw it — so the next home you added was christened "Home 4" as well, and the
two rows were identical from the moment they were created. Capitals and extra spaces are now
ignored when comparing two names, so neither route is open.

**The dates on your list of homes stopped at midnight.** Every home shows when you last touched it —
"today", "yesterday", "3 days ago". That was measured once, when the screen was first drawn. If you
left the app open overnight, every home still said "today" the following morning, and went on saying
it until something rebuilt the screen. Nothing was lost; the dates were simply a day behind. They now
turn over with the calendar, including on a phone that was asleep at midnight.

**A scanned plan with more than 25 rooms lost the extra rooms without a word.** After a scan the app
would say "we found 28 rooms", you would tap through, and the drawing grid would hold 25. The other
three were gone — not in the list of things we could not use, not mentioned anywhere. The grid
genuinely cannot hold more than 25 rooms at a size a finger can hit, so we have not changed that.
What has changed is that the app now names the rooms that will not fit, says how many the grid holds,
and says plainly that a room which is not on the grid is not counted in the score — and how to add it
yourself. This affects large plans and whole-floor drawings, which is exactly the sort of sheet the
reader hands back as a long room list.

### Tuesday 11 August, night — fourteen things that were still wrong, found by arguing with ourselves

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.14.0/vastufirst-v0.14.0.apk

We went back through every defect anyone had ever written down for this app and checked each one
against the app as it stands, because most of that list had quietly been fixed and nobody had said
so. Then a second reader tried to prove each survivor was imaginary. Fourteen survived and are fixed
here. Three of them matter.

**"Delete all my data" was leaving photographs of your home on the phone.** The button promises it
permanently removes everything. It emptied both of the app's databases and left behind every picture
taken with the in-app camera — and nothing in the app had ever removed one, so they only piled up.
Somebody handing their phone to a shop, having been told everything was gone, still had photographs
of their own floor plan on it. Taking a new photo now clears the old one, the delete button clears
the folder, and the warning says so.

**A different property's floor plan could appear under your home — the same fault as last week, by a
door we had missed.** Last week's build closed two of the three ways in. The third: scan a plan, read
its report, go to your saved homes, tap a home you had *started and not finished*, and finish it —
and its report opened with the other property's photograph under "Your home, as we read it". Worse,
"change where the front door is" then invited you to mark a door on that wrong picture, and the door
you marked was measured against the wrong home and applied to yours. The front door is the single
biggest thing in the score. Closed properly this time.

**The reading screen promised "a few seconds" and could sit dead still for over two minutes.** Nothing
on that screen moves, so a slow read is indistinguishable from a frozen app — and the natural
response is to force-close it and lose the scan. It now says "Still reading — a detailed plan can
take up to a minute", then "Taking a second look at your plan". And when a read did fail, every
cause printed "Check you're online", so people with perfect signal were sent to fix their Wi-Fi when
our own reader was slow. It now says our reader didn't answer in time, because that is usually the
truth.

**The other eleven, briefly:** a crash report was deleted even when no email app opened, so you would
think you had sent it; the back arrow jumped two screens if you double-tapped it; "start this home
again" quietly kept the compass bearing from the previous home; "Step 2 of 3" is gone, because two
different screens both claimed to be step one and the upload path is five screens; "A few more
things" had two buttons doing the same thing, so "Back" looked like it discarded your answers when
it saved them; plans that print every measurement twice were wrapping every row on the checking
screen; Settings offered a choice of AI reader in builds that have no key to call one; and if your
phone ran out of memory mid-scan you came back to a screen offering to confirm a reading of zero
rooms — it now says the reading was lost and offers to read the plan again. Two more were in the
payment code, which is switched off, and are fixed before it is ever switched on.

### Tuesday 11 August, late — three things from the original list, now in the app

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.13.0/vastufirst-v0.13.0.apk
**This is the one to install.**

**Every room on "Check what we read" now tells you how it reads and which way it faces.** That
screen shows your own plan with the rooms we found listed underneath, so you can hold it up against
your paper. Until now each row gave you the room's name and the size printed on your sheet and
nothing else — you had to reach the report before you learned that the kitchen we found sits in the
south-east and reads as already right. Each row now carries both: the same one word the report uses
— *already right*, *not ideal*, *needs fixing* or *not rated* — and the direction spelled out. The
size printed on your plan is still there; nothing was traded away for the new labels.

**To make that possible, the app asks which way North is one step earlier.** A room has no
direction until North is marked, so for as long as North came *after* the checking screen there was
nothing true to put on those rows. Uploading a plan now goes: read the plan → mark North on your own
picture → check what we read → mark the front door, but only if your plan did not already name it →
your report. Same number of steps, better order, and the last one still opens the report directly.

**The AI model names are off the customer's path.** The screen you land on after a plan is read
carried a section headed "Which AI read it · testing", a line naming the model that read your plan,
and a button per model offering to send it again. That was a testing tool of ours sitting in the
middle of a paying customer's journey. It is gone. Choosing which reader to use is still available;
it lives in Settings, where it also survives trying the same plan again, which the old buttons did
not.

**The report is shorter again — our own wording is down from 451 words to 373.** Nothing was
removed: every finding, every reason, every remedy and every Vastu term is exactly as it was,
including the paragraph explaining that your front door is read on the tradition's 32 named
positions and is not counted twice. Only the joining words went.

**And one thing we found while checking the above.** If your plan's picture ever fails to open, the
front-door screen shows a card saying you can carry on without marking it. At the largest text
setting that card was cutting its own sentence off mid-word. It now shows the whole thing.

### Tuesday 11 August, evening — we read the whole app end to end, and fixed what we found

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.12.0/vastufirst-v0.12.0.apk
**This is the one to install.**

We went through every journey in the app — first launch, uploading a plan, drawing one by hand, your
saved homes, the report, settings — and looked at every screen the build draws, at five phone sizes
and text settings. This is what that turned up. Nothing new was added; all of it is the app telling
the truth about itself.

**A saved home could show a different home's floor plan.** This is the one that mattered most. Once
you had uploaded any plan, the app kept that picture for the rest of the session and drew it under
*every* home you opened afterwards — a home you had drawn by hand, a home you reopened from your
list — under the heading "Your home, as we read it". Your score and your rooms were always your
own; only the picture was somebody else's. Tapping "change where the front door is" then opened that
wrong picture to mark a door on. A saved home never has a photograph stored, so there was no case
where showing one was right. It is gone.

**The offer to unlock the report was overstating what you get.** The bar at the bottom of the free
report said "6 more findings, with the reason and remedies for each". It was adding up two different
things: problems, and rooms. Most of the rooms it counted are rooms the same report calls *already
right* — nothing is wrong with them, so there is no remedy to give — and a room that does have a
problem was being counted twice. The two are now counted separately and the sentence says only what
paying actually reveals. The ₹699 page had the same trouble: two of its four selling points were
things the free report already hands over in full, including your front door. Both now describe
something you genuinely cannot see without paying.

**The report gave two different counts of your own rooms.** The bar near the top said "How your 10
rooms read" while the list further down said "Your rooms (11)". The first number was three figures
added together, and one of the three was counting *problems* beside two that count rooms — so one
room with two problems pushed it up, and rooms the tradition does not rate were missing from it
altogether. All three now count rooms, and the heading no longer claims a total.

**A room that is only middling wore the same red warning as a real fault.** The summary counts your
rooms as "already right", "not ideal" and "need fixing" — and then the list underneath used none of
those words. Every room from the last two groups was marked "Review" in the same alarm red. On a
good home the page could say "reads well throughout, nothing the tradition counts as a defect", show
zero under "need fixing", and still put a red mark on a kitchen right below. The list now uses the
same four words as the summary, and middling rooms are amber. Nothing has been softened: a real
fault is still red and still says so.

**The report pointed you at a screen the app no longer has.** Three of the things it says it could
not check told you to answer some extra questions "on the score screen" — a screen removed last
week. They now name the button that is actually on your report. A fourth, about a mirror facing a
bed or a beam over one, promised to check it if you answered more questions, and there has never
been a question for it. It says plainly that we do not check that one, and why.

**And on a plan that prints ENTRANCE or FOYER**, the room list used to say your front door was "not
rated — the tradition does not place this kind of room", on the same page that reads your front door
in full and calls it the single most important thing in the whole reading. That row now says where
its reading is.

**A button named a screen it never opened.** From a finished report, "change where the front door
is" led to a screen whose green button said "Next — mark North" — and pressing it took you back to
your report instead. Both versions of that screen now say where they go.

**Anyone who had not finished a home could not reach the privacy policy at all.** On a fresh install
the app opens on the first question, and the only way into Settings — and through it the policy, the
sources page and "delete all my data" — was a gear on the saved-homes screen, which you only see
after finishing a whole home. There is now a Privacy link on the first screen, which is where the
person who wants to read it before trusting us with their floor plan actually is.

**Turn the phone sideways while drawing and every control vanished.** The plan filled the width and
kept going — about one and two-thirds of a screen tall — so you saw the top of your home and nothing
else: no plot-size keys, no room list, no button to go on. The plan is now sized to leave room for
the controls underneath.

**Three smaller ones.** On a phone set to a right-to-left language the score read backwards — "10 /
3.1" instead of "3.1 / 10". Settings said the app reads "8 zones"; it reads nine, the eight
directions and the centre, and the centre is on your report by name. And the price screen led with
₹699 in the largest type on it while nothing is actually charged in this version — the caption
beside it now says so, in the same place your eye lands first.

**What is still open, and honestly.** Paying is still switched off and waiting on your decision about
how the ₹699 is collected. The report still cannot be sent to anyone — no share, no PDF — and that
is the next thing worth building. And when the app cannot work out where your rooms sit, it still
hands you a grid of squares to drag; placing them by tapping your own plan instead is still ahead.

### Tuesday 11 August — your report now uses the names printed on your own plan

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.11.0/vastufirst-v0.11.0.apk
**This is the one to install.**

**Your report calls each room what your plan calls it.** If your drawing says MASTER BEDROOM 1 or
ATTACHED TOILET 1, that is what the room list says — not our own generic "Master" or "Bedroom 2".
Until now the checking screen showed your words and the report quietly swapped in ours, so the same
room had two different names two screens apart. Your words now carry all the way through, and they
survive saving a home and opening it again later. A home you draw by hand still gets our names,
because there is no printed plan to read them off.

**The app skips the "mark your front door" question about twice as often.** It has always been able
to read your door off the plan when the plan names its own entrance — but we had never counted how
often that actually happened, so we counted it, across every plan we already hold. The answer was 7
plans in 24. Nearly every plan that still asked did so for one reason: it prints PORCH or VERANDAH
rather than the word "entrance". Those are the covered way in, so the app now reads them too, and
the number is 13 in 24. It still says on screen which words on your plan it read the door from, and
you can still move it. Where it is not sure, it still asks — a front door in the wrong place is the
most expensive mistake this app can make, so a question is cheaper than a guess.

**The picture of your plan is about a third bigger**, on both the checking screen and the report. It
had ended up filling roughly two-thirds of the width, which made a floor plan hard to read on a
phone. The cost is about one room row before you scroll.

**The report reads shorter again.** Another one word in eight of our own wording is gone. Nothing
about your home has been removed: every finding, every reason, every remedy and every Sanskrit name
is exactly as it was — only our joining words went.

### Monday 10 August, evening — the app now asks you for two things, and then just tells you

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.10.0/vastufirst-v0.10.0.apk
**This is the one to install.**

**The whole path through the app is shorter.** Photograph your plan, say which way North is, and
you are looking at your report. The free summary screen that used to sit in between — a number, a
picture and the three worst problems, followed by an offer to read the report — is gone. It was a
summary of a document you were about to be handed, shown on the way to being handed it.

**Your rooms are now one list, worst first.** Each room shows its direction and a single word —
**Review** or **Aligned** — and opening one tells you why, where the tradition says it, and what to
do about it. The report used to split your home across three sections you had to choose between,
which meant "where is my kitchen?" had three possible answers depending on how the kitchen had
scored. Nothing has been removed: every problem the report raised before it still raises, with the
same reason and the same suggestions.

**Tap a room on your plan and it lights up in the list. Tap it in the list and it lights up on the
plan.** Every room we read is outlined on your own photograph, so you can see what is tappable
rather than hunting for it. On the checking screen the plan now stays put while only the list
scrolls, and more of your rooms fit on screen at once.

**Marking your front door and marking North both show you what to do.** A ring travels around your
home's outline until you tap a wall; a ring pulses on the compass dial until you turn it. Both stop
as soon as you have done it.

**After you tap "read my home" there is a short pause with a progress bar, and then your score
counts up to its number.** Worth knowing: the app works your score out in a fraction of a second.
That pause is deliberate, to let the moment land — it is not the app struggling.

**Two things have been taken away on purpose.** The score no longer moves while you turn the
compass dial, because a number that changes as you turn invites you to hunt for the best-scoring
North rather than the true one. And "use my phone's compass" is gone; North is set by hand. That one
has a real cost and you should know it: if North is set wrongly, every direction in the report is
wrong while still looking right. The screen still asks you to confirm what North means for your own
kitchen before it scores anything.

**Small things:** the report opens with your own photograph rather than our drawing of your home,
with buttons under it to change North or the front door. The report reads shorter again — our own
wording, never the tradition's. And the choice of which AI reads a plan has moved into Settings,
out of the way.

### Monday 10 August, later — the boxes on "check what we read" now match the rooms

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.9.2/vastufirst-v0.9.2.apk
**This is the one to install.**

**When you tap a room on the "check what we read" screen, the shaded box was bigger than the room
it was pointing at.** Not by a lot, and not on every room — but reliably on the small ones. A toilet
would be shaded about a tenth larger than it really is, while a big living room was fine, and it
made the whole screen look approximate at exactly the moment it is asking you to confirm we read
your plan correctly.

**The cause was a habit of the plan-reading service, not of the app.** It draws a box around each
room with a small margin left over — roughly five inches of extra wall, added the same whether the
wall is four feet long or eighteen. On a small room that is a tenth of it. On a large one it
disappears.

**Your plan already prints the answer, so we now use it.** Where the drawing says "KITCHEN 8'1" X
9'5"", we shade that size, in that position. Measured across every test plan we hold, the rooms on
a page went from disagreeing with each other about their own plan's scale by as much as double, to
agreeing exactly.

**Rooms are also drawn the right way round now.** A bedroom that is taller than it is wide was
sometimes shaded wider than tall, which is the sort of thing you notice immediately and cannot
un-see. It now follows the printed measurements, the same way the layout behind your score already
does — so the picture and the score agree.

**Your score is untouched by this.** It is the same number, worked out the same way, from the same
layout. This changes only what you are shown while checking our reading.

**Where a plan prints no sizes**, nothing changes — those boxes stay as they were, and the screen
still says "roughly", because that is what they are.

### Monday 10 August — the penalty on a room that only clips a wrong area was double what it should have been

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.9.1/vastufirst-v0.9.1.apk
**This is the one to install.**

**Last week's fix was right but only half applied.** A room that overlaps a place it should not be
now keeps its marks in proportion — a room a fifth over the line keeps four fifths of them, which is
fair. But the separate penalty added to the home's total did not follow the same rule. It reached its
full weight as soon as a room was merely *half* over. So that same room kept four fifths of its marks
and was charged two fifths of the penalty: one corner counted against the home twice, at two
different rates.

**The penalty is now charged at exactly the same proportion as the marks.** A room a tenth over the
line costs a tenth of the penalty. Only a room genuinely built in the wrong place costs all of it,
exactly as before.

**Across the real home plans we test against, the typical score went from about 4 out of 10 to
about 5, and every single one of the eight improved. None went down.** The best-laid-out home still
scores 10 out of 10, and the worked example we check every build against is unchanged.

**Nothing was hidden to lift those numbers, and that was checked rather than assumed.** Before
changing anything we measured eight different ways of making scores fairer against every test home.
Most of them worked by simply not mentioning some problems any more — one of them would have stopped
telling you about eighteen of the thirty-seven problems those homes have. **The one we chose removes
nothing.** Every problem the report raised before, it still raises, with the same reason and the
same suggestions.

**One thing worth knowing while we were in there.** We checked whether the front door was dragging
scores down, since most door positions are considered unfavourable. It is not — only one of the eight
test homes has its door in an unfavourable position at all, and making that position cost less does
not move the typical score at all. So we have left it alone rather than change something that reads
as generous but fixes nothing.

**If you saved a home in an earlier version, its score will have changed.** The app now tells you so
and explains why in plain words, rather than simply showing a different number the next time you open
it.

## Week of 3–9 August 2026

Thirteen new versions this week. The short version: **the app stopped redrawing your home and started
working on your own plan instead**, a better plan reader went in, the whole app was read through end
to end and fixed in three rounds, the question of languages is settled — the app is English — **the
report itself was rebuilt so it can actually be read**, with the entrance, kitchen and toilets now
free, and **the scoring was found to be harsher than it should have been, and corrected**.

### Sunday 9 August, last of the day — the scores were harsher than they should have been

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.9.0/vastufirst-v0.9.0.apk
**This is the one to install.**

**A room that only clipped the corner of a place it should not be was being treated as though the
whole room were sitting there.** The app divides a home into nine parts, and some rooms are not
meant to occupy certain ones. If a bedroom overlapped a forbidden part by a corner — five square
feet on a thousand-square-foot flat was enough — that bedroom lost every mark it had, exactly as if
it had been built entirely in the wrong place. Worse, the same corner was counted against the home a
second time in the overall total. One small overlap, charged twice.

**On real flats this was the difference between a fair reading and a discouraging one.** In an
ordinary home something almost always sits over the middle of the plan, and the middle is one of the
places most rooms are not meant to be. So home after home came out at one or two out of ten, no
matter how sensibly it was laid out.

**A room is now marked down by how much of it is actually in the wrong place.** Mostly where it
should be, with a corner over the line, and it keeps most of its marks. Genuinely built in the wrong
place, and it loses them all, exactly as before.

**Nothing has been hidden to make the numbers look better.** Every problem the report listed before,
it still lists, in the same words, with the same reason and the same suggestions. That was the line
we would not cross: the score is our own invention and can be corrected, but what the tradition says
about your home is not ours to soften. Only the number moved.

**Across the real home plans we test against, the typical score went from about 2 out of 10 to about
4**, and the worst of them from 0.5 to 3.1. Homes that were genuinely well laid out were always
scoring well and still do.

**Separately, a house could be called "long and narrow" when it was not.** A home whose proportions
sit exactly on the line between ordinary and elongated could be judged either way, depending on
nothing more than where on the page it had been drawn. It is now judged on its shape alone, and a
home exactly on that line counts as ordinary.

### Sunday 9 August, earlier — the front door is filed where it belongs

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.8.1/vastufirst-v0.8.1.apk
**This is the one to install** — the rebuilt report from earlier today, with three things put right.

**Your front door was always listed under "already right", whatever it actually said.** On a home
whose doorway the tradition counts unfavourable, tapping the section that promises good news showed
that door, marked unfavourable, as its very first item. The reading was correct; the heading was
wrong — and a heading that argues with what sits under it makes every other heading on the page
harder to trust. The door now goes wherever it reads: with the things that are right when it is
favourable, with the things to fix when it is not, and with the questions the schools argue about
when the sources genuinely differ.

**The three counts at the top now line up** as one neat row on a narrow phone instead of one box
sitting a line short of its neighbours.

**And the bottom of the free report is now checked before every release, not just the top.** That is
the half where the rooms you have not paid to read are listed, so it is the half worth watching.

### Sunday 9 August, earlier still — the report is rebuilt, and three rooms are now free to read

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.8.0/vastufirst-v0.8.0.apk

**The report now opens by telling you how the home did.** Until this build it opened straight into
the front door and never gave an overall verdict at all — you had to read to the end to find out
where you stood. The first thing on the screen is now the score, one plain sentence, and a single
band across the whole home showing how many rooms are already right, how many are not ideal, and how
many need work.

**What is right is shown before what is wrong.** "Already right" used to sit underneath every
problem, so someone with a perfectly decent home reached the end feeling told off. The balance is now
the second thing they see.

**One long scroll became three short ones** — what to fix first, what is already right, and what is
worth knowing — with the count on each. And every finding is now a single line you tap to open: the
room, its direction and how it read are always on show, and the whole reason, the Sanskrit name, the
deity, where the rule comes from and every remedy sit one tap underneath. **Nothing was taken out.**
Open everything and the report is exactly as long as it was; it simply no longer arrives all at once.

**Your entrance, kitchen and toilets are now free to read in full.** They are the three the tradition
weighs heaviest and the three most people already have an opinion about before they open the app.
Every other room still shows its name and how it read — only the reasoning behind it is part of the
₹699. The score and the number of problems are never hidden behind the price; a free result that
hides how many faults a home has, to sell the number, is not something we will build.

**And one real fault, found by looking at the screens rather than by any test.** If you were buying a
home, or already living in one, the report's top recommendation was to *move or resize the room on
the drawing* — advice that only makes sense while a plan is still on paper, and the opposite of what
this app promises those two readers. It had been there since the report was first written. A buyer
and a resident now see only remedies they can actually carry out.

### Sunday 9 August — the app is English, and that is now a decision rather than a wait

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.7.10/vastufirst-v0.7.10.apk

**VastuFirst is an English app, and it is staying that way.** Until this build the first screen
carried five greyed-out language buttons — Hindi, Tamil, Telugu, Marathi, Bengali — under the line
"English for now, more languages soon". They are gone, and so is the plan behind them. The screen now
ends on Continue, and the three "what brings you here?" cards sit higher up the page than before.

**The honest reason.** Most of the words in this product are not buttons and headings. They are the
Vastu writing: why a room in that direction is a problem, what the tradition attaches to it, what you
can do instead. Translating that properly means finding a person who reads Vastu, once for every
language — and running rule text through a machine translator would produce something confident and
wrong, five times over. That is not a shortcut worth taking, and a promise sitting on the first
screen with nothing behind it is not worth keeping. So the promise comes off.

**One thing that has not changed, and should not:** the app still writes numbers the way your own
phone writes them, so a phone set to a language that uses a comma still shows 4,7 rather than 4.7.
That is your phone's own setting rather than a translation of the app, and it stays.

**And one small thing found by looking at the screen rather than by any test.** On a phone set to the
largest text size, the green tick that confirms which option you have picked was being drawn bigger
than the circle around it, so it came out as a bare diagonal slash. The circle now grows with the
text instead of cropping the tick.

### Thursday 6 August — the scan flow stops redrawing your home

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.7.9/vastufirst-v0.7.9.apk

**Your own plan is now the picture the app works on, from the first screen to the last.** Until this
build, scanning a plan ended by handing you our redrawn version of it — a grid of squares — to mark
your front door and North on. Every complaint ever made about scanning has been about that redrawing
and never about the photo, so the redrawing is out of scanning altogether. You check the rooms on your
plan, tap the wall your front door is on **on your plan**, and turn the compass around **your plan**.
The drawing grid is still there for anyone who wants to draw a home from scratch; it is simply no
longer part of reading one.

**The plan picture is now as large as the screen allows.** It was sitting at about half the width it
could have used, which made checking it against the paper harder than it needed to be.

**A long balcony is read as one balcony.** A plan that dimensions one continuous balcony in three
pieces — because three rooms open onto it — was being read as three separate balconies. It counted as
three in the score, too. It is now one, and the app still prints all three of the sizes your sheet
gives so you can check them against the paper.

**And where a plan prints its own entrance, the app no longer asks you where the front door is.** If
the sheet says ENTRY or FOYER, it reads it and tells you which wall it decided on, with a way to move
it. It only asks when the plan does not say. The front door matters more to the score than anything
else in the reading, so it says what it worked out rather than deciding quietly.

**Small thing, useful thing:** the version number inside the app now matches the version you
installed. It had said 0.7.0 for the last eight releases, so there was no way to tell one build from
another on your phone.

### Wednesday 5 August — plans that were being refused now read, and the report got shorter

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.7.8/vastufirst-v0.7.8.apk

**The app was turning away real floor plans, and that is now fixed.** It refuses 3D marketing pictures
on purpose, because they produce confident, wrong answers. But the test it used was looking at
*styling* — furniture, colour, shadows — so a perfectly flat, perfectly measurable plan that happened
to be furnished and coloured got rejected as a 3D render. It now asks the only question that actually
matters: **was this picture taken from straight above, or at an angle?** A tilted photograph cannot be
measured, whatever it shows. A furnished one seen from overhead can.

**And when it does refuse, there is now a way forward.** "Show me what you read" gives you the room
names it found, without costing a second scan. What it deliberately will **not** do is draw you a
layout: when a picture is genuinely taken at an angle, every shape in it depends on where the camera
stood, so a drawn plan would look confident and be wrong. Names are the part it reads reliably;
placing them stays with you.

**A home the app could not read is now named, and you can remove it.** These used to sit in your list
as unidentifiable rows with no way to clear them. Each one now shows which home it is and when it was
made, with its own Remove — and the confirmation tells you the real cost of removing it: a future
update might have been able to rescue it, and removing it ends that chance. Healthy homes still have
no delete; that is a separate decision.

**Dates on your saved homes stopped getting cut off** at the largest text sizes.

**The report reads shorter without losing anything.** Every zone's identity was being explained twice
on the same card. Those repeats are gone — the report is about a sixth shorter — and nothing that
makes it worth ₹699 was touched: every deity, element and Sanskrit name stays, and so does every
sentence where the report admits a limit, such as the road rule it shows you but does not count in
your score.

### Tuesday 4 August — a better plan reader, and the whole app read end to end

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.7.4/vastufirst-v0.7.4.apk

**The app reads plans with a different, better engine now.** Several were tested head to head on the
same real sheets. The one now in use reads plans better than the old one on every sheet tested, and
costs about **9 paise a scan instead of 21**. A second, stronger reader is called only when the first
one says it cannot use the picture — never routinely — so the cost stays where it is.

**Two things on your own plans were being read correctly and then thrown away.** The maid's room on
your sheet was transcribed perfectly every time and discarded, because the app only knew the singular
spelling of the word. And where a sheet prints a half-inch as a fraction, the readers type it out in
three characters and the app could not parse it — which made it give up on a fully dimensioned
eighteen-room plan as "too many rooms". Both fixed: **your tower plan now draws all sixteen of its
rooms.**

**You can now check a scan against your own photo rather than our grid** — the first version of what
Thursday's build finished. The scanned picture stays on screen with the rooms listed beside it, and
tapping a room shades roughly where on the picture it was read.

**Then the whole app was read end to end, as a stranger would, and fixed in three rounds.** The worst
of what that found:

- **The app could lose your place if your phone killed it mid-flow** and leave you on "Reading your
  home…" forever. It now picks its own work back up.
- **The privacy card was naming the wrong company.** The plan reader changed, and the card that asks
  your permission still named the old one. It now says exactly who sees the photo and what they are
  asked — and because the wording changed, everyone who agreed to the old wording is asked again.
- **"Delete all my data" was leaving every half-finished home on the phone.** It now means all.
- **Opening a saved home after a rules change quietly rewrote its score** without the card that is
  supposed to explain the change first. That silent rewrite is gone.
- **Room labels could go blank** on small tiles, and the ₹699 row broke into one character per line at
  large text sizes, with the buy button pushed below the fold.
- **Every screen before the report now reads in about half the words** it used to.

---

## Week of 28 July – 3 August 2026

### Monday 3 August — a half-drawn home waits for you, and a saved home can be corrected

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.6.6/vastufirst-v0.6.6.apk

**If you stop halfway through drawing a home, it now waits until you ask for it back.** Before, an
unfinished home was pushed at you: whatever you had half-drawn came back the next time you opened
either the drawing screen or the upload screen, and the only way to a blank grid was to notice a card
and press "start this home again". Worse, starting a second home wrote over the first one's only copy.
Now every unfinished home gets its own row in a "Still to finish" group above your saved homes,
showing how many rooms are on it and when you last touched it — and no score, because it has not been
through the scoring yet. Tapping that row is the only way back into it, and the ✕ asks you to confirm
before it throws anything away.

**"Take a photo" now opens the camera.** It was opening the photo gallery — the same picker as the
button above it, just under a different name — so anyone holding a printed plan had no way to
photograph it from inside the app. It opens the camera now. **The app still asks for no camera
permission**, because it hands the job to your phone's own camera app rather than taking the picture
itself. That was deliberate: the app's promise of a single permission is worth protecting.

**A home you have already saved can have its rooms and its North corrected.** Renaming was the only
thing a saved home offered, so a wrongly marked North — which the entire score is built on — meant
deleting the home and drawing it again from scratch. Two buttons now sit directly under the coloured
plan picture, where you would notice something is wrong: change the rooms or the front door, and
change which way North is.

**Buying a home is now offered before building one, and the report respects the difference.** Most
people opening this app are looking at a home somebody else has already built. Until now, a buyer got
exactly the same report as a builder: every problem headed "✦ Change the layout — free now", and an
opening line promising nothing had been built yet. You cannot move a wall in a flat you are only
considering buying. For buyers, and for anyone already living in the home, the report now drops the
layout advice altogether and gives remedies instead.

### Scanning a floor plan — working, but still being fixed

**This is the part of the app still under active work, and it is fair to call it in progress.** Since
Sunday it has been through four rounds of fixes, each one driven by a real plan sheet rather than a
guess, and each result checked by looking at the drawn plan next to the paper it came from.

**What is better now:**

- **The app reads the sizes printed on the plan.** Most builder sheets print something like
  `3.72m X 4.50m` under every room name, and we were reading the name and ignoring the size — so
  rooms came out as identical stock boxes. Across nine real plans, 116 of 129 rooms now come back at
  the size their sheet prints. On a sheet that prints no sizes, it invents none.
- **Rooms stopped disappearing.** A rule meant to ignore dressing areas was quietly deleting real
  rooms — nine toilets, a prayer room, balconies, a study and a servant's room across the plans we
  test against, including the toilet off your own master bedroom. Every named room now survives to
  the grid.
- **Eleven ways real sheets write room names** — `BED RM.-01`, a bare `KIDS`, `SERV. RM`, `TOIL`, a
  hand-lettered `Pojo` — used to come back as "we didn't recognise this name". They are understood
  now. One hand-drawn sheet went from 8 of its 12 rooms placed to 11 of 12.
- **The home fills the grid instead of floating inside it.** A rounding margin was pulling whole
  rooms off the outer wall they sit against. Your own flat now reaches its own west wall, and its
  living/dining is finally drawn wider than deep, the way your sheet prints it.
- **A balcony no longer towers over the bedrooms.** When a strip like a balcony prints only one
  dimension (`BALCONY 6'-0" WIDE`), that number is how deep the strip is — we were reading it as no
  size at all, so the balcony kept its oversized sketch while every properly sized room shrank around
  it. On your 336 sq ft plan it was taking up a quarter of the page.

**What is still wrong, in the order you put it:**

1. **A small home still gets a large, mostly empty grid.** A 336 sq ft one-bedroom is drawn on a grid
   sized for a villa, so the cells are huge and you have to scroll past empty space. Giving small
   homes a smaller grid is a real change to the drawing screen and will come with its own build.
2. **A sheet with a builder's logo and branding on it still confuses the reader** and pushes rooms to
   the left of where your sheet puts them. A clean copy of the same sheet reads close to the paper.
   The open question is whether a badly confused reading should hand you the "place the rooms
   yourself" screen instead of drawing something confidently wrong.

⚠ **Next time you scan a plan, please put the drawn result next to the paper and tell me what is
off.** The scans I can run here are only ever as good as the sheets I have.

### Sunday 2 August, later — reading a plan properly

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.6.1/vastufirst-v0.6.1.apk

**You sent a screenshot of your own flat scanned in, and you were right: it was not good enough.**
Ten small boxes with empty squares between every one of them, on a plan where every room shares a wall
with its neighbour — and then the app asked whether your home was "cut off" in the north-west, pointing
at the space beside your master bedroom. Neither answer to that question was right, because the
question was wrong.

**What was actually happening.** The app rounds each room onto a grid of squares. It was rounding every
room separately, which only keeps two rooms touching if the plan reader reports their shared wall at
exactly the same number. It never does — it draws just inside the wall, and wobbles a little on every
edge — so one room's right-hand wall came back a hair to the left of its neighbour's left-hand wall,
they rounded to different squares, and a gap opened between two rooms that touch in your real flat.
Every room did that to every neighbour, which is why the whole plan fell apart instead of just
loosening slightly.

**The fix.** Two walls within half a square of each other are now treated as the same wall before
anything is rounded. Rebuilding your sheet the way the reader actually sees it: **41 of 80 squares were
empty, in one hole big enough to swallow three rooms — now 26 in four small ones**, and every real
join is back: master bedroom to bedroom, master toilet under the master bedroom, toilet to living,
kitchen under living. What is still empty is the true shape of your flat, which really does have blank
space at the top-right and below the two toilets.

**And the "is this part of your home?" question now only appears for a genuine missing corner** — it
has to sit in a corner of the plan and be big enough to be a piece of building. Loose space between
rooms is simply counted as part of your home, and the app says so instead of asking.

⚠ **Please re-scan your plan on the next build and tell me whether the rooms now sit against each
other.** I have matched it against a faithful rebuild of your sheet, but only your phone and your real
plan can confirm it.

### Sunday 2 August — the prayer-room decision, applied

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.6.0/vastufirst-v0.6.0.apk

**You decided where the prayer room belongs, and the app now follows it.** North-east is the right
place, north and east are fine, and no position is treated as a fault — including the centre, which is
where the old texts put it. That last part was deliberate: marking the centre as a fault would mean the
report calling one school's advice a defect on the same page where it prints that advice. We decline
that reading; we do not condemn it.

**What it did to the numbers.** Prayer rooms were not scored at all before, so every home with one is
now read differently. On the sample home you have been shown, the prayer room is in the north-west, and
the score comes out at exactly the same number it had before — the new room pulls the average down by a
quarter of a point and that rounds away. **That is a coincidence of the arithmetic, not a design goal.**
A home with its prayer room in the north-east will score higher than it used to; a badly placed one will
score lower.

**Anyone who already saved a home is told.** The first thing they see is a card explaining what changed
in ordinary words, with their old score and their new one side by side, and one button. Nothing is
rewritten until they have read it. Homes whose number did not move are still listed, saying so — going
quiet because the maths happened to land in the same place would not be honest.

**Two things fixed by looking at the screens rather than by any automated check.** The "where the schools
disagree" section — the part that admits the tradition contradicts itself — had never once appeared in a
screenshot, because it sits at the bottom of a long report. When we finally photographed it, it read like
our own private notes: *"Idols on W/SW wall"*, *"NE/N/E benign, S/SW/SE/NW harmful"*. Every line is
rewritten in plain words with every direction spelled out. And the small "8 zones / 16 zones" switch at
the top of the report was losing its first letter at large text sizes — a customer with big text saw a
word with a chunk missing.


### Saturday 1 August, late — the report release

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.5.0/vastufirst-v0.5.0.apk

The report is the thing a customer pays ₹699 for, and until today it explained almost nothing. This
release is entirely about fixing that. **Open the report on the sample home and read it end to end —
it is a different document.**

**Every problem now has a reason you could repeat to somebody else.** Before, a problem was a room
name, a direction and a single line — and the catch-all line said "this room sits in a zone its
placement rule prohibits", which tells a paying reader nothing at all. Now each one says what that
direction *is* in the tradition — its Sanskrit name, its presiding deity, its element, what the
tradition attaches to it — why the tradition objects to that room being there, and where the room
belongs instead.

**Every problem now has remedies for that problem in that direction.** Before, thirteen of the
fifteen problems offered the same two lines: move it, or do a Vastu Shanti puja. There were only six
remedies in the whole app. There are now twenty-eight, and each problem draws the ones that actually
apply to it — where to stand the cooking platform, which way to sleep, what to keep out of a
north-east store, and so on.

**And where the tradition genuinely has no remedy, the report says so** instead of inventing one.
That sentence appears above the remedies on the problems it applies to: the texts say where a toilet
belongs, and record no cure for putting it somewhere else. Not making Vastu up is the whole point of
this product, so a remedy invented to fill a table would have been the worst thing we could ship.

**Every remedy now says where it comes from** — from a classical text, from traditional practice, or
modern 20th-century practice — right on the line. Before, a rock-salt bowl someone invented in the
1900s and a rite prescribed in the Mayamatam arrived on the page looking exactly alike.

**Rooms rated "not ideal" now appear in the report.** ⭐ This was the most serious of the lot. They
fell between the problems list and the already-right list and appeared *nowhere* — while the free
score screen counted them in "N more issues" to justify the ₹699. We were selling issues the report
never showed. They have their own section now, each with why it is not ideal and where the tradition
would put that room, and the section says plainly that none of them is a defect.

**Rooms that are already right now say why.** Being told why something is right is worth as much as
being told why something is wrong, and that section used to be a room name, a direction and a tick.

**Your front door has a section at last.** It is the single most important thing in the whole
reading, and the app has always known which of the 32 named door positions it stands on — the names
and their meanings have been sitting in the app since the first build and were never shown to
anybody. The report now names the position, says what the tradition attaches to it, and explains why
the door counts for more than any room.

**The "couldn't check these yet" list stopped printing our internal codes at the customer.** It used
to say things like "· X-09". It now says "Where your water tank and borewell sit", and tells the
reader how to get it checked.

**The free score screen now previews the paid report honestly** — it lists the real sections, with
this home's own numbers, rather than one vague count. And in this build the unlock is one tap and
free, so you can reach all of it without hunting.

**Nothing about the score changed.** No weight, no rule, no direction moved. The sample home scores
exactly what it scored yesterday. This release only changes what the report *says*.

**One thing set up for later:** when you have the Play Store account and send us the signing key,
the release now picks it up by itself. Nothing to remember on the day.

**And two things caught by looking at the screens rather than by any test.** The reasons were being
cut off mid-sentence with "…" on a small phone at large text — the paid writing, unreadable, on
exactly the phones this app is for. That is fixed at the root, and every screen we touched came out
measurably tidier than it was before this release started. The front door was also wearing a red
"Defect" badge it had not earned; it now says plainly whether the tradition counts that doorway
favourable or not.

---

### Saturday 1 August, evening — the accuracy release

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.4.1/vastufirst-v0.4.1.apk

This is the biggest single change to how accurate the app is, plus everything a paid app on the Play
Store needs before it can be sold.

**Homes that aren't a plain rectangle are finally scored properly.** This was the worst problem in
the product. If your home has a missing corner — an L-shape, a notch, the commonest real shape in
India — the app used to quietly treat it as a full rectangle and give it a better score than it
deserved, with no warning at all. It now **asks**: leave part of the grid empty and a card appears
saying "Is this part of your home?", with the corner highlighted, and two big buttons. Answer no and
the missing-corner checks run for the first time. Answer yes, or say nothing, and your score is
exactly what it was before — nobody's existing home moves.

**Your phone's compass can now set North**, without asking you for any permission at all. And better
than that: before it scores, the app now tells you **what your North actually means** — "your front
door is on the west side, and your kitchen is in the south-east" — and the button that carries on is
the one that agrees with it. "Are you sure?" is a question nobody can answer. "Is your kitchen in the
south-east?" is one anybody can, standing in their own kitchen.

**A half-drawn home now survives your phone closing the app.** It comes back, and it says it came
back, with a way to start over. Before, ten minutes of drawing could vanish with no explanation.

**One damaged saved home can no longer wipe out your whole list.** It used to be able to. Now the
rest load and the screen says one couldn't be opened — and nothing is ever deleted.

**The score now says what it looked at.** It has only ever come from your rooms, your front door and
your home's shape, but it read like a complete verdict. There is now an optional step — the water
tank, an underground tank, a big tree, a road pointing at the house — and answering any of them lets
more of the checks run.

**A room sitting exactly on the line between two directions now says so**, while you can still move
it.

**And everything a paid app needs:** the ₹699 checkout is built in full and switched off, saying in
plain words that no payment is taken; there is a real privacy policy in the app; the app now records
its own crashes and offers to email them to us — nothing is sent unless you press send; and the
version we would upload to the store is now built and checked on every single change rather than
being met for the first time on the day it matters.

---


### Saturday 1 August, later — you can now add every kind of room, not just eleven of them

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.3.24/vastufirst-v0.3.24.apk

You noticed that the list of room types when you *add* a room isn't the same as the list when you
*change* a room you've already placed, and that Corridor was missing from the first one. Both true.

Adding offered **eleven** kinds. Changing offered **nineteen**. The eight you could never add were
Entrance, Corridor, Utility, Bathroom, Guest bedroom, Courtyard, Garage and Basement.

**That mattered more than it looks.** When the app reads a scanned floor plan it can produce all
nineteen kinds. So if it read one of your rooms as a Corridor and you deleted it, there was no way
to put a corridor back — you'd have had to start that room again as something else and correct it
afterwards. A one-way door, for eight kinds out of nineteen.

Fixed properly rather than patched: there is now **one** list that both places read, so they can't
drift apart again in future. The eleven you're used to stay in the same order, so nothing you
already reach for has moved — the extra eight come after them, so you scroll a bit further along the
row to reach Corridor.

Nothing about scoring changed.

**One honest note:** the extra kinds sit further along that left-to-right strip, so you do have to
scroll to find them. If you'd rather the strip showed everything at once without scrolling, say so —
it's a small change, but it makes the row of buttons taller and pushes the plan itself down the
screen, which is why it isn't done by default.

### Saturday 1 August — the score now reads out of 10, not out of 100

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.3.23/vastufirst-v0.3.23.apk

A home that used to show **47** now shows **4.7**. A home that showed 8 now shows 0.8, and a perfect
home shows 10.0. It always carries one number after the dot, so a home that scores exactly five shows
"5.0" and never a bare "5" — beside a 4.7, a lone 5 looks like a different kind of number, and this is
a column people compare two homes in.

**Nothing about the scoring changed.** The same home gets the same result, in the same colour, with
the same wording under it — "Strong", "Workable" and so on all fall in exactly the same places. Only
the way the number is written on screen is different.

It changed in every place a person meets it: the big number on the free result, the list of your saved
homes (which is also the side-by-side comparison someone uses when they are choosing between two
places), the live number that moves as you drag the compass, and — for a blind user — the two places
the phone reads the score out loud, which used to say "score 47 of 100" and now say "score 4.7 out
of 10". The small print under the score changed too, because it used to describe the scale by name.

**One judgement call worth knowing about.** A number like 4.7 *looks* more precise than 47 did, and
this score is a summary of a report, not a measurement of anything. So the small print under it now
says so in four extra words — "a summary, not a measurement". If you would rather go further, the
cheapest next step is to show the number next to its word ("4.7 · Workable") so the word carries the
meaning. Your call, not urgent.

**And one thing you will never see, which is the point of mentioning it.** India's languages write
decimals with a dot, and so does English — so writing the dot in by hand would have looked right in
every test we have. It would also have been wrong the moment someone opened the app on a phone set to
a European language, where 4.7 is written "4,7". The app now asks the phone what its language uses
instead of assuming. Nothing to check; it just will not embarrass us later.

### Friday 31 July, later — rooms now match the shape printed on your plan

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.3.21/vastufirst-v0.3.21.apk

You spotted that the passage on your Gurgaon plan came out as a wide flat box when the plan clearly
draws it as a tall narrow strip — and asked whether that throws the score off. It does, and you were
right to push on it.

Checked properly against your sheet: **four of the six rooms that print their size came out the wrong
way round.** The lobby, the kitchen, the bedroom and the passage were all drawn wider than deep when
the plan says the opposite. That matters because a room's Vastu direction is decided by where it sits
in the home, so a room of the wrong shape sits in the wrong direction.

The cause was daft, and now fixed: your plan prints the sizes right next to the room names, we read
them perfectly, and then threw them away — leaving each room's shape to come from the AI's guess,
which is the one thing it is genuinely bad at. Those printed numbers are reliable: on your sheet they
add up to 353 sq ft against the 336 the sheet states, and the difference is just the wall thickness.

Now the kitchen and the living room come out tall, as your plan draws them, and the toilet and bath
come out small instead of full-width bars.

⚠ **Two honest limits.** Only about a quarter of plans print sizes on every room; yours does, many
don't, and where they're missing nothing changes. And this fixes each room's **shape**, not **where**
it sits — the AI's sense of position is still a guess, so on your plan the passage still ends up in
the wrong spot and is marked for you to check. You still confirm every room, as before.


### Friday 31 July — you can now correct a room the app got wrong

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.3.20/vastufirst-v0.3.20.apk
This one installs straight over the previous version — your saved homes are kept.

When you scan a plan, the app reads the room names off it. It is very good at that, but not perfect —
and until now, if it read a room wrongly there was no way to tell it so. Your Gurgaon flat is the
example: the biggest room in it, printed "LOBBY", was read as a corridor.

**Now you can just change it.** Tap any room and pick what it really is, from the app's list of room
types. It works in two places:

- **On the list right after a scan** — each room is now tappable, with a "Change" next to it. This is
  where you will notice a mistake, so it is now also where you can fix it.
- **On the plan itself** — tap a room, and there is a "Change room type" button in its panel. This one
  also helps homes you drew by hand, not just scanned ones.

The score and the report update straight away, exactly as they do when you move a room.

⚠ **Two things worth knowing, because they matter more than they sound.**

**First, this was a bigger problem than it looked.** The advice up to now was "delete the room and
place a new one". For eight of the nineteen kinds of room, that was not actually possible — the list
you add rooms from is shorter than the list the app can read from a plan. So a room read as a
corridor, an entrance, a utility or a bathroom could be deleted and never put back. That is now fixed:
every kind of room the app knows about can be chosen.

**Second, a correction to something I told you earlier.** I said a lobby read as a corridor was scored
too low. Checking it properly rather than repeating it: a corridor is **not scored at all**. So the
largest room in your flat was not counted low — it was not counted. Changing it to a living room does
not nudge the score, it genuinely fixes it.

Nothing else about the plan builder changed.


### Thursday 30 July, later — new versions no longer wipe your saved homes

A real fault, found because the owner had to uninstall the app to install each new version: **every
build we published was stamped with a different signature**, and Android will not install an update
whose signature has changed. The only way in was to uninstall — which deletes everything the app has
saved. Every home you had drawn was being destroyed by every update.

Fixed. Every build from now on carries the same signature, installs straight over the previous one, and
keeps your saved homes. There is also now an automatic check that refuses to publish a build that would
break this again.

⚠ **One last time only:** to move to this version you do have to uninstall first, because the previous
version's signature can't be recovered. After that, updates just install.

### Thursday 30 July — the app now actually reads your plan

**Try it:** https://github.com/aucksy/vastuFirst/releases/download/v0.3.16/vastufirst-v0.3.16.apk

Up to this point, "upload a plan" was a working screen in front of a switched-off reader: it replayed
a few readings we had recorded during testing, so whichever plan you picked, you saw the same rooms.
That is now connected properly. Upload a plan and it reads **your** plan.

Three things worth knowing:

- **It asks first.** Before the very first plan is read, a short screen explains that the picture
  leaves the phone, who reads it, that it is only asked to read the room names, and that we keep no
  copy. Everything else in the app — drawing, the score, the report, your saved homes — still happens
  entirely on the phone. You can switch plan reading off again at any time in Settings.
- **Two plans a minute.** The free reading allowance is small. A third plan straight away is asked to
  wait about a minute; drawing by hand always works instantly. This is fine for your testing and will
  need a paid allowance before real customers use it.
- **A plan costs about 15 paise to read**, unchanged from last week's estimate.

**Still true, and worth repeating:** it reads room *names* very well and often does not know *where*
the rooms are. On a straightforward house plan it places them for you to check; on a busy apartment
sheet it hands you the list and you place them. It will never guess your front door — you tap that
yourself, because that single choice moves the score more than anything else.

Work started on **"scan your plan"** — upload a photo or PDF of your floor plan and have the app read
the rooms for you, instead of drawing them all by hand. This week built and tested the part that
turns what the AI sees into rooms on your grid. It is not yet something you can tap in the app; that
comes next.

### What we learned by testing it on 30 real plans

We tested the AI against 30 genuine Indian floor plans rather than trusting the sales pitch, and the
result shapes the whole feature:

- **The AI is very good at reading room *names*.** It correctly read things like "BEDROOM 6750X4350",
  "ATT. TOILET", "SER ROOM" and "PUJA" — including the abbreviations Indian plans use.
- **Knowing *where* the rooms are depends on the plan.** On a straightforward house plan it is good.
  On a busy apartment floor plate it is not. (See the correction further down — I got this wrong at
  first and had to go back and check it properly.)

**So the app does the honest thing:** it reads your plan and tells you which rooms it found. Where it
can also tell where they go, it places them and you check them. Where it can't, it hands you the room
list and you place them. Either way it removes the two slowest parts of the job — working out the room
list, and hunting each room type out of a list — and it never pretends to a precision it doesn't
have.

**Three things it will politely refuse, with a clear reason:**

- a **3D picture** of the home instead of a flat top-down plan — one upload in five turned out to be
  this, and it would have produced a confident but wrong answer
- a plan with **no room names** on it
- a sheet with **several different homes** on it — we'll ask you to crop to one

**The front door stays yours to place.** We tested this specifically: AI door-detection is right well
under half the time, and the front door is the single biggest influence on the Vastu score. Letting the
computer guess it would quietly corrupt the number people pay for. You'll keep tapping the wall
yourself, exactly as you do today.

### What we did about cost

A scan costs about **15 paise**. Against a ₹699 report that is negligible. One caution for later: the
free tier we're testing on only allows about **three scans a minute across all users**, which is fine
for your testing but must be upgraded before public launch.

### ⭐ You can try it on your phone now

"Upload a plan" is live on the **Add your home** screen — it's the first option, above drawing by
hand. Pick any picture or PDF and you'll see one of three plan readings we recorded from the real
service, so the whole journey works end to end.

**One thing to be clear about:** it isn't reading *your* picture yet. Connecting it to the real
service needs two things settled first — a privacy consent step (a floor plan counts as personal
information under India's data protection law, and this is the first feature that would send one off
your phone), and a decision about where the service key lives. Both are next.

**The question I'd most like your opinion on.** When we can't tell where
the rooms are — which will be most plans — we drop them onto the grid as a row of small squares for
you to drag into place. Is that genuinely easier than starting from an empty grid, or would you
rather just see the list of rooms and draw it yourself? Your call.

### ⭐ Correction, after you pushed back — it places rooms better than I said

You asked whether we really can't place the rooms. Checking that properly found I had been judging it
the wrong way, so here is the corrected picture.

I had the app decide "can we place these rooms?" using how much of the home's floor area the rooms
added up to. That turns out to be the wrong question. I drew the AI's answers back over 6 of your real
plans and looked at them:

- On a **straightforward house plan**, it is genuinely good. On one of your plans it put **all eleven
  rooms in exactly the right place**. On another, seven of ten.
- On a **busy apartment floor plate** — 17 to 25 rooms, full of ducts, shafts, lifts and lobbies — it
  falls apart, and no amount of tuning fixes that.

The measure I had been using couldn't tell those two apart. Two of your plans scored *identically* on
it: one placed perfectly, the other was a mess. So the app now decides on **how many rooms the plan
has** instead — few enough to be one home, and we place them; too many and it's a whole floor of
flats, so we hand you the room list instead.

**The result: roughly 4 in 10 of your plans now get their rooms placed for you, up from about 1 in 4 —
and, more importantly, it's the right ones.** It was previously throwing away that flawless eleven-room
read.

⚠ Two honest caveats. This rests on 6 plans looked at by eye, not 24 — your free AI allowance ran out
partway through (it told us to wait ten minutes), which is more evidence that we'll need the paid
plan before launch. And a badly angled *photo* of a simple plan will still be trusted when it
shouldn't be; nothing we can measure catches that one, which is exactly why you always confirm the
rooms yourself before anything is scored.

**One more thing worth knowing.** Nearly every room name on your plans has its real size printed next
to it — "BEDROOM 3300X4200". The AI reads that text perfectly. Using those printed sizes instead of the
AI's guesswork is the single biggest improvement still available, and it's about a day's work.

### Built and proven this week
- The whole "AI reading → rooms on your grid" conversion, with **55 automated tests** plus a stress
  test that throws **100,000 randomly broken AI replies** at it and checks nothing illegal ever reaches
  your screen.
- We deliberately broke each safety check one at a time to confirm it actually catches what it claims
  to — seven of seven did.
- **Your existing drawing tool is untouched.** It's the screen the scan hands its rooms to, and it stays
  the fully offline option for anyone who doesn't want to upload anything.

⚠ **Note on timing:** scanning was originally scheduled for the 10–28 August stage, and was pulled
forward at your request. The 4 August delivery (the app plus the Vastu engine) is already built and
shipped.

---

## Week of 21–27 July 2026

This was the first full build week, and a lot became real and testable. The app now runs end to end: you can add a home, draw its rooms, say which way North is, see a free score, and open a paid-style report — and your homes are saved so you can reopen and compare them.

### What you can now see and try
- **The whole journey works, start to finish.** Add a home → draw the rooms on a simple grid → mark which way it faces → see the Vastu score → open the report → and it's saved to your list of homes.
- **Drawing your floor plan is finger-friendly.** Place rooms on a grid, then drag them around and resize them by their corners, one-handed.
- **You can set your home's real proportions** — for example a plot that's wider than it is deep — so the drawing matches real life instead of always being a square.
- **The compass screen is the centrepiece and now feels smooth.** Spin the dial to set North, and the score updates live as you turn it.
- **Every home has its own name and shows when you last touched it.** New homes are named "Home 1", "Home 2"… and you can rename any of them to something meaningful like "Dwarka flat" — so comparing two homes actually makes sense. Each home also shows when you last changed it ("Updated today", "Updated 2 days ago").
- **The app is polished and honest.** It fits every screen size properly, has its own icon, gives gentle taps of feedback as you use it, and never shows a scary error — if a plan is too sparse to read, it gently asks for a bit more instead.

### Problems we found and fixed this week
- **A scoring bug that could quietly skew the result.** When you shrank the plot, two rooms could end up stacked on the same spot, and the score counted the hidden one twice. Fixed — rooms now always keep their own space.
- **A dead end for first-time users.** After finishing, a first-timer had no way back to their saved homes without closing the app. Fixed — there's now a clear way back.
- **Edits that could silently vanish.** Reopening a saved home, changing it, and going back could lose the change. Fixed — your edits are now kept automatically.
- **An endless "reading your home…" screen** in a rare case. Fixed — it now offers a way out instead of spinning forever.
- **The compass labels collided at large text sizes**, and a colour key word was cut in half. Fixed — everything stays readable however large you set your phone's text.
- **A door placed past the edge of your rooms could shift position when you reopened the home.** Fixed — it now sits firmly on the edge of the house and stays there.

### We stress-tested the plan builder, on purpose

You mentioned seeing too many little issues when building a home on the grid, so we did a thorough, deliberately-harsh test of **everything a person can do there** — placing, moving, resizing, removing rooms, changing the plot size, and setting the door — trying the awkward combinations, not just the easy path. Most of it held up well, and we now have automatic checks that will catch it if any of these ever break again. Two real issues turned up, and both are fixed in this build:
- **A dead-end button on the empty grid.** Before you'd placed any room, the app still offered "Set the front door" — but tapping the wall did nothing, because there's no house yet. It now appears only once you've placed a room.
- **The door could drift after you deleted or moved a room.** If removing a room made the house smaller, the door stayed where it looked, but was actually counted somewhere else and jumped when you reopened. Now the door always stays glued to the edge of your actual house.

We also confirmed some good news the hard way: **your score never changes just because of where on the grid you draw the home** — only the rooms, the door and the shape matter, exactly as intended.

### One more fix, from a practice version of the plan builder

To keep testing the plan builder without needing a phone every time, we built a version of it that runs on a computer screen and behaves exactly like the phone — same drawing, dragging, resizing and door behaviour. Trying it and looking closely turned up one more thing worth fixing: **the front-door marker was sitting on the edge of the drawing area instead of on the wall of your actual house.** If you drew the plot a bit bigger than your rooms, the little door dot floated off in the empty space above or beside the house — even though it was always counted correctly on the house itself. Now the door dot sits right on the wall of your house, matching where it's counted and where it comes back when you reopen the home. It's in the latest build.

### The front door now goes on the wall you actually tapped

This was the most worthwhile fix of the week, because the front door counts for more in the Vastu score than anything else in the app.

**What was wrong.** When you tapped a wall to place your front door, the app worked out which wall you meant by measuring to the edges of the *drawing area* — not to your actual house. So if you'd drawn the plot bigger than your rooms (which the app does by default), tapping just above your house could give you a **west** door, because the drawing area's left edge happened to be closer than its top edge. The door then counted on that wall. You'd have had no way of knowing.

**What's fixed.**
- **The wall is now worked out from your house**, never the drawing area. Tap above your house, you get a north door. Tap out in the empty space beyond a wall, you get that wall. The part of the app that makes this decision no longer even knows how big the plot is, so this can't come back.
- **Your house is now outlined during the door step**, and the instruction says so: *"Your home is outlined below. Tap the wall where your main entrance is."* Before, you saw a few separate rooms floating on a grid and had to guess where "the outer wall" was.
- **A one-room-deep home can now take a south door.** Previously a house only one cell tall always ended up with a north door, because the two walls were too close together for the app to tell them apart.

**One thing worth knowing:** the outline is drawn as a rectangle around all your rooms, because that rectangle is exactly what the app scores. If your rooms have a gap between them, the outline will look bigger than the rooms do. That's not a glitch — it's showing you honestly how the app is reading your home, which is the same "we treat every home as a rectangle" point that's still awaiting your decision at the top of this page.

### Two buttons that were quietly not working, and a screen-reader slip

We kept testing the plan builder on the computer version and fixed three more things:

- **The plot-size buttons sometimes did nothing, with no explanation.** If your rooms already filled the plot, or you'd reached the smallest or largest plot the app allows, pressing "−" or "+" simply had no effect — no message, no buzz, nothing. It looked like a broken button. Now the phone gives a short "no" buzz, the same one you already get when you try to drag a room on top of another, so you can tell the difference between "that didn't work" and "the app is stuck".
- **The front door didn't say which wall it was on properly.** For someone using Android's screen reader, the door was announced as "front door on the N wall" — just the letter. Everywhere else in the app we say "North-East", "South" and so on, so this now reads "front door on the **north** wall".
- **We added a picture test for the door fix from last time.** The door-on-the-house fix had no automatic picture check behind it, because the sample home we photograph fills the whole grid — so a photo couldn't tell the fixed and broken versions apart. There's now a second picture, of a house drawn smaller than the plot, so if that fix ever breaks we'll see it immediately instead of you finding it on your phone.

We also ran the harshest automated testing yet — every way of building a home, done four hundred thousand times in random orders, including the button-only route a blind user relies on. Nothing else came up, which is genuine good news about the parts we've already fixed.

**One thing we noticed here — and have since fixed:** on the "mark your front door" step we said "tap the outer wall", but the outline of your actual house was never drawn, so if you'd drawn the plot bigger than your rooms it was a guess which line "the outer wall" was. Following that thread is what turned up the bigger front-door problem described above — the wall you tapped and the wall the app counted could genuinely differ. Both halves are fixed and in the latest build: your house is outlined on that step, and the wall is worked out from your house rather than the drawing area.

**Two small optional improvements** we can make if you'd like (neither is a problem for delivery, so they're your call, not a to-do):
- When you reopen a home, if you'd left empty space around the rooms, the plot comes back trimmed to the rooms. Your rooms and score are unchanged — only the blank border shrinks. We can make it remember the exact plot size if you prefer.
- A brand-new home you haven't scored yet lives only in memory until the first score; on a cheaper phone, if Android shuts the app to save memory, that half-drawn home could be lost. A home you've already scored is always safe. We can make the half-drawn one survive too.

### Access for people with disabilities
- A blind person using Android's screen reader can now set North using the dial or slider — before, they could hear it but not change it. This matters for a paid product that should work for everyone.
- More screen-reader polish: the home list, the "what brings you here?" cards, and the not-yet-available languages now describe themselves properly out loud, and the floor-plan editor remembers what you were doing if the screen rotates.

### What we decided this week
- **The look:** a calm sage-green-and-gold theme, applied throughout.
- **Floor plans:** you choose your plot's size and proportions, with neat square cells (rather than stretched ones).

### What's next
- The build work planned for this stage is done. What remains before the 4 August delivery is the set of decisions above — they're the last things standing between here and delivery, and they need you rather than more building.

---

*Kept up to date as we build. Detailed technical notes live separately; this page is the plain-English view.*

### 31 July — the plan now fills the drawing area, and small rooms keep their names

Two things came out of testing a second real flat plan.

**The home was being drawn too small, in a corner.** Builder plans put a logo and a title block down
one side of the sheet, and the app was treating the whole sheet as the drawing area — so a home that
took up part of the page also took up only part of the grid. On the flat we tested, a 526 sq ft home
was being drawn as though the plot were forty feet square. The app now measures the drawing area from
the home itself. Across thirty real plans the home went from filling about seven-tenths of the area to
filling nearly all of it.

**Something we found while fixing it, which matters more.** Rooms that came out very small were being
dropped altogether before they ever reached the screen — ten of them across the test plans, nearly all
toilets, which are one of the more important rooms for a Vastu score. That can no longer happen: a
room can be drawn small, but it cannot disappear.

**Small rooms now keep their names.** A narrow toilet used to show "To…". The name is now turned on
its side and runs down the room, the way a printed architectural plan labels a narrow space.

**Two smaller polish items**, both reported earlier: the little label showing a room's name and
direction no longer sits on top of the plan when you select a room (it only appears while you are
actually moving one), and the faintest grey lettering and the arrow buttons have been darkened enough
to meet the accessibility standard for readable text.

Room *positions* are still the AI's best guess and are confirmed by the user, unchanged.

### 2 August — the app now reads the room sizes printed on the plan

We tested a third real flat and the result was bad enough to be useful: the app showed thirteen
identical little squares in a row at the top of an empty grid, and then asked whether the space next
to them was part of the home. Nothing about that screen was right.

**What we found when we looked at what the AI actually said.** It named all fifteen rooms correctly,
in the right order, and put each one on the correct side of the home. What it did *not* do was
measure anything: every room came back as one of only three stock sizes, at tidy round positions,
with three rooms placed off the bottom of the page. We checked, and it does this on about half of the
real plans we hold. We also tried telling it not to — that changed nothing.

**The fix is to take the measurements from the plan's own printing.** Nearly every Indian plan prints
each room's size next to its name — *"3.72m x 4.50m"* — and reading printed text is the one thing
these AI models are genuinely reliable at. We simply were not asking for it. Now we do:

- on the flat we tested, **all fifteen rooms** came back with their printed size, thirteen of them
  matching the sheet exactly;
- across nine real plans, **116 of 129 rooms**;
- on a plan that prints no sizes at all, it correctly returned none rather than making them up.

**Three other things this uncovered, all now fixed.**

- Rooms the AI placed past the bottom edge were being **deleted**. On this flat that quietly lost one
  of its three balconies and squashed the utility to a fifth of its depth. The whole reading is now
  scaled to fit instead, so no room is ever thrown away for being drawn off the page.
- The drawing area was coming out **too narrow** for this home, so its long living-and-dining room —
  clearly wider than it is deep on the plan — was drawn the wrong way round. Rooms drawn the wrong
  shape sit in the wrong Vastu direction, so this matters to the score. Four rooms were affected;
  now two, and both are visible for the customer to correct.
- We had a rule that refused to place any plan with more than twelve rooms, on the grounds that it
  was probably a whole floor of flats. **This flat has fifteen — three balconies, a utility, a
  vestibule, a passage and a dressing area — which is a perfectly ordinary Indian apartment.** The
  app now tells a building apart from a home by whether the sheet has a *lift* on it, which is what
  actually distinguishes them.

**And when the app genuinely cannot place the rooms, it now says so.** Instead of a row of squares
under the heading "Place your rooms", it says these rooms are not placed yet, explains why, and asks
you to drag them where they belong — and it no longer asks questions about the shape of a home that
has not been arranged yet.

Room positions remain the AI's best guess and are always confirmed by the customer, unchanged.

**Two more things we only found by looking at the screens.** When the app cannot place the rooms, it
lays them out as a block of equal tiles for you to drag onto the plan. Those tiles were too small in
both directions. Too narrow to print the room's name — so you'd be looking at sixteen blank coloured
squares while being told to drag each one where it belongs, with no way to tell which was the
kitchen. And too small to reliably tap: each was about three-quarters the minimum size a finger
needs, which is exactly the wrong failure for an older customer. They are bigger both ways now, and
every name reads.

The automated checks had already counted the tapping problem and simply accepted it as this screen's
normal, because they only complain when a number gets worse — and it was there from the very first
render. Worth knowing: those checks tell us a screen is not broken, never that it is usable.
