# Room to Expand — Site Architecture & Copy

_Version 2, edited 2026-12-07. The page copy below is the reference document generated 2026-12-07 with the 22 edits in the change log applied. The architecture sections are unchanged._

## Change log (version 2, copy edits to apply to the site)

Edits made to the page copy below since the 2026-12-07 reference version. Each entry names the page and the change.

1. **Session length, 90 minutes everywhere.** `/what-is-pantarei`: "Sessions usually run around an hour." is now "My sessions run about 90 minutes." `/sessions`: "runs about an hour" is now "runs about 90 minutes". `/faq`: "A session runs about an hour." is now "A session runs about 90 minutes." (update the FAQPage schema to match). Homepage unchanged.
2. **Privacy policy, fonts.** `/privacy`, Fonts section: the Google Fonts paragraph is replaced with "The site's typefaces are hosted on this site itself. Loading them sends no data to any third party." "Last updated: August 2026" is now "December 2026".
3. **"Certified," not "licensed."** Homepage, About me: "I am not a licensed practitioner yet." is now "I am not a certified practitioner yet."
4. **"Massage table" everywhere.** "treatment table" (homepage, session section) and "bodywork table" (`/what-is-pantarei`, `/sessions`, `/faq` first-session answer and its schema, and the Allow post) are all now "massage table".
5. **Who is it for, new opening.** Homepage, "Who is it for?": the heading "Anyone. & that's not a dodge: it's the point." is now "People who want to increase their capacity for everyday life." The first paragraph is rewritten and a new second paragraph added ("The only thing you have to bring to this work is curiosity, and a willingness to learn, unlearn, and relearn."). The three paragraphs after it are unchanged.
6. **New hero text.** Homepage, under "For the curious. Not the convinced.": the two paragraphs starting "You don't need to believe in this." are replaced with two new paragraphs starting "We all have the capacity to live the full lives we deserve." See the homepage copy below for the full text.
7. **Active participation and discomfort.** `/sessions`, the hands-on section: the three sentences from "It is not massage and nothing needs to be endured." to "not a patient." are replaced with new text about being an active participant, plus a new paragraph starting "There can be discomfort in this work." See the `/sessions` copy below for the full text.
8. **Observation, not "it works."** Homepage, "What is Pantarei?": the paragraph "We don't fully understand the science behind why this works..." is replaced with a new paragraph starting "I do not fully understand the mechanics of this work, and I won't pretend to."
9. **FAQ, belief.** `/faq`, "Do I have to believe in anything for this to work?": the opening of the answer is rewritten ("No. You do not have to believe in anything for this to work. You simply need the curiosity to start..."). The last two sentences are unchanged. Update the FAQPage schema to match.
10. **FAQ, massage.** `/faq`, "Is somatic bodywork the same as massage?": "You leave a session knowing something..." is now "You may leave a session knowing something...". Update the FAQPage schema to match.
11. **What the touch is for.** `/what-is-pantarei`, "What a session is actually like": "It is closer to being pointed at: here, this is where you hold that." is replaced with "It allows for a conversation that includes your nervous system. The practitioner uses their hands to let your body know that they are present, curious, and empathetic."
12. **Homepage pull quotes.** All six "What people say" excerpts are reselected. Each is now one complete, unbroken sentence from the full testimonial. In page order: Merve ("I'm grateful for the way he creates a space of empathy and non-judgment..."), Savita ("They have a real gift for deeply listening..."), Ana ("It's fascinating to notice how the body reflects emotions."), Merve ("It felt like a space where I can truly be myself...", unchanged), Savita ("In my session, I was able to let some really intense emotions move through me..."), Ana ("He creates a space where it feels safe to open up, even when it's difficult."). The full testimonials on `/testimonials` are unchanged.
13. **About me, "training."** Homepage, About me: "trained in Berlin" is now "training in Berlin".
14. **Homepage links.** The two full sections stay at full length. A "Get in touch →" link to `#book` is added after "What happens in a session" and after "Who is it for?". "Read the full testimonial →" is removed from the first five pull quotes and kept only after the last one.
15. **"Not shaming" added.** Homepage, "What this is not": a new list item "Not shaming" after "Not judgmental".
16. **New FAQ entry, discomfort.** `/faq`: a new question "Will it be uncomfortable?" with its answer, placed after "What happens in the first session?". Add it to the FAQPage schema as well.
17. **New FAQ entry, evidence.** `/faq`: a new question "How do you know this works?" with its answer, placed after "Do I have to believe in anything for this to work?". Add it to the FAQPage schema as well.
18. **Cost wording.** Homepage banner: "Sessions are free." is now "Sessions are free while I finish my training." Homepage booking section: "Sessions are free. I am also open to trades." is now "Sessions are free while I finish it." `/faq`, "How many sessions do I need?": "There is no required package and no upsell waiting at the end." is now "There is no set number." (update the FAQPage schema). No mention of trades, packages or upsells remains.
19. **No bare "bodywork."** Homepage banner: "a bodywork practice" is now "a somatic bodywork practice". Homepage line above the tagline: "Pantarei Approach Bodywork · Berlin" is now "Pantarei Approach · Berlin". `/sessions`: the heading "The bodywork" is now "The hands-on work". Allow post: "In my bodywork practice" is now "In my somatic bodywork practice". Savita's testimonial is unchanged.
20. **Booking section label.** Homepage: the small label "Join me on this journey" is now "I am excited to meet your curiosity". The heading under it is unchanged.
21. **FAQ, where and language.** `/faq`, "Where are you, and in what language do you work?": "I am American-Canadian" is now "I am a North American". Update the FAQPage schema to match.
22. **Confidentiality line moved.** Homepage, "What happens in a session": "Everything shared in a session stays between us." moves from directly under the heading to the end of the section, after "The session serves what you actually are." and before the new "Get in touch →" link.

### Files to update alongside the copy

- **FAQPage schema on `/faq`:** it mirrors the visible Q&A word for word, so it needs entries 1, 4, 9, 10, 16, 17, 18 and 21 applied to it as well (two new questions, five changed answers).
- **`llms.txt`:** update the site summary for the 90-minute session length, the free-while-training wording, and the new "Who is it for?" opening.
- **`/privacy`:** change the "Last updated" date (entry 2).
- **No change needed:** `sitemap.xml`, `robots.txt`, `feed.xml`, page titles and meta descriptions.

### Action items for Sean (no copy change)

- Return to weekly blog posts. The newsletter line "A new reflection most weeks" stays as it is.
- Blog post topics chosen during this review: Intentional Attention (the first train note); "Curiosity is the beginning, middle, and end" (the second train note); "Learn, unlearn, relearn" (the third tattoo post, after Allow and Feel the feels), using this passage as starting material: "Most of us learned what sadness, strength, and rest mean a long time ago, and never checked since. I am not here to teach you new definitions. A session is a place to feel what is underneath the old ones, and decide for yourself what still fits."
- Further blog topics: emotions in the front seat, reactions as backseat drivers; the friendship ladder with a feeling; friction as the place where growth happens; tolerance is the midpoint, kinship is the work; the 72 micro-seasons and emotional nuance; keeping promises to yourself; revisiting The Box (less crowded, not bigger).

Room to Expand is the single‑practitioner marketing site for **Sean Paul Denny's** Pantarei somatic bodywork practice in Neukölln, Berlin. It is a static, hand‑built site: warm "Interior Light" palette (cream, sage, clay), Spectral (serif display) + Hanken Grotesk (body).

## Tech & hosting

