---
name: "video-funnel-mapper"
description: "Review a batch of video files (up to ~100+) and map each to TOFU, MOFU or BOFU for a PDRN serum Meta ads campaign targeting Indian women 18–45; outputs a funnel mapping table."
---

# Video Funnel Mapper (D2C serum example)

Goes through a folder of video files, works out what each one actually contains (hook, visuals, voiceover, on-screen text, CTA), and assigns it to the best funnel stage for a **Meta ads** e-commerce campaign selling a **PDRN face serum (~₹700–800)** to **women aged 18–45 in India**. The deliverable is a **funnel mapping table** (one row per video) plus a short summary of top picks and gaps.

This is generic: no brand name is needed. If the user offers brand details, use them, but never block on them.

## Fixed campaign context (do not ask again)

- Product: PDRN (polydeoxyribonucleotide, often called "salmon DNA") serum, ₹700–800. Repair, glow, hydration and skin-barrier positioning, popularised by K-beauty and in-clinic "skin booster" treatments.
- Channel: Meta (Instagram Reels, Stories, Facebook Feed/Reels). Mobile-first, often watched on mute.
- Audience: women 18–45, India. Language may be English, Hindi or Hinglish (also regional).
- Goal: drive e-commerce sales.

## Step 1: Get access to the videos

1. Ask the user to connect the folder (or use the one already connected). List it recursively and count the video files (`.mp4 .mov .m4v .webm .mkv .avi`). Report the count, total size and anything skipped.
2. Don't stage 100 raw videos into the cloud. Do the heavy lifting where the files are:
   - If the device shell (`device_bash`) is available, check `which ffmpeg ffprobe` there. If they're present (or install with one command), extract everything on the device into a scratch subfolder `_funnel_review/` inside the connected folder, then stage only those small outputs.
   - If ffmpeg can't run on the device, stage the videos to the cloud in batches that fit the per-call limit (largest files alone) and extract there.

## Step 2: Extract what Claude needs to "watch" each video

For each video, produce:

**a) Metadata** via ffprobe: duration, width × height (aspect ratio: 9:16, 4:5, 1:1, 16:9), and whether it has an audio stream.

**b) Two contact sheets** (JPGs Claude can Read):
- **Hook sheet**: frames at 0, 0.5, 1, 1.5, 2, 2.5, 3 s. The first 3 seconds decide TOFU suitability.
- **Full sheet**: 12 frames evenly spaced across the whole video, tiled 4×3.

```bash
# full sheet: 12 evenly spaced frames
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$f")
FPS=$(python3 -c "print(12/max(float('$D'),1))")
ffmpeg -v error -y -i "$f" -vf "fps=$FPS,scale=360:-2,tile=4x3" -frames:v 1 "$out/${name}_full.jpg"
# hook sheet: first 3 s at 2 fps
ffmpeg -v error -y -t 3.5 -i "$f" -vf "fps=2,scale=360:-2,tile=7x1" -frames:v 1 "$out/${name}_hook.jpg"
```

