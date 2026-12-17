# Unspool Studio

Unspool turns a podcast episode into social-ready video clips. You read the transcript, highlight what's worth sharing, and export vertical video with captions. AI suggests the best moments to start from.

**Live at [unspoolstudio.com](https://unspoolstudio.com)** (early access).

I designed and built it on my own: product, brand, design system and the full-stack app. The source is private, so this repo is a case study.

![Unspool in use: AI-suggested clips appear on the canvas, the transcript highlights each clip, then the clip is styled and exported as captioned video](images/demo.gif)

For a narrated walkthrough, watch the [product demo on YouTube](https://www.youtube.com/watch?v=O0bn_UeaVRQ).

<a href="https://www.youtube.com/watch?v=O0bn_UeaVRQ"><img src="images/demo-video.jpg" width="420" alt="Watch the Unspool Studio product demo on YouTube"></a>

## The problem

Podcasters know clips grow an audience, but cutting them is slow. Most tools hand you a waveform and a timeline, which assumes you think in seconds and know how to edit. The person who records a show is often not the person who has time to clip it.

## The bet: the transcript is the interface

If you can read, you can clip. In Unspool you never scrub audio. You click a word, extend the selection, and press Enter.

<p align="center">
  <img src="images/transcript-select.jpg" width="420" alt="A passage selected in the transcript, with a floating bar to clip it (Enter) or play it">
</p>

The selection bar has keyboard shortcuts on every action (Space to play, Enter to clip, Esc to clear), so a practiced user can clip an episode without touching the mouse.

## A canvas instead of a timeline

Clipping isn't linear. You pull a few moments from one episode, compare them, and stitch the best into a reel. A timeline fights that, so Unspool uses a node canvas: sources at the top, clips branching off them, reels collecting clips. The structure of the work stays visible.

## AI as a starting point

**Suggest Clips** reads the transcript and proposes moments worth sharing, each with a title and a summary. Suggestions land on the canvas as ordinary clips, marked Suggested, and the transcript highlights the exact passage each one covers. You keep, trim or delete them like any clip you made yourself. You can rate each suggestion with a thumbs up or down.

![Suggested clips on the canvas, with the transcript highlighting the passage for the selected clip](images/app-canvas-transcript.jpg)

## Clip agents

An agent follows a show. When a new episode drops, it transcribes it, picks the moments worth clipping and posts them to a feed, one message per episode, with each clip ready to play or open in a canvas. You tell it how you work once: email per episode or a daily digest, clip length, how many clips per episode, and the aspect ratio, color palette and caption font to render in. Thumbs up or down on each batch tells it how it did.

![The clip agent feed for one show, with the settings that control it: notifications, clip length, clips per episode, aspect ratio, palette and caption font](images/agent.jpg)

## From idea to shipped

- **Search any podcast, or bring your own audio.** Episodes come in through podcast search or upload, then get transcribed with speaker labels and names.
- **Export for each platform.** Pick a platform and aspect ratio (wide, square or vertical) and a caption style. Exports carry burned-in captions, a speaker footer and an optional waveform.
- **A real design system.** I designed the components in Figma and migrated the whole app onto shared tokens, so the product and the Figma file stay in step.
- **Hard problems along the way.** Many podcasts use dynamic ad insertion, so the audio you download can differ from the audio that was transcribed and the captions drift. Unspool now seals the audio it transcribed and always renders from that copy.

![Styling a clip for export: platform, aspect ratio and caption palette, with a live preview](images/app-export.jpg)

## Under the hood

Next.js and React, Supabase (Postgres, auth, storage), AssemblyAI for transcription and speaker identification, OpenAI for clip suggestions and the agent, Resend for email, PostHog for product analytics, deployed on Vercel. About 1,300 commits since August 2025, with a Vitest suite.

![Unspool landing page](images/landing.jpg)

---

[Matt Vaccaro](https://github.com/mtvaccaro), product designer and builder in New York.