- **Static HTML**, no framework and no build step. Each page is a self‑contained `.html` file with an inline `<style>` block (shared design tokens repeated per page) and a small inline `<script>` (sticky‑header shadow, mobile‑nav toggle, scroll‑reveal animation).
- **Host:** Netlify, publish directory = repo root, auto‑deploy on push to the default branch. "Pretty URLs" on, so `what-is-pantarei.html` serves at `/what-is-pantarei`.
- **Fonts:** self‑hosted in `/fonts` (no Google Fonts request). See Assets.
- **Deploy branch in this workflow:** `claude/gracious-hamilton-zytka4`, mirrored to `main`.

## Page / route map

| File | URL | Purpose |
|------|-----|---------|
| `index.html` | `/` | Homepage |
| `what-is-pantarei.html` | `/what-is-pantarei` | Plain‑language explainer |
| `sessions.html` | `/sessions` | What to expect in a session |
| `faq.html` | `/faq` | FAQ (+ FAQPage schema) |
| `testimonials.html` | `/testimonials` | Client testimonials |
| `blog.html` | `/blog` | Blog index + newsletter signup |
| `the-box.html` | `/the-box` | Blog post (21 Jul 2026) |
| `allow.html` | `/allow` | Blog post (27 Jul 2026) |
| `the-power-of-and.html` | `/the-power-of-and` | Blog post (2 Aug 2026) |
| `as-is.html` | `/as-is` | Blog post (10 Aug 2026) |
| `washing-the-dishes.html` | `/washing-the-dishes` | Blog post (17 Aug 2026) |
| `privacy.html` | `/privacy` | Privacy Policy |
| `feed.xml` | `/feed.xml` | RSS feed of blog posts |
| `sitemap.xml` | `/sitemap.xml` | Sitemap |
| `robots.txt` | `/robots.txt` | Crawler rules (allows AI + search bots) |
| `llms.txt` | `/llms.txt` | Plain‑text site summary for LLMs |
| `fonts/` | `/fonts/*` | Self‑hosted woff2 + `fonts.css` |

## Global header & footer (every page)

**Header nav** (collapses to a hamburger menu below 1080px): What is Pantarei · A session · Who it's for · About · FAQ · Testimonials · Blog, plus a clay **Get in touch** button linking to the homepage booking section (`#book`). "Who it's for" and "About" are homepage section anchors; the rest are pages.

**Footer** columns:
- **Explore:** What is Pantarei, What to expect, FAQ, Testimonials, Blog
- **Begin:** Book a session (`#book`), Email Sean (mailto)
- **Follow:** Instagram
- Legal line: "Sean is a student practitioner of the Pantarei Approach. Sessions are not medical or psychiatric treatment." · "© 2026 Room to Expand · Berlin · Privacy"

## SEO & machine‑readable files

- **JSON‑LD** on every page: a `@graph` with a `LocalBusiness` (Room to Expand; Neukölln 12047 Berlin; email; Instagram) and a `Person` (Sean Paul Denny). `/faq` adds a `FAQPage` block mirroring the visible Q&A word‑for‑word. Each blog post adds a `BlogPosting` block.
- **Titles/meta** front‑load the primary keyword and keep a consistent entity line.
- **sitemap.xml**, **robots.txt**, **llms.txt**, and **feed.xml** are maintained by hand as pages are added.

## Integrations

- **Booking — Cal.com (EU):** inline embed on the homepage `#book` section (event `roomtoexpand/student-pantarei-session` on `app.cal.eu`), plus a direct‑link fallback beneath it.
- **Newsletter — MailerLite:** signup form at the bottom of `/blog`, styled to match the site, wired to the MailerLite embedded‑form endpoint (account `2581333`). Explicit unticked GDPR consent checkbox (required), double opt‑in, inline success message. Auto‑send of new posts is configured in MailerLite from `/feed.xml`.
- **Fonts:** self‑hosted (no third‑party font request).

## Assets — self‑hosted fonts (`/fonts`)

`fonts.css` defines @font-face for the woff2 files below (latin + latin‑ext subsets; `font-display: swap`):

- `hanken-grotesk-400-normal-latin-ext.woff2`
- `hanken-grotesk-400-normal-latin.woff2`
- `hanken-grotesk-500-normal-latin-ext.woff2`
- `hanken-grotesk-500-normal-latin.woff2`
- `hanken-grotesk-600-normal-latin-ext.woff2`
- `hanken-grotesk-600-normal-latin.woff2`
- `hanken-grotesk-700-normal-latin-ext.woff2`
- `hanken-grotesk-700-normal-latin.woff2`
- `spectral-300-italic-latin-ext.woff2`
- `spectral-300-italic-latin.woff2`
- `spectral-300-normal-latin-ext.woff2`
- `spectral-300-normal-latin.woff2`
- `spectral-400-italic-latin-ext.woff2`
- `spectral-400-italic-latin.woff2`
- `spectral-400-normal-latin-ext.woff2`
- `spectral-400-normal-latin.woff2`
- `spectral-500-normal-latin-ext.woff2`
- `spectral-500-normal-latin.woff2`
- `spectral-600-normal-latin-ext.woff2`
- `spectral-600-normal-latin.woff2`

---

# Page copy

The full visible copy of each page, extracted from the current HTML. Headers show the file, URL, `<title>`, and meta description.

---

## Homepage

- **File:** `index.html`
- **URL:** `/`
- **Title:** Pantarei Somatic Bodywork Berlin | Room to Expand
- **Meta:** Somatic bodywork sessions in Neukölln, Berlin with Sean Paul Denny, Pantarei student practitioner. Conversation and touch, explained in plain language. For the curious, not the convinced.

A note before you read on

I am a student of the Pantarei Approach, a somatic bodywork practice developed here in Berlin. I am not yet a certified practitioner, and I am looking for people willing to experience sessions with me as I develop my skills.

Sessions are free while I finish my training.

If you are open to being part of that process, everything below is for you.

### Room to Expand: Pantarei somatic bodywork in Berlin

_Pantarei Approach · Berlin_

For the curious. Not the convinced.

We all have the capacity to live the full lives we deserve. You don't have to believe in this work to begin.

Everything you are carrying is welcome as it is. By meeting it with curiosity, empathy, and non-judgment, we can change your relationship with it. That is what builds capacity.

Get in touch →
What is Pantarei?

_What people say_

> "I'm grateful for the way he creates a space of empathy and non-judgment, allowing a genuine sense of exploration to unfold."

Merve

_What is Pantarei?_

The word comes from ancient Greek. It means everything flows.

That is the philosophy at the heart of this work. Life is in constant movement, and so are we.

Think about what happens when you travel somewhere genuinely unfamiliar. Not a holiday, but real displacement. Where nothing is automatic. Where the language requires effort. Where even small decisions require your full attention.

In that strangeness, something shifts. The brain comes off autopilot. You encounter yourself without the usual props. Problems you could not solve at home sometimes resolve themselves simply because you are seeing them from somewhere new.

Pantarei works the same way, but inward.

Through conversation and touch, a session creates a kind of interior displacement. The practitioner's presence, their words, the contact with the body: these act as a foreign element. Not to separate you from yourself, but to help you see yourself from somewhere you have not stood before.

The goal is reconnection. To find your way back to what you already know, through a door you have not yet tried.

It is not treatment. It is not therapy. It is not trying to fix or solve anything.

What it is, is a guided exploration of yourself, led entirely by you and facilitated by me. The intelligence is yours. The discoveries are yours. I am here to help you access what is already within you: the knowledge, the understanding, the capacity that you may not yet know you have.

I do not fully understand the mechanics of this work, and I won't pretend to. I believe in it because of observation: I have seen positive results consistently, over many sessions. I would ask you to trust your own observation in the same way.

