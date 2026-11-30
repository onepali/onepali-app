# Related repository: story-media-pipeline

Reviewed: 2026-11-27, read only. Location: `../story-media-pipeline` (local private Git repo, 2 commits).
Why it matters: the plan's §5 says to inspect existing O Nepali repositories before creating new ones. The plan did not mention this one. It is the production source for story video, audio and artwork.

## What it is

- **Purpose:** story planning and video production for the YouTube channel (@ONepaliFun) and the app ("Level 1, 2, 3, roughly ages 3–4, 5–6, and 7–8": `AGENTS.md` §2).
- **Workflow:**
  1. a story script;
  2. narration and dialogue generated with ElevenLabs text-to-speech;
  3. AI-generated reference images in a consistent stylised 3D look;
  4. animated video clips;
  5. subtitled MP4 files.
- **Contents:**
  - `stories/<story>/`: script, context, plan, reviews, `work/` iterations, and `output/` holding versioned MP4 files and Nepali `.ne.srt` subtitles (for example `Dashain_part1_v8_intro-outro_subtitled.mp4`);
  - `characters/` (Maya and Milan), shared `locations/`;
  - `brand/`: palette, fonts, logo, style reference frames.
- **Size:** 3 stories so far (dashain, rakhi, a-monkey-finds-a-phone), about 1.1 GB on disk.

## Findings relevant to the plan

| # | Finding | Evidence | What it means for the plan |
|---|---|---|---|
| P1 | **Generated media is not backed up.** Generated images, audio and video are excluded from Git: "Git alone does not back up those assets." | `README.md`, "Media storage" | The content pipeline needs a managed, versioned **asset store** (object storage) from day one. Production masters go to it, and the app's CDN releases publish from it. Today one lost laptop loses the masters |
| P2 | **This repository is where self-hosted story and song video comes from.** Subtitled MP4 files are produced here and currently go to YouTube | `stories/dashain/output/*.mp4`, `*.ne.srt` | It answers the YouTube risk for Kids Category (REVIEW A5): encode the same outputs as adaptive-bitrate video (HLS) for the CDN. The existing `.srt` subtitles become WebVTT captions in the app, which also helps accessibility and children learning to read |
| P3 | **Design tokens exist in two copies.** `brand/palette.json` says `"_source": "onepali-app/lib/src/core/constants/app_colors.dart"`. Fonts are also copied | `brand/palette.json`, `brand/fonts/` | The plan's design-system section needs **one token source** that both the app and video production use. Today the app is the de facto source and the copy can drift |
| P4 | **Media versions live in file names** (`v3` … `v8`), and some scripts contain machine-specific paths | `output/` names; `README.md` | The publish step must assign **stable asset IDs and immutable revisions** (plan §3.7, §5.8) at the hand-off. App content must never refer to file names |
| P5 | **AI-generated voice and images** (ElevenLabs text-to-speech, image generation) | `AGENTS.md` §3; `tts_audio_report.csv` | Asset metadata must record **provenance and licence**: generator, terms of use, voice rights, and human review. The plan mentions provenance generally (§3.11.5); make it a required field. Check the platforms' disclosure rules for synthetic media (*to verify*) |
| P6 | **Levels 1–3 map to rough age bands** | `AGENTS.md` §2 | This matches the plan's "level, not age" rule and the website's "tailored to their age". Add `level` as content metadata in the schema |
| P7 | **Shared characters and locations** (Maya and Milan, family home) | `characters/`, `locations/` | Supports the plan's reusable character and feedback system (§5.12). Give each character and pose a stable asset ID (the plan's own example is `character.maya.happy`) |
| P8 | **Production throughput limits content growth.** One story part has more than 15 dated `work/` iteration folders | `stories/dashain/work/` | Reaching 100–1,000 items depends on how fast *production* is (story video, narration, art), not only on app authoring tools. The plan's content pipeline should start at production masters, not at Firestore |

## Conclusion for the review

The plan's content pipeline (§5.7) begins at "existing authoring source (Apps Script)" and ends at the CDN. In reality there are **two content sources**:
1. **structured activity content**: lessons and quizzes, today written to Firestore by Apps Script;
2. **produced media**: story and song video, narration, artwork and subtitles from this repository.

