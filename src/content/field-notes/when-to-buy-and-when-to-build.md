---
title: "When to buy, and when to build"
description: "We used an external tool for our certificates because it was fast and trusted. A few months later I replaced it with something I built in under a week. This is how I made that call."
date: 2026-11-28
tags: [build vs buy, product strategy, engineering]
---

"Should we build this ourselves?" is one of those questions I used to think had an obvious answer. As an engineer, my first instinct is usually yes, because building things is fun. As someone learning product, I have been told many times that the answer is usually no, because your time is better spent on the thing only you can make.

This year I had to actually make that call, and I learned that the question is less "buy or build" and more "is the reason we bought this still true?"

## Why we bought it in the first place

On our platform, people get a digital certificate when they finish a course. When the feature launched, we used a well-known credentialing platform. We sent it a name and a course, and it made the badge, hosted it and emailed the learner. It was fast to integrate, and having a known name behind the certificate made it feel more legit. If I go back to that moment, I would make the same choice.

## Why I started doubting it

A few months later, two things were bothering me. The subscription was costing a few thousand dollars a year, which is a lot for a startup, especially for a feature we did not charge for. And we had almost no control over the experience. The email, the badge design and the page where you verify a certificate all belonged to the vendor, so the happiest moment a learner had with us was happening on someone else's website.

But I also knew that "it is expensive and a bit ugly" is not enough reason to build. A lot of tools are both and still worth it. So instead of asking "can I build this?" (the engineer in me already said yes), I tried a smaller question: which part of this do learners actually use?

## The thing people actually cared about

The usage data pointed to one thing, sharing. People were not downloading the PDF to frame it on their wall. They were posting it on LinkedIn and adding it to their profile. When I thought about it, that made sense, because the reason most of us want a certificate is to show other people what we learned.

So we were paying for a big platform, but the value was in one small part of it, and that small part was exactly the one we could not change. That was the moment I felt confident enough to propose building it.

## What I built

I tried hard to build only that small part and nothing else. The flow is pretty simple:

```
course completed
  -> create Credential (status = PENDING)
  -> enqueue a finalize task
       render the badge as PNG and PDF
       upload both to blob storage
       mark ISSUED, give it a public_id
       send the email
  -> an hourly job retries anything stuck in PENDING or FAILED
```

Every certificate gets a public page at `/credentials/<public_id>/` that anyone can open without an account. I was a bit worried that we would lose the "known name" credibility of the vendor, but in the end a stable page showing who issued it, to whom, for which course and when does that job well.

Then the sharing, which was the whole point:

- **Add to LinkedIn profile.** LinkedIn accepts a link with the certificate name, issuer, date and URL as query parameters, so one click opens the form already filled in.
- **A ready-made post.** The share button opens LinkedIn or X with a short post the learner can edit, with the verification link inside.
- **Knowing what works.** Shared links carry a `?src=` tag and the page sends a small event when someone clicks share, so we can see which channel brings people back.

And I said no to a lot: no badge designer, no admin dashboard for every edge case, no settings nobody asked for. The first version took under a week. It runs on infrastructure we already pay for, so the extra cost is close to zero.

We cancelled the subscription only after everything was live and checked in production. The old certificates still work, and hundreds of new ones have been issued since.

A nice side effect of owning it: small improvements became easy. Certificates are now issued in the language the course was taken in, and I rewrote the email so the share button is the first thing you see.

## What I would ask next time

I am sure I will face this question again, so this is the list I wrote for future me:

1. Which part of the tool do people actually use? Check the data, not the feature list.
2. Is that the part we can control the least?
3. What is the smallest thing I can build that covers only that part?
4. What happens to the old data, old emails and old links when we switch?

Most of the time, I think the answer will still be "keep buying". This time it was not, and I got to build the part of the product people were proudest of, which was a pretty good week.