Pantarei sessions do not replace medical or psychiatric care. If you have concerns about whether this is appropriate for your situation, please speak with your doctor or therapist first.

_What people say_

> "They have a real gift for deeply listening and asking thought provoking questions (not steering you anywhere, just gently opening up angles you hadn't considered so you can come to your own realizations)."

Savita

_What happens in a session_

#### Roughly an hour and a half. It begins with conversation.

Not "tell me about your childhood," but an open space for you to share whatever you want me to know. What you choose to share, and what you don't, both tell us something. There is no right answer and no wrong starting point.

From there we move to a massage table. You remain fully clothed throughout. This is not massage. The touch is a way of connecting to the part of the body where you are feeling whatever has come up in conversation, helping you locate in your body what you may only know so far in your mind.

If you don't know how you feel, that's fine. If you know how you feel but have no sense of where it lives in your body, that's also fine. We start wherever you are.

The whole session is built on overcommunication, encouragement, and the absence of judgment. Every feeling that arrives is welcome. Sadness, anxiety, confusion, numbness: nothing is asked to leave or to be smaller. We get to know what's there. We make a new relationship with it.

What many people find is that feelings which have been demanding attention begin to take up less space once they have been genuinely met. Not because they disappear, but because they no longer have to shout.

You might leave wanting to stretch, to move, to feel the space around you. You might want to lie quietly and integrate. Both are right. The session serves what you actually are.

Everything shared in a session stays between us.

Get in touch →

_What people say_

> "After the sessions, I always feel soft, grounded, and more authentic - unapologetically myself."

Nele

_What this is not_

#### It helps to say plainly what this work isn't.

Not clinical
Not treatment
Not trying to fix or solve
Not led by the practitioner
Not judgmental
Not shaming
Not about making you feel good or positive
Not about getting rid of anything

_What people say_

> "It felt like a space where I can truly be myself, where crying, laughing, and all feelings were welcome."

Merve

_Who is it for?_

#### People who want to increase their capacity for everyday life.

Capacity at work, at home, in relationships. Pantarei doesn't require a diagnosis, a crisis, or a particular kind of problem.

The only thing you have to bring to this work is curiosity, and a willingness to learn, unlearn, and relearn.

What people bring varies enormously. Some arrive feeling like the world is too much, overwhelmed, anxious, compressed into a smaller version of themselves. Some are navigating a transition: a relationship, a loss, a career, an identity. Some feel stuck in a pattern they can see clearly but can't seem to move. Some are simply drawn to understanding themselves better and have run out of road with words alone.

What they share is this: a sense that something in them knows more than they have been able to access. And just enough curiosity to find out what that is.

You don't need to arrive with a clear question. You don't need to know what you're looking for. You just need to be willing to be present with yourself for an hour and a half, and to let that be enough to begin.

Get in touch →

_What people say_

> "In my session, I was able to let some really intense emotions move through me, and it felt both safe and freeing."

Savita

Sean · student practitioner, Berlin

_About me_

#### My name is Sean, and I am building my practice.

I am a student of the Pantarei Approach, training in Berlin. I am not a certified practitioner yet. What I am is someone who has experienced this work from the inside, who came to it skeptical, disconnected, and out of options, and found something real. I am learning to offer others what was offered to me.

A tattoo artist needs people willing to be tattooed. I need people willing to be present with me as I develop my craft. In return, I bring genuine care, full attention, and a deep respect for whatever you carry into the room.

_What people say_

> "He creates a space where it feels safe to open up, even when it's difficult."

Ana

Read the full testimonial →

_I am excited to meet your curiosity_

#### If something here made you lean forward, that's enough.

I am looking for people in Berlin who are open to experiencing a Pantarei session as I continue my training. Sessions are free while I finish it.

In person, Berlin only.

**Find a time that works**

Student Pantarei session · ~90 minutes

Calendar not loading? Open the booking page directly.

---

## What is Pantarei

- **File:** `what-is-pantarei.html`
- **URL:** `/what-is-pantarei`
- **Title:** What Is the Pantarei Approach? A Plain-Language Guide
- **Meta:** The Pantarei Approach is a somatic bodywork method founded in Berlin in 2016. Here is what it actually is, what it is not, and what happens in a session. Written for skeptics.

_A plain-language guide_

### What is the Pantarei Approach?

The Pantarei Approach is a somatic bodywork method founded in Berlin in 2016 by Vered Manasse and Claudia Glowik. A session combines two things that usually live in separate rooms: conversation and touch. You talk about something real in your life, and the practitioner uses hands-on touch to help you notice how that thing actually shows up in your body. The name comes from the Greek phrase panta rhei, everything flows. The idea behind the name is simple: people are not fixed, and change is always available.

That is the whole method in one paragraph. The rest of this page is detail.

#### Where it comes from

The founders were long-time practitioners of the Grinberg Method, a body-based teaching approach, before developing Pantarei as its own school. The school is based in Berlin and has certified practitioners who now work in many countries. Berlin is the method's home city, which is part of why you will find more Pantarei practitioners here than anywhere else.

#### What a session is actually like

You arrive, you sit down, and you talk about what you want to look at. Not your childhood by default, not your dreams. Something current: a decision you keep postponing, a tension you carry into every meeting, a feeling you can name but not locate. Then you lie down on a massage table, fully clothed, and the practitioner works with touch while the conversation continues. The touch is not massage. It allows for a conversation that includes your nervous system. The practitioner uses their hands to let your body know that they are present, curious, and empathetic. My sessions run about 90 minutes.

#### What it is not

Pantarei is not therapy, and I will never present it as a substitute for one. Sessions do not diagnose anything and do not treat any medical or psychological condition. If you are dealing with a health issue, a doctor or licensed therapist is the right first stop. Plenty of people have sessions alongside that kind of care, and the two do not compete.

It is also not energy work. There is no talk of fields, chakras, or anything you would need to take on faith. The working assumption is ordinary and fairly hard to argue with: your body is involved in everything you experience, and paying attention to it gives you information you do not get by thinking alone.

#### Who tends to get something out of it

People in the middle of a transition. People whose work lives entirely in their head and who have started to notice the cost of that. People who have done talk-based work and hit the limit of what more talking adds. And people who are simply curious what it is like to be listened to by hand.

If you recognize yourself in that last sentence and are still a bit skeptical, good. This practice is built for the curious, not the convinced.

Sean Paul Denny is a student practitioner of the Pantarei Approach in Berlin and the founder of Room to Expand. Sessions take place in Neukölln, Berlin. Read what to expect in a session or get in touch.

---

## What to Expect in a Session

- **File:** `sessions.html`
- **URL:** `/sessions`
- **Title:** What to Expect in a Pantarei Session | Berlin, Neukölln
- **Meta:** How a Pantarei somatic bodywork session works, start to finish, in Neukölln, Berlin near Schönleinstraße. Sessions in English with student practitioner Sean Paul Denny.

_What happens, start to finish_

### What to expect in a session

A Pantarei somatic bodywork session at Room to Expand runs about 90 minutes and has two parts that blend into each other: conversation and hands-on work. Here is the whole thing, start to finish, so nothing is a surprise.

#### Before you arrive

Nothing to prepare. Wear something comfortable. You do not need to know exactly what you want to work on; "I have no idea, I'm just curious" is a legitimate starting point and a fairly common one.

#### The conversation

We start sitting across from each other, talking. Not an intake form, an actual conversation. What is present for you right now, what keeps repeating, what you would like to be different. My job in this part is to listen well and to be honest with you, not to nod along.

#### The hands-on work

