# MFD Instagram Reels – Marketing System

The content engine for a Mutual Fund Distributor's (MFD's) Instagram Reels. It covers planning, scripting, prompts for Google Flow (Veo) video, captions, SEBI/AMFI compliance checks, approvals and decision rules.

## Workflow (every reel)

1. **Trend scan**: pick a topic that's trending in Indian personal finance (see `strategy/`).
2. **Script**: write the hook, beats and CTA in plain language.
3. **Compliance gate**: check the script against `compliance/sebi-amfi-checklist.md`. If any item fails, rework the script.
4. **Production pack**: write the Google Flow prompts (one 8s clip per scene, 9:16), text overlays, voiceover, caption and hashtags.
5. **Approval**: reels 1–5 need the owner's approval. Log each decision in `approvals/approval-log.md`.
6. **Learn**: after reel 5, `approvals/decision-rules.md` is updated from the owner's choices. From reel 6, reels go out under those rules without per-reel approval. The compliance gate stays mandatory.
7. **Publish and review**: post the reel, then log its 48h and 7-day metrics so the rules improve.

## Folders

| Path | What's inside |
|---|---|
| `brand/brand-profile.md` | Name, ARN, tone, colours, the character for Flow. **Fill the blanks first.** |
| `compliance/sebi-amfi-checklist.md` | Mandatory pre-publish checklist and disclaimer text |
| `strategy/content-strategy.md` | Content pillars, trend sources, posting cadence, 30-day calendar |
| `reels/reel-0X-*.md` | One complete production pack per reel |
| `approvals/approval-log.md` | Approve, reject or edit decisions with reasons |
| `approvals/decision-rules.md` | The rules learned from the owner's choices, used from reel 6 onward |

## Using Google Flow

Flow (labs.google/flow) has no public API, so the prompts here are ready to paste:
- Create a project and set the aspect ratio to **9:16 (portrait)** with **Veo 3.1**.
- Add the brand character as an **Ingredient** (see brand profile) so every clip keeps the same look.
- Generate each scene prompt as its own clip and join them in **Scene Builder**.
- Export, add the voiceover, captions and the **disclaimer end-card** in CapCut or Instagram's editor.