**c) Audio transcript**: extract mono 16 kHz audio (`ffmpeg -i "$f" -vn -ac 1 -ar 16000 "$out/${name}.wav"`), then transcribe in the cloud with Whisper (`pip install openai-whisper --break-system-packages` or faster-whisper; model `small`, or `medium` if there's a lot of Hindi/Hinglish). Keep timestamps. Mark music-only or silent videos as such.

Process in batches of ~10 videos so a timeout never loses work. Keep a `progress.csv` so the run can resume.

For 50+ videos, it's fine to split the review (Step 3) across parallel subagents, ~10–15 videos each. Give each one this rubric and the exact output columns, then merge the results.

## Step 3: Review each video against the rubric

Read both contact sheets and the transcript. Note: the hook (what happens in the first 1–3 s), the format (UGC/selfie, influencer, studio, demo, talking-head expert, animation, testimonial, unboxing), on-screen text, voiceover message, product visibility, price/offer mentions and CTA.

Score each stage **1–5** and pick a **primary** stage (plus a secondary if it scores ≥4).

### TOFU (awareness / cold audiences): the goal is to stop the scroll and spark curiosity

Strong signals:
- A scroll-stopping hook in the first 1–3 s: a bold visual, a question, a relatable skin moment, a trend format, or a "what is salmon DNA skincare?" curiosity angle.
- Leads with the problem or aspiration (dull skin, tired skin, glow, "glass skin", post-acne marks, uneven texture, early fine lines), not with a hard sell.
- Native, entertaining or relatable UGC/influencer feel; a trending sound or format.
- Works on mute: captions or clear visual storytelling.
- Short (6–20 s ideal, ≤30 s), 9:16 for Reels/Stories.
- Broad appeal across 18–45, or clearly built for a big sub-segment.

Weak for TOFU: opens on a packshot or logo, opens with price, slow intro, dense ingredient lecture, landscape-only.

### MOFU (consideration / engaged audiences, video viewers, page engagers): the goal is to build belief and trust

Strong signals:
- Education: what PDRN is, how it works, why it's trending, how it compares to in-clinic skin-booster treatments, what to pair it with.
- How to use: routine placement, texture and application shots, absorption, layering.
- Proof: testimonials, reviews, 2/4/8-week diaries, expert or dermatologist talking heads, ingredient credibility, (compliant) before/after.
- Objection handling: sensitive skin, Indian weather and humidity, oily/combination skin, does it suit my age, is it worth it.
- 15–60 s is fine. A clear product reveal, but the CTA is soft.

### BOFU (conversion / retargeting: add-to-cart, site visitors, warm audiences): the goal is to close the sale

Strong signals:
- Product front and centre: packshot, unboxing, close-ups of the bottle, dropper, texture.
- Price, offer or value angle. ₹700–800 is an impulse-friendly price point, so "clinic-style results at a fraction of a treatment's cost", combo/bundle, discount, free shipping, COD, limited-time offer.
- Clear, direct CTA: "Shop now", "Order today", "Link in bio", "Tap to buy".
- Social proof in numbers (ratings, units sold, reviews) and a guarantee or ease-of-buying cues.
- Short and direct (6–20 s); works well as Stories and Reels retargeting.

### Audience sub-segment tag

Tag the age group each video speaks to best:
- **18–24**: acne marks, glow, trends, dewy skin, budget-conscious, Gen-Z humour and format.
- **25–34**: dullness, pigmentation, stress or screen-time skin, early anti-ageing, "skin-booster at home".
- **35–45**: fine lines, firmness, elasticity, repair, maturity and credibility of the speaker.
- **All**: broad.

### Compliance and quality flags (always check)

Flag, don't silently reject:
- **Meta policy**: no copy that asserts or implies personal attributes ("Do you have acne?" or "Your wrinkles…"); no negative self-image framing; before/after only if realistic and not misleading; no unrealistic or medically guaranteed results.
- **India/ASCI**: no drug-like or medical claims for a cosmetic ("cures", "heals scars permanently", "treats acne", "removes pigmentation 100%"); unsubstantiated superlatives ("No.1", "clinically proven" without proof); influencer content must carry a disclosure (#ad / collab); beauty filters that exaggerate results are a problem.
- **Production**: wrong aspect ratio, missing captions on speech-led videos, poor audio, low resolution, watermark from another platform (TikTok/CapCut), text inside Meta's safe zones, a competitor's product visible.

If a video is unusable as-is, mark the primary stage as **"Not recommended"** or **"Needs edit"** and say why.

## Step 4: Build the funnel mapping table

One row per video, sorted by primary stage then by score. Columns:

| # | File name | Duration | Aspect ratio | Language | Format type | Hook (first 3 s) | Key message | Primary stage | Secondary stage | TOFU score | MOFU score | BOFU score | Best moment (mm:ss–mm:ss) | Age segment | Why this stage | Compliance / quality flags | Suggested fix (if any) |

- Keep "Why this stage" to 1–2 specific sentences that point to what's in the video (e.g. "Opens with a close-up of dewy skin and the question 'salmon DNA on your face?'; no product until 0:08").
- "Best moment" means the strongest stand-alone segment for that stage, so the editor knows what to pull.
- "Suggested fix" covers quick wins only: add captions, trim the intro, add a price super or CTA end-card, crop to 9:16.

Deliver it as an **Excel file** (load the xlsx skill first): sheet 1 is the mapping table with freeze panes, filters and colour-coded stages; sheet 2 is the summary below. Save it in the user's connected folder as `Funnel_Mapping_<date>.xlsx`. If no folder is connected, send it in the chat.

## Step 5: Summary (sheet 2 + a short chat reply)

- Count per stage (TOFU / MOFU / BOFU / Needs edit / Not recommended).
- **Top 5 picks per stage**, with one line each.
- **Gaps**: e.g. "Only 3 BOFU-ready videos, no offer or price creative" or "Nothing speaks to 35–45", plus what to shoot or edit to fill them.
- **Compliance hot list**: videos that must not run without changes.
- A suggested starting test: which 3–4 creatives per stage to launch first.

In the chat, keep the reply short: the counts, the biggest gap and the file location. The detail lives in the sheet.

## Rules

- Base every judgement on what was actually seen or heard in the frames and transcript. Never guess from the file name. If a video couldn't be processed (corrupt, no frames), list it as "Not reviewed" with the reason.
- One video can serve two stages. Pick the stronger as primary and note the other.
- Don't modify, rename or delete the user's original videos. Scratch outputs go only in `_funnel_review/`.
- Don't ask for brand details, the audience or the platform. Those are fixed above.