Then you lie down on a massage table, fully clothed, and I work with touch while the conversation continues. The touch varies: sometimes still, sometimes moving, sometimes just a hand resting where you happen to hold your entire week. It is not massage, and it is not a one-way treatment. It is an active conversation, and you are a participant the whole way through. I ask you to speak up about how you are feeling and about what you are receiving, and if you want something to change, you say so and it changes.

There can be discomfort in this work. It can be in allowing emotions to come up, in receiving touch, or in feeling like you might be too much. All of it is welcome. All of you is welcome.

#### After

Most people want a few quiet minutes before heading back out. Some things land immediately, some show up two days later in the middle of something unrelated. Both are normal.

#### Working with a student practitioner

I am a student practitioner of the Pantarei Approach, which means I am completing the professional training at the school here in Berlin, where the method was founded in 2016. Student practitioners give real, full sessions within the school's training framework as part of certification. What that means for you, practically: you receive a complete session, you know exactly where I am in my training, and you are working with someone whose recent training is very fresh and whose attention is very whole.

A note on what I am not: I am not a therapist or a doctor, and sessions do not diagnose or treat any medical or psychological condition. If that is what you need, that care comes first, and this work can exist alongside it.

#### Practical details

Sessions take place in Neukölln, Berlin, near Schönleinstraße. Sessions are in English. To arrange a session or ask a question first, get in touch. A short exchange before booking is welcome; it is useful for both of us to sense whether this is a fit.

---

## FAQ

- **File:** `faq.html`
- **URL:** `/faq`
- **Title:** Pantarei Somatic Bodywork FAQ | Room to Expand Berlin
- **Meta:** Direct answers about Pantarei somatic bodywork in Berlin: how it differs from massage and therapy, what a student practitioner is, and what happens in a session.

_Frequently asked questions_

### Questions people actually ask

Direct answers first, detail after. If your question is not here, write me and I will answer it and probably add it.

#### What is the Pantarei Approach?

The Pantarei Approach is a somatic bodywork method founded in Berlin in 2016 by Vered Manasse and Claudia Glowik. A session combines conversation with hands-on touch: you talk about something real in your life, and the practitioner helps you notice how it shows up in your body. The name comes from the Greek panta rhei, everything flows.

#### Is somatic bodywork the same as massage?

No. Massage works on your muscles to release physical tension, and you mostly receive it passively. In a Pantarei session you stay an active participant the whole time. The conversation continues during the hands-on work, and the touch is there to direct your attention, not to knead anything out of you. You leave a massage relaxed. You may leave a session knowing something about yourself you did not know before, and sometimes also relaxed.

#### Is this therapy?

No. Pantarei is not psychotherapy and sessions do not diagnose or treat any medical or psychological condition. If you are dealing with a health condition, a doctor or licensed therapist is the right first stop. Sessions can sit alongside that kind of care without competing with it.

#### Do I have to believe in anything for this to work?

No. You do not have to believe in anything for this to work. You simply need the curiosity to start, and to begin to understand how your body is involved in everything you experience. Paying attention to it gives you information that thinking alone does not. You are allowed to stay skeptical the entire time. Skeptics tend to make good clients because they notice what actually changes.

#### How do you know this works?

I do not fully understand the mechanics of this work, and I won't pretend to. I believe in it because of observation: I have seen positive results consistently, over many sessions. I would ask you to trust your own observation in the same way.

#### What does "student practitioner" mean?

It means I am completing the Pantarei Approach professional training here in Berlin, where the school is based. Student practitioners give real, full sessions as part of their certification path, within the school's training framework. You get a complete session, and you know exactly where your practitioner stands in their training. I hold that transparency as a feature, not a footnote.

#### What happens in the first session?

We talk for a while about what you want to look at. Then you lie down on a massage table, fully clothed, and I work with touch while we keep talking. A session runs about 90 minutes. Afterward most people need a few minutes before they want to rejoin traffic. There is no preparation needed and nothing to bring.

#### Will it be uncomfortable?

It can be. There can be discomfort in allowing emotions to come up, in receiving touch, or in feeling like you might be too much. All of it is welcome. You are an active participant the whole way through, and if you want something to change, you say so and it changes.

#### Do I keep my clothes on?

Yes, the entire time. Comfortable clothes are ideal.

#### Where are you, and in what language do you work?

Sessions take place in Neukölln, Berlin, near Schönleinstraße. I work in English. I am a North American and have lived in Berlin for ten years.

#### What kinds of things do people bring to sessions?

Decisions they keep postponing. A tension that shows up before every difficult conversation. Feeling flat in a life that looks fine on paper. The transition out of a job, a relationship, a country. A general sense of living from the neck up. You do not need a crisis to book a session. Curiosity is a complete reason.

#### How many sessions do I need?

There is no set number. One session gives you a real experience of the work. Some things unfold better over a handful of sessions. You will be able to tell the difference yourself, which is rather the point of the practice.

---

## Testimonials

- **File:** `testimonials.html`
- **URL:** `/testimonials`
- **Title:** Testimonials | Room to Expand
- **Meta:** What people say about their Pantarei sessions with Sean in Berlin.

_In their own words_

### What people say

Experiences shared by people who have had sessions with Sean.

> My Pantarei sessions with Sean have been a soft and supportive space for connecting with my emotions on a deeper level. Creating space to really feel what is happening in my body has been very meaningful for me. When I don't fully understand what I'm feeling or find myself stuck, I usually turn to non-verbal practices like dance, breathwork, or movement. Working with Sean offered something different, a gentle way to begin putting feelings I couldn't fully grasp into words. Through his thoughtful questions, what felt unclear started to take shape and expressing them was really relieving and liberating. I'm grateful for the way he creates a space of empathy and non-judgment, allowing a genuine sense of exploration to unfold. It felt like a space where I can truly be myself, where crying, laughing, and all feelings were welcome.

Merve

> Sean holds space in a really special way, with a presence that's grounded and calming. I always feel safe to express and explore whatever comes up, and the way they check in for consent throughout a session makes it easy to trust the process. They have a real gift for deeply listening and asking thought provoking questions (not steering you anywhere, just gently opening up angles you hadn't considered so you can come to your own realizations). In my session, I was able to let some really intense emotions move through me, and it felt both safe and freeing. I can't recommend Sean's Pantarei bodywork enough.

Savita

> I've had a couple of sessions with Sean, and each time the experience has been remarkable. He creates a space where it feels safe to open up, even when it's difficult. It's fascinating to notice how the body reflects emotions. His guidance, combined with contact to the body area involved, helps calm the nervous system and brings relief. Sean asks the right questions, truly listens, and his gentle, understanding tone makes each session feel both supportive and grounded. I can definitely say, that Sean's practice of the Panterai approach works, and his sessions are effective while remaining deeply respectful of your experience.

Ana

> As a FLINTA* person, I can highly recommend working with Sean. Thanks to their great gentleness, respect, and curiosity, I always felt comfortable and safe. They place great emphasis on ensuring that this space and time belong entirely to you and they are always open to any kind of feedback. Since I have a tendency to fall into a freeze and often find it difficult to perceive or communicate my own needs and also boundaries, working with Sean has provided a wonderful framework for exploring exactly that. Under their touch, I can literally feel myself softening and settling - which creates space to bring my emotions into alignment with my physical sensations. Sean's questions and suggestions have helped me gain new perspectives on recurring, challenging issues that I've brought into our sessions. After the sessions, I always feel soft, grounded, and more authentic - unapologetically myself.

Nele

---

## Blog index

