# Site profile template

Create this profile from an authenticated browser session before enabling recurring input. Store site-specific values in the workspace, not in the reusable skill.

```yaml
site_name: ""
browser_surface: "chrome | edge | in-app | other-supported-browser"
catalog:
  url_patterns: []
  authenticated_signals: []
  course_row_selector_or_contract: ""
  course_id_attribute: ""
  progress_attribute_or_text: ""
  pagination_contract: ""
  start_labels: ["开始学习", "继续学习"]
video:
  url_patterns: []
  media_selector: "video"
  episode_list_contract: ""
  current_episode_signal: ""
  episode_progress_signal: ""
  resume_dialog_text: []
  resume_labels: ["继续学习", "继续播放"]
completion_threshold: 100
ordering: "catalog display order"
course_total: null
```

## Discovery procedure

1. Enumerate authenticated tabs and record stable URL substrings, never transient tab ids.
2. Take a fresh DOM snapshot of the catalog. Identify one course row, its stable course identifier, progress signal, and scoped action control.
3. Inspect pagination from visible controls and determine whether it is client-side or server-side. Never assume all rows are present in the current DOM.
4. Open one user-authorized course through its unique catalog control.
5. Inspect the video page read-only. Confirm the media selector, episode structure, active/final episode signals, and standard resume dialog.
6. Verify the platform's authoritative completion signal by finishing or inspecting a course already known to be complete.
7. Save only selectors and labels needed for the workflow. Do not store cookies, tokens, passwords, or personal identifiers.

## Selector rules

- Prefer stable `data-*` attributes, exact `href`/URL fragments, and scoped semantic roles.
- Scope generic actions such as “开始学习” to the unique course row.
- Scope resume actions to the visible blocking dialog.
- Confirm every state-changing locator has count `1` immediately before clicking.
- Rebuild locators after navigation, refresh, dialog changes, or timeouts.

## On site changes

Disable input, reread the live DOM, update this profile, and perform one verified dry run. Do not retain selectors that no longer match visible state.
