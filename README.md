# Python Automation & Media Pipeline Showcase

Custom **Python + Linux** automation workflows built for content creators, small agencies, and businesses—focused on eliminating repetitive manual work with reliable, self-healing scripts.

> **Live Demo Video:** [https://youtu.be/hm8fQkTX2n8]
> **Live Production Channel (Powered by This Pipeline):** [KnowWhy on YouTube](http://www.youtube.com/@KnowWhy_YT1)

## Featured Build: End-to-End Automated YouTube Production Engine
A fully autonomous Linux/Python pipeline that turns a topic queue into finished, captioned 16:9 long-form videos and 9:16 vertical Shorts, then schedules them to YouTube at US/UK peak hours.

- **AI Scripting & Storyboarding:** Structured JSON multi-chapter script generation via Google Gemini API with automatic retry/fallback.
- **Voiceover & Word-Synced Captions:** Neural TTS (`edge-tts`) with exponential-backoff socket recovery and frame-accurate `.ass` word-highlighted subtitles.
- **Hybrid Visual Rendering:** Automated SVG rendering (`rsvg-convert`) + framed high-resolution image compositing (`Pillow`) + `FFmpeg` H.264/AAC assembly with background audio ducking.
- **Hands-Free Scheduling:** YouTube Data API v3 peak-hour scheduling (`publishAt`), quota-safe retry queue, auto-refilling topics, and 48-hour performance tracking via Ubuntu `systemd` timers.

**Tech Stack:** `Python 3` · `FFmpeg` · `asyncio` / `aiohttp` · `Google Gemini API` · `YouTube Data API v3` · `Pillow` · `rsvg-convert` · `Linux systemd`

## Services Available (Fixed-Price, 2–4 Day Turnaround)
1. **Video & Shorts Automation Pipelines:** Auto-captioning, batch clipping/resizing, TTS voiceovers, and scheduled YouTube/Drive uploads.
2. **PDF, Excel & Google Sheets Automators:** Bulk invoice/report generation, CSV/Excel cleaning, and automated Google Sheets or WhatsApp/Email lead routing.
3. **Web Scrapers & Scheduled Alert Bots:** Price, listing, or job monitors running on Linux cron/`systemd` with instant notifications.

## Contact
- **Email:** [rudransh.algo@gmail.com]
- **GitHub:** [rudransh-algo]