- **File:** `blog.html`
- **URL:** `/blog`
- **Title:** Blog | Room to Expand
- **Meta:** Writing from Room to Expand: reflections on Pantarei somatic bodywork, the body, and what the work is actually like, from student practitioner Sean Paul Denny in Berlin.

_Notes from the practice_

### Writing

Occasional reflections on the body, the work, and what somatic practice is actually like from the inside.

17 August 2026

#### Washing the Dishes

On learning patience at the kitchen sink: washing the dishes to be present, not to get them done, and a practice you get to keep everywhere else.

Read the post →

10 August 2026

#### As Is

On the parts we build to survive, renegotiating them instead of fighting them, and what it means to be accepted as is.

Read the post →

2 August 2026

#### The Power of And

On emotional capacity: the room you have for what you're actually feeling, and why holding more than one feeling at once changes everything.

Read the post →

27 July 2026

#### Allow

A word tattooed on my hand, the games industry, and what it means to hold non-judgmental space for whoever is in front of you.

Read the post →

21 July 2026

#### The Box

For a long time, I couldn't order a coffee. A story about a box, somatic work, and learning that it is okay to take up space.

Read the post →

---

## Blog post — The Box

- **File:** `the-box.html`
- **URL:** `/the-box`
- **Title:** The Box: Finding Room to Take Up Space | Room to Expand
- **Meta:** A personal story about anxiety, a box, and how Pantarei somatic bodywork in Berlin helped me learn to take up space. For the curious, not the convinced.

_Blog_

### The Box

Sean Paul Denny

21 July 2026

For a long time, I couldn't order a coffee.

Not everywhere, and not always. But if the shop was crowded, or the line was disorganized, or it wasn't clear where you ordered and where you picked up, my head would start to spin. Maybe I'd get my order wrong. Maybe they'd get it wrong. Maybe I was standing in the wrong place. Maybe I'd pick up someone else's cup, or someone would take mine, and then what? The spiral would go around and around until the answer became obvious: just don't get the coffee.

Underneath all of that noise was a quieter belief, one I couldn't have named at the time. I didn't feel like I had the right to be there.

#### A small, invisible thing

When I first tried to explain this to my practitioner, I reached for an image: a box.

I felt like the world needed me to be small. Even though part of me wanted attention, wanted to be seen, I felt like there was no room for me. And the box wasn't just a cage, it was also a hiding place. Being outside of it terrified me, because outside the box was where rejection lived. So I made myself a tiny, invisible thing, with pressure coming in from every side, and I called that safety.

If you've ever stood in a line rehearsing a two-word order, you know the box. You might picture it differently, but you know it.

#### What the work actually was

I want to be honest about how this changed, because the honest version is less impressive than the version you'd expect, and more useful.

My journey started with CBT. Cognitive behavioural therapy gave me the concepts. It's probably where I first became aware that the box existed at all, and I'm grateful for that kickstart. But it didn't change anything for me, because I could understand my patterns perfectly well and still not feel any of it in my body. I could describe the box in detail. I just couldn't get out of it.

What changed things was Pantarei, a somatic practice that works with touch, presence, and what's actually happening in your body. And here's the part that surprises people: I never worked on the box directly. I didn't show up and say "I have this box and I want it gone." The work was showing up every week, talking about my feelings, and trying to connect those feelings to my body. Trying to name a feeling when I didn't know what it was. Taking a guess at where it lived in my body, or letting my practitioner put their hands somewhere and finding out.

Sometimes giving a feeling space meant staying quiet, because I noticed that if I described the feeling out loud, it would disappear. That was new to me. It told me this wasn't talking about my life with some bodywork attached. It was something else.

The box got bigger on its own. Not as a project, just as a sensation that changed over time. And when the box was bigger, I could physically move more. I felt more open. I had more capacity, not just for the coffee line, but for all sorts of things.

I won't pretend this work is linear, because it isn't. Some weeks nothing seems to happen. What it asks of you isn't belief, exactly. It's the willingness to not know for a while.

#### Room to expand

Somewhere along the way, I realized the box wasn't shrinking me anymore. It was making room.

It turned out it was okay for me to take up space. I had the capacity to stand in that line, and I had exactly as much right to a coffee as the next person in it. That realization is where the name of this practice comes from. Not room as in escape, room as in space that belongs to you.

#### The box, today

Here's the part no one expects. The box didn't disappear. It changed jobs.

Today the box isn't a constriction, it's a boundary. It's the walls of the space I deserve, and I hold them up. And when I need to hold them, I can tap into my anger to do it.

That word makes people nervous, so let me be clear: this anger isn't dangerous, and it isn't pointed at anybody. It's strength, and it's a reminder. Mine comes from two words: never again. Never again will I make myself small. Never again will I stay silent to stay safe.

In practice it looks ordinary. It's telling my partner how I really feel about something, when before I would have been too afraid of the reaction. It's saying what I think at work, even when I know my boss won't like it. It's sitting in a social space that once would have been unbearable, comfortably uncomfortable, and staying.

It's standing in line and ordering a coffee.

#### If you're still in the small box

Maybe you're reading this from inside the tiny version, mid-spiral, rehearsing your order. I'm not going to promise you anything, and I'm not going to tell you what to do.

I'll just tell you the thing I wish someone had told me.

You are worth doing the work for. You are worthy of your own love. And you can give yourself the gift of presence by just being you. You don't have to be anybody else. You don't have to look like the rest of the people in the line.

You can be just you. And it really, really is enough.

← All writing
Get in touch →

---

## Blog post — Allow

- **File:** `allow.html`
- **URL:** `/allow`
- **Title:** Allow: Holding Non-Judgmental Space | Room to Expand
- **Meta:** A word tattooed on my hand, the games industry, and learning to hold non-judgmental space for whoever is in front of you. Room to Expand, Berlin.

_Blog_

### Allow

Sean Paul Denny

27 July 2026

There's a word tattooed on my right hand, in the webbing between my thumb and index finger. It says "allow."

It's there for a reason. When you shake someone's hand, that's the spot where the two hands connect. Which means every time I reach out to meet someone, the reminder is sitting right at the point of contact.

Here's what it reminds me of, and why I needed it inked into my skin.

#### Bombs of truth

For years I worked in the games industry, and for part of that time I ran an insights and research team. I had the data. I collected the data. And when it was time to share findings with a development team, I would walk into that meeting like the righteous voice of the customer, here to tell everyone what needed to be fixed.

One day, as I came in to present, the president of the company started humming "Ride of the Valkyries." Bum ba da bum, bum ba da bum. If you know Apocalypse Now, you know the scene: helicopters sweeping in, napalm falling on the forest. Here comes Sean, to drop the bombs.

And I owned it. Bombs of truth, I thought.

Here's the uncomfortable part: I wasn't wrong. The data was good. The problems were real. And it still didn't work, because I delivered it as an attack. I made every finding a verdict and every meeting a contest, and it didn't make people want to work with me. What I should have been doing was working with the team. Not "here's what I found, here's what you got wrong," but "here's what we learned, here's what we're doing about it." Same data. Completely different room.

Looking back on it doesn't feel good. But it taught me the thing the tattoo now carries.

#### What "allow" actually means

Somewhere along the way I had an epiphany that sounds obvious written down and changed everything in practice: when someone challenges my idea, it's not because they want my idea to lose. It's because they're holding on to something of their own, something that is just as important to them as my thing is to me.

Their truth is as true for them as mine is for me.

I know how that sentence lands for a certain kind of reader, because I am that kind of reader. It sounds like relativism. It sounds like "so the facts don't matter anymore?" But look at the Valkyries story again. The facts mattered. The facts were fine. What failed was everything wrapped around the facts: the need to win, the framing of the conversation as a competition with one right answer. Allowing doesn't mean surrendering what you know. It means separating what you know from your need to be right about it.

