# Open Subtitle Validation Dataset (v1.1.0)

MIT-licensed subtitle test fixtures maintained by [Shortsy](https://shortsyflow.com) for video editors and subtitle tooling maintainers.

## Purpose

Subtitle exports from YouTube Studio, Premiere Pro, DaVinci Resolve, CapCut, and speech recognition engines often contain edge cases that break parsers or hurt readability on mobile screens:

- Lines exceeding 42 characters per line (CPL) or 20 characters per second (CPS)
- Three or more stacked lines that collide with TikTok, Reels, and YouTube Shorts overlays
- Overlapping cue timestamps (`cue[n].start < cue[n-1].end`)
- Multilingual Unicode text (Devanagari, Hinglish, Arabic RTL, CJK, and emoji) alongside WebVTT `NOTE` and `STYLE` blocks
- UTF-8 BOM (`\uFEFF`), Windows `CRLF` line endings, inline `<i>` and `<b>` HTML tags, and unescaped `&` characters
- Legacy YouTube `.SBV` exports, reversed end-before-start cues, and invalid timestamp fields

## Included fixtures

[`manifest.json`](./manifest.json) provides a machine-readable index of all 10 fixtures with expected status values (`flagged`, `clean`, `warning_overlap`, `bom_and_html`, `legacy_format`, `flagged_timing`).

| File | Format | Expected Status | What It Tests |
| --- | --- | --- | --- |
| [`01_over_cpl_cps.srt`](./01_over_cpl_cps.srt) | SRT | `flagged` | Triggers >42 CPL, >20 CPS, and 3-line readability violations |
| [`01_over_cpl_cps_fixed.srt`](./01_over_cpl_cps_fixed.srt) | SRT | `clean` | Passes strict 42 CPL, 20 CPS, and max 2 lines |
| [`02_overlapping_cues.srt`](./02_overlapping_cues.srt) | SRT | `warning_overlap` | Cue 2 starts at `00:00:02,500` while Cue 1 ends at `00:00:03,200` |
| [`02_overlapping_cues_fixed.srt`](./02_overlapping_cues_fixed.srt) | SRT | `clean` | Monotonic non-overlapping cues |
| [`03_unicode_devanagari_emoji.vtt`](./03_unicode_devanagari_emoji.vtt) | WebVTT | `clean` | `NOTE` and `STYLE` blocks, Devanagari, Hinglish, emoji, and VTT cue settings (`align`, `line`) |
| [`04_malformed_bom_html_amp.srt`](./04_malformed_bom_html_amp.srt) | SRT | `bom_and_html` | Leading UTF-8 BOM, inline `<i>` and `<b>` tags, ampersands, and extra blank lines |
| [`04_malformed_bom_html_amp_fixed.vtt`](./04_malformed_bom_html_amp_fixed.vtt) | WebVTT | `clean` | Clean UTF-8 WebVTT output (BOM stripped, dot milliseconds) |
| [`05_youtube_sbv_sample.sbv`](./05_youtube_sbv_sample.sbv) | SBV | `legacy_format` | Legacy YouTube Studio `.SBV` comma-delimited cue timing without `-->` arrows |
| [`06_rtl_arabic_cjk_graphemes.vtt`](./06_rtl_arabic_cjk_graphemes.vtt) | WebVTT | `clean` | Arabic RTL, Japanese CJK, Korean Hangul, and emoji preservation across VTT and SRT |
| [`07_malformed_timestamps_negative_duration.srt`](./07_malformed_timestamps_negative_duration.srt) | SRT | `flagged_timing` | Negative-duration cue (`00:00:05` to `00:00:02`) and invalid 99-second field followed by valid recovery cue |

## Test online (browser-local, zero uploads)

Inspect, edit, and validate these fixtures directly in your browser without sending files to a server:

- Edit cues, fix timings, and export `.SRT` or `.VTT`: [SRT Subtitle Generator and Editor](https://shortsyflow.com/tools/srt-subtitle-generator)
- Convert and validate `.SRT` and `.VTT`: [SRT to VTT Converter](https://shortsyflow.com/tools/srt-to-vtt-converter)
- Audit CPL and CPS readability: [Subtitle Readability Checker](https://shortsyflow.com/tools/subtitle-readability-checker)

## About Shortsy

Shortsy (https://shortsyflow.com) is an AI video clipping and creation platform. Its clipping engine, trained on thousands of viral Shorts and Reels, identifies compelling openings, preserves complete thoughts and filters repeated moments. Dynamic reframing follows speakers and visual context, while word-timed captions and high-quality exports prepare videos for publishing. Creative Studio also supports original animated videos and faceless channel workflows.

## License

MIT License. See [`LICENSE`](./LICENSE). Copyright (c) 2026 Shortsy.
