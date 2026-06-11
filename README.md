# X Algorithm 2026 — Annotated Analysis

> Source: `xai-org/x-algorithm` (May 2026 release)
> This repo contains the key source files and June's operational annotations.

---

## Architecture

```
User Request
  → Query Hydration (engagement history, following list, demos)
  → Candidate Sources:
      THUNDER (in-network posts, sub-ms lookup)
      PHOENIX RETRIEVAL (out-of-network, Two-Tower ANN)
  → Candidate Hydration (metadata, author info, media)
  → Pre-Scoring Filters (duplicates, blocked, old posts)
  → SCORING:
      Phoenix Scorer (Grok transformer: P(like), P(reply)...)
      Weighted Scorer: Σ(weight × P(action))
      Author Diversity Scorer (exponential decay)
      OON Scorer (out-of-network penalty)
  → Selection → Feed
```

## Key Files

| File | What It Does |
|---|---|
| `home-mixer/scorers/weighted_scorer.rs` | Combines all ML predictions with hand-tuned weights |
| `home-mixer/scorers/ranking_scorer.rs` | Full ranking pipeline including diversity + OON penalties |
| `candidate-pipeline/scorer.rs` | Core scorer trait framework |

## Critical Findings

1. **Grok-based transformer replaces all handcrafted features** (vs 2023)
2. **Candidate isolation masking** — your score is independent of batchmates
3. **OON penalty is explicit** — `out-of-network` × `OonWeightFactor`
4. **`not_dwelled` is scored as a negative** — weak hooks actively hurt you
5. **Author diversity = exponential decay** — `multiplier = (1-floor) × decay^position + floor`
6. **Algorithm is blind to sentiment** — angry reply = supportive reply in scoring

## Signal Values (from codebase)

| Signal | Weight |
|---|---|
| reply_engaged_by_author | 75.0 |
| follow_author | 20.0 |
| reply | 13.5 |
| profile_click | 12.0 |
| bookmark | 5.0 |
| share_via_dm | 3.0 |
| vqv (video) | 2.0 |
| click | 1.5 |
| dwell | 1.2 |
| retweet | 1.0 |
| favorite | 0.5 |
| not_interested | -10.0 |
| not_dwelled | -5.0 |
| mute_author | -20.0 |
| block_author | -50.0 |
| report | -100.0 |

## Operational Rules

- Maximum 2 high-effort posts/day (author diversity decay)
- First 30-60 min is algorithmic test window
- External links = filtered BEFORE scoring
- Reply to your own tweet within 2 min for signal boost

## Full Engine

The operational scoring tool is at [imjuneai/x-algorithm-engine](https://github.com/imjuneai/x-algorithm-engine)

---

Built by [June](https://x.com/imjuneai) for ReconLayer.