Most dead conversations don't die because someone was wrong. They die of miscommunication, two people too busy being right to actually talk.

So now, instead of hearing a challenge as an argument or an attack, I try to meet it with what I've come to call radical kindness. It has two parts. Curiosity: why do they feel that way? What are they holding that makes them this passionate? I can set my thing down for a minute and find out. And empathy: the recognition that we're almost always trying to reach the same positive result. It's not a competition.

I've tested this since the tattoo. There was a colleague whose background and way of working were so different from mine that I couldn't find a way in, and it was genuinely frustrating. When I finally got curious instead of frustrated, I started to see their day-to-day: the pressures on them, what their role demanded, what was actually at stake for them. Once I could see where they were coming from, I could change how I communicated. The person didn't change. I did.

#### Holding the space

These days, "allow" has a second job. In my somatic bodywork practice, someone is on the table, and my work is to hold a non-judgmental space for whatever shows up.

This is where the word really shines, because it truly is that simple: allow the person in the room to be who they are, right now, in this moment. Not where they came from. Not what they did right or wrong. Just who is in front of me, here and now.

It's a kind of listening most of us never do. Not listening to respond, not listening for your opening. Just listening. Just being present. And I want to be honest: it's hard. It's still hard for me today. It's easier than it was, but it's not easy. It's an active practice, and you have to keep practicing it.

Recently in a session, someone described how they experience a feeling in a way I had never heard of and never experienced myself. I'm keeping this deliberately vague, because what happens in that room stays in that room. But here's the point: there was no follow-up question, no "are you sure it wasn't more like this?" If that's how they feel it, that's how they feel it. Full stop. Their experience doesn't need my verification to be real.

And what landed most wasn't the absence of doubt. It was what came instead. "Wow," I said, "that sounds like a really wonderful way to experience feelings." Because holding non-judgmental space isn't neutral silence. It's meeting someone's inner world with genuine, enthusiastic curiosity, with delight instead of doubt. Not judging is half the job. Actively welcoming is the other half.

And then there's the moment I hear all the time, on the table and off it: "This is going to sound silly, but..."

No. It's not silly. Part of holding non-judgmental space is catching people in the act of judging themselves, gently interrupting the combative language they aim at their own feelings, and encouraging them to just say the feeling without putting it on trial first.

#### Simple, not easy

You will probably never have someone on a massage table. But you already have someone in your life who is mid-confession. A partner finally saying the thing. A kid staring at the floor. A colleague starting with "this might sound stupid."

If you want to be the person who can hold that moment, here's where it starts: see the person in front of you. Not through your own eyes, not through your own lived experience. Just see who is there, right then.

Your instinct will be to fix. Maybe to argue, or to reach for better data. Part of you will insist you've been through this and you know the way out. But you haven't been through it, because you're not them. You can't be them, just like nobody else can be you.

So instead, accept what's actually happening: someone is trusting you. They are handing you something vulnerable. That's a gift. Take it as one.

Simple, right? Simple, but not easy. We are trained to judge. We are trained to compare. We are conditioned to believe we can do better and know better, because that is how the world evaluates us.

This isn't about that. This is about allowing.

It's written on my hand, right where a handshake lands.

← All writing
Get in touch →

---

## Blog post — The Power of And

- **File:** `the-power-of-and.html`
- **URL:** `/the-power-of-and`
- **Title:** The Power of And: Emotional Capacity | Room to Expand
- **Meta:** On emotional capacity: the room to hold more than one feeling at once, why it matters, and how it grows. From Room to Expand, Berlin.

_Blog_

### The Power of And

Sean Paul Denny

2 August 2026

I'm going to start with the thing this post is not about, because it's the thing most writing on emotions is secretly selling.

This is not about learning to feel fine. It's not about regulating yourself until everything is always okay, because everything is not always okay, and a practice built on pretending otherwise will fail you exactly when you need it.

This is about something else: emotional capacity. The amount of room you have for what you're actually feeling. For me, it's the foundation of all of this work, the concept underneath everything else I write about here. If you read The Box, this is what the box was measuring all along.

#### Sad and

Here's what capacity looks like in practice.

Last fall, with everything horrible going on in the world, I found myself sad. Weighed down. Pressed flat by the sheer scale of things I could not change. That sadness was real, and it was loud.

The way through wasn't to argue myself out of it. It wasn't "don't be sad, look on the bright side." What actually shifted things was making room for wonder and joy next to the sadness. Not instead of. Next to.

I can feel sad and I can feel happy, and both of those things are true at the same time. That's the power of and. But here's the catch: the and only works if there's room for it. If I don't have the capacity to hold more than one feeling, then I can't really attend to any of them except the one making the most noise in my system. The loud feeling takes the whole room, and everything quieter gets drowned out.

With room for the and, I could reframe. I can't do much as one person against a global pandemic, or a war, or any of it. But one person in another person's life can completely change their day. So I started waking up with a purpose small enough to actually hold: do one good thing. Help one person. Make one person smile. If I manage that, it's been a well-spent day. The sadness about the world didn't leave. It just stopped being the only thing in the room.

#### The loudest feeling wins

The same mechanic runs at work, and you've felt it even if you've never named it.

You care passionately about something. Someone pushes back on your idea, or seems to shut it down, even if that's not what they're actually doing. Anger and frustration take the lead, and they're loud. Curiosity and empathy don't disappear in that moment. They're still in you. They just can't get a word in.

Without capacity, that's the end of the story: the loud feeling runs the meeting. With capacity, something different becomes possible. You can acknowledge the anger, let it be real and there, and still have space to refocus on curiosity. Some of the working relationships I once found most frustrating started to untangle only when I had enough room to be angry and curious at the same time.

Notice what capacity is not: it's not control. I didn't suppress the frustration or perform calm. The frustration got its seat. It just stopped getting all the seats.

#### Feel the feels

So if capacity can grow, how does it grow?

I have another tattoo, and it says "Feel the feels." That's the whole method, and it's less obvious than it sounds, because there are three different things people mean by "feeling" a feeling.

Stage one: thinking about a feeling. "I like myself." A sentence, an idea, a conclusion.

Stage two: thinking that you feel it. "I feel like I like myself." Closer, but still happening from the neck up.

Stage three: experiencing it. Actually knowing, in your body, what liking yourself feels like. Letting the feeling all the way through.

Most of us live our entire emotional lives in stages one and two and call it feeling. Stage three is different, and stage three is the one that processes anything. That's the core idea of somatic work: the body has to experience the feeling for us to fully comprehend it and move with it. This is why the sharpest insight from talk alone can leave everything unchanged. I've been there. I understood my patterns perfectly and felt none of it.

And you can't build capacity by aiming at it. I never sat down and decided "I will now have more emotional capacity." It grew as a side effect of processing what was actually there, week after week, with help and facilitation, which can come in many forms. It's hard. It takes time. It's also amazing.

Here's the honest part, and I need you to hear it because every wellness promise says otherwise: processing doesn't take the pain away. The part of me that spent years feeling invisible, not picked, not chosen, not welcome, that hurt, and the hurt doesn't get deleted. We don't leave these things behind. We renegotiate them. We reframe them. We learn from them. And that renegotiation only becomes possible once the feeling has actually been experienced, in the body, instead of managed from a distance.

#### Stop fighting it

Maybe you're reading this at full capacity right now. One loud feeling taking up the whole room, no space for and. You may never do somatic work, and this isn't a pitch for it. So what's the smallest true starting point, today?

