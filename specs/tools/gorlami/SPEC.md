# SPEC: Project Gorlami 🎬🤌

**Status:** Draft / Backlog Idea  
**Category:** Tools / Presentation Add-ons  
**Inspiration:** Brad Pitt as Lt. Aldo Raine in *Inglourious Basterds* ("*Gorlami... Antonio Margheriti... Dominic Decoco*").

---

## 🎯 Goals
- An automated AI video presenter pipeline for presentation decks (Reveal.js / JSON / Markdown / PDF).
- Given a slide deck, generate a talking-head AI avatar video of Riccardo presenting each slide.
- **The Signature Twist ("Gorlami Effect"):** Spoken in English with an authentic, comically exaggerated Italian accent (gestures, intonation, expressive cadence) presenting technical concepts with charismatic warmth.
- Modularity: Acts as an add-on or extension to Riccardo's slide & presentation skill engines (`compile_slides.py`, Reveal.js, Marp, `ricclife-with-gemini-pvt`).

## 🚫 Non-Goals
- Generic boring corporate AI avatars (e.g. lifeless robotic HeyGen/Synthesia talking heads).
- Replacing live human talks for keynotes — this is designed for asynchronous async decks, demo walk-throughs, teasers, and internal SRE presentations.

## 🏗️ Architecture & Pipeline
1. **Slide Ingestion & Script Extraction:**
   - Parse slide decks (JSON slides, Markdown bullet points, speaker notes).
   - Generate per-slide speaker transcript tailored with phonetic Italian-English phrasing.
2. **Audio Synthesis (TTS with Italian English Accent):**
   - High-fidelity voice cloning / accent conditioning (e.g. ElevenLabs, Gemini 3 Flash Audio, or custom accent-conditioned models).
3. **Avatar Video Generation:**
   - Lip-synced animated avatar of Riccardo (using OmniHuman, SadTalker, LivePortrait, or Veo / Gemini video generation).
   - Picture-in-picture (PiP) composition: animated avatar in corner or beside high-res slide graphics.
4. **Video Assembly & Export:**
   - Stitch per-slide segments with synchronized slide transitions into a final MP4 video.

## 🚀 Milestones
- **M1 (PoC Script & TTS):** Generate a 1-slide audio sample using an Italian-English accented TTS voice reading a technical datacenter/SRE slide.
- **M2 (Video Avatar Pipeline):** Drive a Riccardo avatar image/video with the generated audio.
- **M3 (Deck Pipeline Integration):** CLI tool `gorlami render --deck slides.json --output talk.mp4`.