Both should publish into **one versioned asset store and release process**, with stable IDs, provenance and per-market variants (for example smaller video renditions for Nepal and India).

## Owner direction: the app and YouTube feed each other (2026-11-27)

This repository is the YouTube production pipeline today. Over time **the app will feed YouTube and YouTube will feed the app.** Content should be produced once and published to both channels. What this means for the architecture:

- **One canonical content library.** Stories, songs, characters, narration, artwork and subtitles are stored once, as source assets with stable IDs, revisions, provenance and rights, in the shared asset store. Neither the app's CDN nor YouTube is the master copy.
- **Each channel gets its own output from the same source:**
  - *App:* adaptive-bitrate (HLS) video, compressed audio, WebP/AVIF images and WebVTT captions, in small renditions for low-end phones.
  - *YouTube:* high-quality upload masters with intro and outro, subtitles, and metadata (title, description, Made-for-Kids flag).
- **App → YouTube:** app content such as lesson songs, story narration and character animations can be rendered or exported into YouTube videos. Activity schemas and assets should therefore keep their source quality, not only app-sized versions.
- **YouTube → app:** produced stories and songs are published into the app's catalogue as self-hosted video. This removes the YouTube embed from the children's area (REVIEW A5).
- **Cross-references:** a catalogue item can record its YouTube video ID as metadata, for analytics and for parent-facing links. Links from the app to YouTube must sit behind the parental gate (Apple 1.3). Videos marked Made-for-Kids have restricted cards, end screens and comments, so YouTube → app promotion should go through parent-facing surfaces such as the website and video descriptions *(to verify against current YouTube policy)*.
- **Shared brand system:** one source of design tokens, fonts and character designs, used by both the app's design system and video production (P3, P7).
- **Production metadata reused by both channels:** level (P6), cultural topics, locale coverage and narration language. The app's catalogue and YouTube playlists can then be generated from the same data.

### The two channels have different engagement goals (owner, 2026-11-27)

The app and YouTube share **source assets and a story world**, not identical content. Each channel needs its own edit.

| | YouTube | App |
|---|---|---|
| Role | Reach and discovery; brand; family audience including adults; bedtime audio for parents | Active learning and connection; repeat play; progress the parent can see |
| Mode | Watched passively, start to finish | Interactive: tap, answer, trace, sing along, replay |
| Format | Longer or serialised episodes, with a hook, intro and outro | Short segments with chapters and pause points; activities attached to the story |
| Success signal | Views, watch time, subscribers (platform metrics) | Revisits, completion, learning evidence, family use. The plan deliberately does **not** optimise for screen time (§1.6, §4.16) |
| Constraints | Made-for-Kids rules, ads set by YouTube | Kids Category: no ads, no third-party tracking, works offline, parental controls |

What this means for the content model:

- **Separate the work from its editions.** A *work* (for example the Dashain story) owns the canonical script, characters, narration, artwork and subtitles. *Editions* are channel-specific cuts:
  - a YouTube episode;
  - an app story player version with chapters;
  - an audio-only bedtime version;
  - app activities built from the work's assets (vocabulary from the story, a song sing-along).

  Each edition has its own ID, revision, length and channel metadata, and refers back to the work and shared assets.
- **App editions can carry interaction data that video files cannot:**
  - chapter and pause points;
  - word-level subtitle timing for read-along highlighting;
  - tappable vocabulary;
  - questions after a scene.

  Add these as typed fields in the story schema, not baked into the video.
- **Keep metrics separate.** YouTube metrics stay in YouTube Studio. App metrics follow the plan's minimal, purpose-bound rules, and the app must not import engagement-maximising patterns such as autoplaying the next video or endless feeds. Any cross-channel reporting uses aggregate counts per work, never child-level data.
- **Production can be shared, editing must not be:** the same master assets and narration, edited per channel by a person rather than auto-converted.

**Recommended home:** the content and publishing workspace the plan proposes (`onepali-content`, §5.1) should cover both the activity content and this media pipeline's outputs. That can mean absorbing this repository, or defining a publish contract this repository feeds. Generated production intermediates (`work/`) stay outside the release process; only approved masters are published.