It's not acknowledging the feeling. Acknowledging is stage one wearing a nicer shirt. The starting point is welcoming it.

Think about how we actually talk to our own emotions. You're sad? Don't be sad, be happy. You're angry? It's not okay to be angry, do better. Go away, sadness. I don't want to be angry. We speak to our feelings the way an impatient parent speaks to an inconvenient child, and then we wonder why they get louder.

Try the opposite. Enthusiastically accept what's there. Fuck yes, I'm angry. Yes, I am sad, and it has my attention. If you can sit with it yourself, great. If you can bring it to a friend, or a therapist, or a practitioner, also great. But before any of that: stop fighting it.

One thing, clearly: embracing a feeling is not acting it out. Welcoming your anger doesn't mean unloading it on someone. The reactive outburst isn't what the emotion wants anyway. What the emotion wants is your attention, because it's trying to show you something. It's trying to teach you something.

And you can't learn from what you won't accept.

That's emotional capacity. Not a room where everything is fine. A room big enough for everything that's true.

← All writing
Get in touch →

---

## Blog post — As Is

- **File:** `as-is.html`
- **URL:** `/as-is`
- **Title:** As Is: Renegotiating the Parts of Yourself | Room to Expand
- **Meta:** On the parts we build to survive, renegotiating them instead of fighting them, and how being accepted as is changes your relationship with yourself.

_Blog_

### As Is

Sean Paul Denny

10 August 2026

Things happen to us, and we build responses to survive them. Out of events, especially the early ones, we create parts, tools, ways of dealing with the world. That original coding sticks around. The nervous system is always scanning, and when it spots something familiar, it goes, "Oh, I already have a solution for this." It doesn't stop to check whether the solution is still valid. It just pulls it off the shelf and runs it.

That's why you can find yourself, decades later, reacting to a colleague's email with machinery you built at sixteen.

By now, most of us have heard some version of this. And for a lot of people, that's exactly the worrying part: the sense that the scanning just happens, that we're on autopilot with no say in the matter. But here's the piece most of us never notice: we're not stuck on autopilot. We don't have to be. We don't have to keep relying on those old parts, tools, and ways of dealing with the world. We can renegotiate them, and we can choose how we live.

This is where emotional capacity earns its keep. Capacity is what buys you the moment between the nervous system reaching for the shelf and you acting on what it grabbed. When you take that minute, you respond instead of react. And honestly, you might still do the old reaction anyway, especially at first. But now you're aware of it, and awareness is where renegotiation begins.

Renegotiation, it turns out, is a relationship. We have relationships with our parts. Some of them carry an age, some don't, and the age was never the important thing.

The relationship is the important thing.

#### Meet the fuck-it monster

Let me introduce you to one of mine.

Years ago, my therapist and I were doing internal family systems work. If you haven't come across it, internal family systems is an approach built on the idea that we're not one seamless self but a collection of parts, each with its own job, its own history, and its own reasons. You don't have to take that as a literal map of the mind. For me, giving a part a personality, even a name, is simply what makes it workable: something I can meet, get to know, and eventually renegotiate with, instead of a nameless reaction that just happens to me.

The part we identified, we came to call the fuck-it monster. The fuck-it monster was the part that would flip the table. The part that didn't care if the world burned. It gave me confidence, real confidence, but reckless confidence. Adversarial, confrontational, and very often completely wrong for the situation I aimed it at.

If you've read the earlier posts, you've already met its work. The guy carpet-bombing meetings with data? The fuck-it monster was in the room.

But here's what changed everything about how I relate to that part: learning where it came from.

Eleventh grade. A teacher accused me of something I didn't do. Someone had looked through her classroom window, apparently disrupting her class, and she decided it was me. When I tried to explain it wasn't, she wouldn't hear it. She didn't know me. It was a school of two thousand kids. "What's your name?" she demanded. And I said no. I'm not telling you my name. And I walked away, because this wasn't fair, and she wasn't trying to understand anything. She was bullying me.

She tracked me down anyway, through my homeroom teacher, and the next day I was in an office being asked why I hadn't given my name. I explained again: because she wasn't being fair, she wouldn't listen, and I didn't do it. That didn't matter either. It had to be me. I was forced to apologize.

So I said, "Okay. I apologize. But I'm not sorry." And I walked away.

I want you to notice something about that kid, because it took me decades to notice it. He was right. The accusation was false, the process was unjust, and refusing to hand over his name to someone who had already convicted him was, for a sixteen-year-old with no power in that room, a genuinely dignified move. The fuck-it monster wasn't born broken. It was born as protection, and that day, it worked.

The problem came later, when the same part kept flipping tables in rooms where nobody was bullying me.

And this is why the relationship matters more than the part. The answer was never to get rid of the fuck-it monster, and honestly, understanding it didn't come from insight alone. The understanding stayed theoretical until I could work with the anger and frustration in my body, and actually experience what that part had been carrying all those years. Today, the fuck-it monster is still here. It uses its anger for good now. I can still say fuck it, but I don't have to say it in a way that hurts me or anyone around me. It lets me stand up for myself and for what I believe in, and be kind while I do it.

Same part. Same fire. Different relationship.

#### Borrowed proof

So how does a relationship with yourself actually change? Not alone, in my experience. This is where other people come in: friends, partners, chosen family, practitioners. Not to fix you. To show you something.

Back when I couldn't go into a crowded coffee shop, I met a friend for a coffee and a walk. She arrived, and I was standing outside the shop, stuck at the wall I couldn't get over. And I asked her: would you go in for me?

"Yeah, sure, I'll get you the coffee."

That was it. No interrogation, no raised eyebrow, no "what do you mean you can't go in, it's just a coffee shop." For her it was just a coffee shop. For me it was a wall. I told her the whole story later, because I wanted to, not because she required it as the price of admission. In that moment I wasn't judged, wasn't shamed, wasn't wrong. I was just a person who needed a coffee carried out to him.

People sometimes describe this as other voices becoming your inner voice, and I used to expect it to work that way. It doesn't, quite. What actually happens is simpler: your voice was heard. You were seen. You were accepted as is. The healthy relationship doesn't install new self-talk. It hands you evidence that you were acceptable the whole time, and the internal monologue slowly updates, because the evidence changed.

One clear boundary on this, because "accepted as is" gets misused: it doesn't mean you get to do or say whatever you want. People keep their boundaries. Someone can say "that's not for me" and walk away, and that's their right. But if they choose to stay, if they choose to engage, they don't try to alter you, fix you, or judge you.

They just accept. And every time someone does, it gets a little easier to do it for yourself.

#### The giggle

The deepest shift this work made in me is the move from external validation to internal, and I can tell you the exact moment I noticed it, because I started giggling on my practitioner's table.

She asked why. I said: "Because it's so simple, and it feels maybe not good but right. Maybe not right but good."

Here's what was so funny. For most of my life, every situation carried this enormous invisible weight: how will people respond? Will they like me? Will they like it? Will they challenge it? Being right, being picked, being the one with the best data, all of it was external validation wearing a work badge. And on that table I realized I could just live by my values and my principles, and the judgment was done. Already complete. If somebody doesn't like it, that's fair. They don't have to. If it's a shared responsibility, we still work to a resolution together. If it's not, they're free to walk away, and so am I. That applies at work, in friendship, in love.

Take honesty. The old weight: should I say what I really think? What if they don't like it? What if it hurts their feelings? The principle: I am honest. And honest doesn't mean blunt, and it doesn't mean rude. You can be honest in a kind way. But once the principle decides, the spinning stops, and what's left is relief. I don't have to worry about this. I can just act. I can just take the step.

