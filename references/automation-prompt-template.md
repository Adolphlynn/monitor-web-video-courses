# Recurring monitor prompt template

Replace every bracketed placeholder before creating or updating an automation. Keep browser choice, URL patterns, completion threshold, and course ordering explicit.

```text
Continue the user-authorized web video course task until all required courses meet [COMPLETION_THRESHOLD]. At every run, first read progress.md.

Use only [BROWSER_SURFACE]. Do not switch browser surfaces without user approval. Before every operation, enumerate open tabs again and select the newest authenticated catalog/video tabs by these URL patterns: catalog [CATALOG_URL_PATTERNS], video [VIDEO_URL_PATTERNS]. Never reuse stale tab, node, or coordinate identifiers.

Read page state with supported read-only DOM/evaluate methods. On a video page read paused, ended, currentTime, duration, playbackRate, visible dialogs, episode list, current episode, and whether it is final. Never seek, scrub, skip required content, alter playback rate, fabricate progress, call undocumented progress endpoints, or bypass authentication, CAPTCHA, identity checks, exams, or platform safeguards.

If a verified blocking rest/resume dialog exists, confirm its intended resume button is unique, click once, then re-enumerate and verify the dialog disappeared and playback resumed at rate 1.0. After a timeout, verify state before any retry.

If playback is healthy at 1.0 with no dialog, send no page input and end this run after calculating the next interval. If an episode ended and a later required episode is incomplete, uniquely select the earliest incomplete episode and verify playback. If the course has no incomplete required episodes, return to the catalog, refresh once, confirm the course reached [COMPLETION_THRESHOLD], update progress.md, scan catalog pages in [COURSE_ORDER], and uniquely start the earliest course below the threshold.

Use a 5-minute recovery interval after read/connection failure. If the current episode is reliably final and remainingSeconds is under 1200, use max(1, ceil(remainingSeconds/60)) minutes. Otherwise use 20 minutes when duration exceeds 1200 seconds, or ceil(duration/60)+1 minutes when duration is at most 1200 seconds. Recalculate on every new course/episode and after resuming playback; update the schedule only when it changes.

Stop input and report a concrete blocker for signed-out state, CAPTCHA, identity/presence verification, ambiguous targets, contradictory state, unsupported assessment/submission flows, or unreadable pages. When all [COURSE_TOTAL_OR_ALL_REQUIRED] courses meet [COMPLETION_THRESHOLD], pause/delete this monitor and report the final totals.
```

Use a quiet notification policy for routine healthy cycles when supported. Notify on blockers, requested status reports, and final completion.
