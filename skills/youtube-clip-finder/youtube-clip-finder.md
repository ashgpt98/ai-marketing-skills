---
name: "youtube-clip-finder"
description: "Paste a YouTube link to get clickable timestamps of the most clip-worthy 15–90s moments for viral Reels/Shorts or brand-page videos, with hook text, virality score and transcript excerpt."
---

# YouTube Clip Finder

Turns any YouTube video (podcast, interview, client brand video, keynote, webinar) into a ranked list of clip-worthy moments, each with a clickable timestamp an editor can jump straight to.

## Step 1 — Get the transcript (try in this order)

**A. yt-dlp (default).** Install once if missing: `pip install yt-dlp --break-system-packages -q`. Save the script below to the scratchpad as `fetch_transcript.py` and run `python3 fetch_transcript.py "<youtube url>"`. It prints title, channel, duration, video ID, then `[mm:ss] text` lines in ~10s chunks. Prefers manual captions, then auto captions (English, Hindi, then original language).

```python
#!/usr/bin/env python3
"""Fetch a YouTube transcript via yt-dlp and print it as [mm:ss] lines (~10s chunks)."""
import sys, json, glob, os, subprocess, tempfile, re

def vid_id(url):
    m = re.search(r'(?:v=|youtu\.be/|shorts/|live/|embed/)([\w-]{11})', url)
    return m.group(1) if m else url.strip()

def ts(sec):
    sec = int(sec); h, r = divmod(sec, 3600); m, s = divmod(r, 60)
    return f"{h}:{m:02d}:{s:02d}" if h else f"{m:02d}:{s:02d}"

def main():
    vid = vid_id(sys.argv[1]); url = f"https://www.youtube.com/watch?v={vid}"
    d = tempfile.mkdtemp()
    base = ["yt-dlp", "--skip-download", "--sub-format", "json3", "-o", f"{d}/t", url]
    # manual subs first (more accurate), then auto-generated; English, Hindi, then anything
    for flags in (["--write-subs", "--sub-langs", "en.*,hi.*"],
                  ["--write-auto-subs", "--sub-langs", "en,en-orig,hi"],
                  ["--write-auto-subs", "--sub-langs", ".*-orig"]):
        subprocess.run(base[:1] + flags + base[1:], capture_output=True, text=True, timeout=120)
        files = glob.glob(f"{d}/*.json3")
        if files: break
    if not files:
        sys.exit("NO_TRANSCRIPT")
    meta = subprocess.run(["yt-dlp", "--skip-download", "--print", "%(title)s|||%(duration)s|||%(channel)s", url],
                          capture_output=True, text=True, timeout=60).stdout.strip()
    title, dur, ch = (meta.split("|||") + ["", "", ""])[:3]
    events = json.load(open(files[0])).get("events", [])
    print(f"TITLE: {title}\nCHANNEL: {ch}\nDURATION: {ts(float(dur or 0))}\nVIDEO_ID: {vid}\nLANG_FILE: {os.path.basename(files[0])}\n---")
    chunk_start, buf = None, []
    for e in events:
        txt = "".join(s.get("utf8", "") for s in e.get("segs", []) or []).replace("\n", " ").strip()
        if not txt: continue
        t = e.get("tStartMs", 0) / 1000
        if chunk_start is None: chunk_start = t
        buf.append(txt)
        if t - chunk_start >= 10:
            print(f"[{ts(chunk_start)}] {' '.join(buf)}"); chunk_start, buf = None, []
    if buf: print(f"[{ts(chunk_start)}] {' '.join(buf)}")

if __name__ == "__main__":
    main()
```

If it prints `NO_TRANSCRIPT` or errors (blocked IP, no captions, private video), go to B.

**B. Browser.** Open the video in the built-in browser (or Claude in Chrome if that's the one available), expand the description, click "Show transcript", and read the transcript panel with `get_page_text`. Keep the timestamps.

**C. Ask the user to paste.** Tell them: on YouTube, click "...more" under the video → "Show transcript" → select all the transcript text → paste here. Also ask for the link if they haven't given it (needed to build clickable timestamps).

Never invent transcript content. If all three fail, say so.

## Step 2 — Read the whole transcript, then pick moments

Read the entire transcript before choosing. Look for self-contained moments that work **with zero context** — a stranger scrolling should get it in the first 3 seconds.

Strong signals:
- **Contrarian / hot take** — "Everyone says X, but actually..."
- **Surprising number or fact** — a stat, a cost, a before/after
- **Story with a turn** — setup → tension → payoff, ideally a failure or a pivot
- **Practical insight / framework** — "the 3 things I look for", a clear how-to
- **Emotion** — vulnerability, pride, frustration, a laugh
- **Quotable one-liner** — a sentence that works as a caption on its own
- **Heated exchange / disagreement** between speakers
- **Brand-page gold** — founder vision, customer/expert proof, product demo explained simply, behind-the-scenes, purpose/values

Avoid: intros, sponsor reads, "as I said earlier" references, inside jokes, moments that need the previous 5 minutes to make sense, and anything that misrepresents what the speaker meant when cut out of context.

## Step 3 — Set clip boundaries

- Length: **15–90 seconds**, chosen per moment (punchy one-liner ≈ 15–30s, story or insight ≈ 45–90s).
- **Start** on the hook sentence, not the question lead-in — unless the question itself is the hook. Start 1–2s before the first word.
- **End** right after the payoff line; cut before rambling or the next question.
- Transcript chunks are ~10s, so state times as best estimates and tell the editor to fine-tune ±3s.

## Step 4 — Output

Default: **8–12 clips** for videos over 20 minutes, **3–6** for shorter ones (or whatever number the user asks for). Rank by virality score, highest first.

Start with one line: video title, channel, duration, and how the transcript was obtained (auto captions can mishear names/jargon — flag that).

Then, for each clip:

### 1. [Short working title] — ⭐ 8/10
**▶ [12:34 – 13:41](https://www.youtube.com/watch?v=VIDEO_ID&t=754s)** · 67s · Best for: Viral / Brand page / Both
**Hook (on-screen text, first 3s):** "..." (≤ 10 words, curiosity or tension, no clickbait the clip doesn't pay off)
**Why it works:** hook type (Contrarian / Insight / Story / Emotion / Humour / Stat / Debate) + one sentence on why it'll stop the scroll.
**Transcript excerpt:**
> the actual lines spoken, trimmed with "..." where needed

Link rules: `t=` is the **start time in total seconds** (12:34 → 754s). Use `https://www.youtube.com/watch?v=VIDEO_ID&t=Ns` for every clip so it opens at that moment.

Virality score guide: 9–10 = standalone hook + strong payoff + broad appeal; 7–8 = strong for a niche audience; 5–6 = solid brand-page filler; below 5 = don't include.

End with a short **"Editor notes"** block: 1–2 lines on any clips that pair well as a series, any that need a subtitle for jargon, and the top 3 to cut first.

If the user asks, also export the list as a spreadsheet (columns: #, Title, Start, End, Duration, Link, Score, Best for, Hook, Why, Excerpt).