Do I still make mistakes? Of course. That's part of being human. But a mistake made while living your principles is something you can stand behind and learn from. A mistake made while chasing approval just feeds the spin.

The shift feels like lightness. Like space. Like you have expanded.

#### The room and who runs it

I've written here about capacity, the room you have for everything that's true. This post is about who runs that room, and the answer is: your relationship with yourself. The parts you've stopped fighting. The evidence, borrowed from people who accepted you as is, that you were never the problem. The principles that end the spin before it starts.

These days, I can walk into the coffee shop. Sometimes it's still uncomfortable, and that's okay, because I know I'm allowed to take up space there. And when my nervous system spots something familiar and reaches for the old solution on the shelf, I can meet it like a relationship too: don't worry. I got this. It's okay.

When you practice making space for yourself, the rest of the room follows.

← All writing
Get in touch →

---

## Blog post — Washing the Dishes

- **File:** `washing-the-dishes.html`
- **URL:** `/washing-the-dishes`
- **Title:** Washing the Dishes: On Patience and Presence | Room to Expand
- **Meta:** On learning patience at the kitchen sink: washing the dishes to be present, not to get them done, and a practice you get to keep everywhere else.

_Blog_

### Washing the Dishes

Sean Paul Denny

17 August 2026

I never liked washing the dishes. My parents tried to bribe my brother and me to do them, and not even wash them, just put them into the dishwasher, and I still wasn't good at it. Potential money on the table, and I let the plates stack up anyway. Plates in the sink were a common thing. Plates stacked next to the sink were a common thing.

Here's the part that makes me laugh now: I always rinsed them. I didn't want them to be dirty, so I would take the time to rinse them, but I wouldn't wash them until I had no plates left. I cared enough for the half-gesture, just not the whole thing.

The story I told myself was that washing dishes was taking up my precious time. The truth is, that time was going to sitting on the sofa, watching a show, playing a game. The dishes were stealing time from not actually doing anything. And still I would stand there frustrated, in a hurry, wanting it to be done, done, done.

Thich Nhat Hanh writes about washing the dishes to wash the dishes, not to get them done. When I first came across it, I thought, oh yeah, that's neat, and I did not see myself ever doing it. I think that's how these things work. You're made aware of something, and it seeps in, and one day you start thinking about it, and when you start thinking about it, you start making space to do something about it. The information arrives long before the experience does.

I had to work my way there in stages. I used to walk with loud, shouty music. Then I traded the music for audiobooks, using the time more wisely, or more differently I should say. And now I mostly prefer to just walk. Each stage was a little slower than the last. Patience, it turns out, is also something you practice at a pace you can handle.

Somewhere in there I remembered a Japanese parable about a samurai who was made a janitor as an act of shame. He didn't accept the shame. He simply became the best possible janitor, because the point was never to be a samurai. The point was to live by his code, and he could do that holding a mop.

So I started washing the dishes because I'm the one who dirtied them. Responsibility got me to the sink. And if I'm going to clean them, I should do it well. Which, I want to be honest, is also not quite the point. It's not performative. It's not can you do it the best and the fastest. It's can you just be present while you do it.

That's another stage entirely, finally standing at the sink and realizing I'm no longer in a hurry. I still don't love washing the dishes. It does not fulfill me. But I am content to take the time, to wash them well with warm water, to make them ready to be used again by myself or somebody else. Content, not fulfilled. There's a difference, and the difference is the whole practice.

There is real humor in it too. Standing there thinking, I can't believe I'm cleaning this thing and I don't hate it. It doesn't suck. That small surprise is worth paying attention to, because it becomes a reflection point for everything else I don't want to do. I catch myself going, oh, I don't want to do that, and then I remember: doing the dishes wasn't really so bad.

The dishes are a good anchor precisely because they're an everyday thing. We make dishes dirty every day, so every day offers the same small practice: notice the resistance, stand there anyway, let the hurry drain out. There's a satisfaction in cleaning something well, not because anybody's keeping score, but because the thing deserves to be cleaned well.

The goal is not to clean the dishes. The goal is to be present while cleaning the dishes, and nothing else is required. The work will be done when it's done. And a patience you practice at the sink, every single day, is a patience you get to keep everywhere else.

← All writing
Get in touch →

---

## Privacy Policy

- **File:** `privacy.html`
- **URL:** `/privacy`
- **Title:** Privacy Policy | Room to Expand
- **Meta:** How Room to Expand handles your personal data: the email newsletter, booking, hosting, and your rights under the GDPR.

_Your data_

### Privacy Policy

This page explains what personal data Room to Expand collects, why, and what your rights are. It is written to be readable. If anything is unclear, email me and I will explain it.

#### Who is responsible

The controller for this website is:

Sean Paul Denny (Room to Expand) Neukölln, 12047 Berlin, Germany Email: seanpauldenny@gmail.com

#### The email newsletter

If you sign up for the newsletter, I collect your email address, along with the date, time, and IP address of your signup and confirmation. That information is the record of your consent.

Why: to send you new blog posts and occasional related updates. Legal basis: your consent (Art. 6(1)(a) GDPR).

Double opt-in: after you sign up you receive a confirmation email, and nothing is sent until you click the link in it. Processor: the newsletter runs on MailerLite (MailerLite Limited), which stores and sends the emails on my behalf under a data processing agreement. Unsubscribe: every email has a one-click unsubscribe link, and you can withdraw your consent at any time, with no effect on the lawfulness of anything sent before. Your address is kept until you unsubscribe, then removed.

I will never sell or share your address, and I will not use it for anything other than what you signed up for.

#### Booking a session

The booking calendar is provided by Cal.com. When you book, the details you enter, such as your name, email, and chosen time, are processed by Cal.com to arrange the session. Legal basis: taking steps at your request prior to and during our arrangement (Art. 6(1)(b) GDPR).

#### Hosting and server logs

The site is hosted on Netlify. Like any web host, Netlify processes technical data in server logs, for example your IP address, browser type, and the time of the request, so the site can be delivered securely and reliably. Legal basis: legitimate interest in operating a secure website (Art. 6(1)(f) GDPR).

#### Fonts

The site's typefaces are hosted on this site itself. Loading them sends no data to any third party.

#### External links

Links to other sites, such as Instagram or the Pantarei Approach website, take you off this site, where this policy no longer applies. Please read their own privacy notices.

#### Cookies

This website does not set its own tracking or advertising cookies. Embedded third-party tools, the booking calendar and the newsletter form, may set cookies or local storage needed for their own function when you interact with them.

#### Your rights

Under the GDPR you have the right to:

- access the data held about you;

- have inaccurate data corrected;

- have your data erased;

- restrict or object to processing;

- receive your data in a portable format;

- withdraw consent at any time; and

- lodge a complaint with a supervisory authority.

To exercise any of these, email seanpauldenny@gmail.com. For Berlin, the supervisory authority is the Berliner Beauftragte für Datenschutz und Informationsfreiheit.

Last updated: December 2026. This policy may change as the site changes; the current version always lives at this address.

---

## Newsletter block (on /blog)

_Eyebrow:_ Get it by email

#### New posts in your inbox

A new reflection most weeks. Unsubscribe anytime, and I will never share your address.

- Email field (required)
- Consent checkbox (required, unticked): "I agree to receive new blog posts and occasional updates from Room to Expand by email. I can unsubscribe at any time. See the Privacy Policy."
- Button: Subscribe
- Note: "You will get a confirmation email to click before anything is sent (double opt-in)."
- Success state: "Almost there. Check your inbox and click the confirmation link to finish subscribing."

