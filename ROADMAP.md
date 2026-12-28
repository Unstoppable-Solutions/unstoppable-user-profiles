# Unstoppable User Profiles — Development Roadmap

Maintained per the Unstoppable Solutions development standards. Items marked
**Completed** are verified in the current codebase; everything else is a
candidate for a future release. **Proposed** items have not been approved for a
milestone yet — treat them as suggestions open to revision or removal.

**Current released version:** 1.2.0

Source legend: *Previous Discussion* (raised in prior planning), *Code Review*
(found by reviewing the current code), *New Suggestion* (proposed proactively).

---

## Phase 1 — Immediate Priorities

### Repository migration and verification
- **Description:** Full plugin source maintained in `Unstoppable-Solutions/unstoppable-user-profiles` as the source of truth.
- **Priority:** High · **Complexity:** Small · **Milestone:** 1.1.x
- **Status:** Completed · **Source:** Code Review

### WordPress compatibility metadata
- **Description:** `Tested up to` kept current in `readme.txt` (7.2 as of 1.2.0); removed from the PHP header per WordPress.org rules (1.1.4).
- **Priority:** High · **Complexity:** Small · **Milestone:** ongoing
- **Status:** Completed · **Source:** Previous Discussion

### SVN publishing workflow verification
- **Description:** `deploy-to-wporg.yml` confirmed working — 1.1.4 deployed to WordPress.org via the automated workflow.
- **Priority:** High · **Complexity:** Small · **Milestone:** done
- **Status:** Completed · **Source:** Code Review

### WordPress.org listing assets
- **Description:** Produce and commit the directory icon, banner, and screenshots to the SVN `/assets` folder (separate from the git repo). The listing still shows no icon or banner.
- **Benefit:** A complete, professional directory listing; higher install rate.
- **Priority:** High · **Complexity:** Small · **Milestone:** next
- **Status:** Proposed · **Source:** Code Review

### Clean up avatar on user deletion
- **Description:** `delete_user` / `wpmu_delete_user` now remove the user's stored avatar file and meta, so deleting a single user leaves no orphaned file.
- **Priority:** Medium · **Complexity:** Small · **Milestone:** 1.2.0
- **Status:** Completed · **Source:** Code Review

---

## Phase 2 — Short-Term Improvements

### Additional profile fields (phone, social links)
- **Description:** Optional, toggleable phone and social fields (Facebook, X, Instagram, LinkedIn), stored as prefixed user meta with the same sanitize/escape discipline.
- **Priority:** Medium · **Complexity:** Medium · **Milestone:** 1.2.0
- **Status:** Completed · **Source:** Previous Discussion

### Default / fallback avatar setting
- **Description:** Admins upload a default photo, shown for members without one instead of the Gravatar placeholder.
- **Priority:** Low · **Complexity:** Small · **Milestone:** 1.2.0
- **Status:** Completed · **Source:** New Suggestion

### Translation template (.pot) and i18n audit
- **Description:** Ship `languages/unstoppable-user-profiles.pot` with all strings; verify translatability.
- **Priority:** Low · **Complexity:** Small · **Milestone:** 1.2.0
- **Status:** Completed · **Source:** Code Review

### Email-change re-confirmation
- **Description:** When a member changes their email, require confirmation via the new address before it takes effect (WordPress core pending-email pattern).
- **Benefit:** Prevents typos locking members out and reduces account-takeover risk.
- **Priority:** Medium · **Complexity:** Medium · **Milestone:** 1.3.0
- **Status:** Proposed · **Source:** Previous Discussion

### ClubSuite native photo-slot integration
- **Description:** Populate ClubSuite's own profile-photo field (separate from core avatars) so uploads appear in ClubSuite UI that doesn't use `get_avatar()`.
- **Benefit:** Seamless photos for ClubSuite-based directories.
- **Priority:** Medium · **Complexity:** Medium · **Milestone:** 1.3.0
- **Status:** Proposed · **Source:** Previous Discussion

---

## Phase 3 — Mid-Term Development

### Client-side crop / reposition before upload
- **Description:** A simple cropper so members frame their photo before it saves.
- **Priority:** Medium · **Complexity:** Large · **Milestone:** 1.4.0
- **Status:** Proposed · **Source:** New Suggestion

### Gutenberg block
- **Description:** A block equivalent of the `[uupr_profile_form]` shortcode.
- **Priority:** Low · **Complexity:** Medium · **Milestone:** 1.4.0
- **Status:** Proposed · **Source:** New Suggestion

### Explicit BuddyPress / bbPress support
- **Description:** Verified integration and tests for community plugins beyond the core-avatar override.
- **Priority:** Low · **Complexity:** Medium · **Milestone:** 1.4.0
- **Status:** Proposed · **Source:** New Suggestion

### Upload rate limiting
- **Description:** Per-user throttle on uploads to deter abuse.
- **Priority:** Low · **Complexity:** Small · **Milestone:** 1.4.0
- **Status:** Proposed · **Source:** New Suggestion

---

## Phase 4 — Long-Term Development

### Member directory display
- **Description:** A first-party shortcode/block rendering a grid of member cards (photo + chosen fields) — now that phone and social fields exist, there is more to show.
- **Benefit:** Delivers the end goal — the directory — without a separate plugin.
- **Priority:** Medium · **Complexity:** Large · **Milestone:** 2.0.0
- **Status:** Proposed · **Source:** New Suggestion

### Pro tier
- **Description:** Premium add-on (advanced fields, richer moderation, multiple photos/galleries) distributed outside WordPress.org.
- **Priority:** Low · **Complexity:** Large · **Milestone:** 2.0.0+
- **Status:** Proposed · **Source:** New Suggestion

### WebP conversion and responsive sizes
- **Description:** Store an optimized WebP plus sized variants; serve the right size per context.
- **Priority:** Low · **Complexity:** Medium · **Milestone:** 2.0.0
- **Status:** Proposed · **Source:** New Suggestion

---

## Completed (released)

- **1.2.0** — Phone + social fields, default/fallback avatar, avatar cleanup on user deletion, translation .pot, WordPress 7.2 compatibility.
- **1.1.4** — Removed "Tested up to" from the PHP header; restored directory search visibility.
- **1.1.3** — Resolved Plugin Check input-sanitization warnings.
- **1.1.2** — Hid the redundant native "Profile Picture" row and Gravatar link.
- **1.1.1** — Hardened file handling to WordPress upload/filesystem APIs; removed silenced operators.
- **1.1.0** — Added WordPress profile-screen uploader and MemberPress "Profile Photo" account tab.
- **1.0.0** — Initial release: front-end profile editor, secure photo upload, core-avatar override, moderation.
