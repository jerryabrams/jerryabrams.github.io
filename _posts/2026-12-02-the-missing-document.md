---
layout: post
title: "The Missing Document That Uncovered a Hidden Vendor"
date: 2026-12-02
---

I had not been at the company long. They brought me on to build a vendor management program, because there wasn't one. Vendors fell through the cracks. Nobody collected annual attestations, and supporting documents were not gathered or kept current.

Then the PCI DSS assessment started, and the gap stopped being theoretical.

### The question

The assessor asked something simple: who are your primary payment processing vendors, and where are their supporting documents?

We could name the vendors. We could not produce current documents for them.

### The meeting

My team was called into a meeting with the executives, who wanted to know how the process had failed. My manager made no excuses. He introduced me as the person who would design and build the vendor management program.

I was new, and nobody in that room knew me yet. I wasn't nervous. I let everyone speak first, then I explained the situation plainly. The company had no program in place and no trained staff to catch something like this. These weren't errors or mistakes. They were situations nobody had been set up to see.

That distinction matters. If you treat a gap like an error, you go looking for someone to blame. If you treat it like a situation, you look for the process that's missing.

### The vendor behind the vendor

I contacted the payment vendor and asked for its PCI Attestation of Compliance (AOC). The vendor gave several reasons for not providing it. But the shame was on us for not noticing it was missing sooner.

After several conversations, the real story came out. The vendor was not processing our payments. A fourth party was, and we had never heard of it.

I asked to meet with the fourth party and vet it properly, including its AOC. Everyone agreed. We met, completed the vetting, and obtained the AOC and the other documents we needed.

### Getting through the assessment

The vendor put a temporary fix in place to get us through the assessment. It put us behind schedule, but we found the gaps, fixed them, and the company obtained its own AOC within the allowed timeframe, with no negative mark on our public listing.

### Building the program

The band aid got us through the assessment. The real fix was the program.

I started right away, beginning with the front of the vendor lifecycle: sourcing, vetting, and onboarding. For each one I detailed every step and built a very detailed process flow, so the next vendor with a hidden provider would be caught at the door instead of in the middle of an audit.

There was no GRC tool. Every piece of it was manual: the process flows, the tracking, the document collection. We managed that way until the program was complete.

### What I took from it

A missing document usually points to a missing process. When something like this surfaces, don't start by asking who made the mistake. Ask what was missing that would have caught it, and then build that.

And always ask your vendors who their vendors are.

*If you're building a vendor program from scratch, my free templates are on [GitHub](https://github.com/jerryabrams), including a vendor contract toolkit and a PCI DSS audit readiness tracker.*

