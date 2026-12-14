# Changelog

All notable changes to this project will be documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.2.7] — 2026-12-14

### Changed
- **Pilot pages use Phosphor icons instead of emojis and text symbols.** Tabs, the built-in guide, empty states, status tags and the request form showed emojis (📖, 📊, ⏳ …) and characters like ≡ or ✦, which render differently on every system and clash with most themes. They are now Phosphor icons, which the module already loaded. The request form now loads the icon font as well. No change to data or behaviour.

---

## [1.2.6] — 2026-12-13

### Fixed
- **Pilot pages show landing rates as whole numbers.** Rates were printed raw from the PIREP (e.g. `-252.98 ft/min`), which reads oddly and uses a decimal point in every language. The pilot overview, the implausible list, the request history and the request form now show `-253 ft/min`. Stored values are unchanged.

---

## [1.2.5] — 2026-10-26

### Changed
- **Guide: evidence advice** (`guide_submit_tip`, `guide_faq_a2`) in all 9 languages — the best evidence is now the AeroACARS flight log or the flight on the live map. A screenshot of the cockpit VSI or a replay tool is no longer recommended: since AeroACARS 1.6.3 the instrument deliberately lags the real sink rate and is not proof. The form is meant for genuine failures (0 ft/min, connection lost before touchdown, missing recording). es, fr, it, ja, pt-br, pt-pt and tr now have real translations for both keys instead of the English fallback.

---

## [1.2.4] — 2026-10-26

### Fixed
- **HTTP 500 on double submit** — submitting the correction form twice (e.g. a second tap on iPad while the admin e-mails were still being sent) inserted a second pending row and failed on the unique index `(pirep_id, status)`. `store()` now redirects to the overview with a notice if a pending request already exists; two truly simultaneous requests are caught as well.
- **Submit button** is disabled after the first click and re-enabled when the browser restores the page via "Back".
- **Approved PIREPs** can no longer be re-requested via a hand-typed URL (same rule as the overview already applied); approving such a request would have hit the same unique index.

---

## [1.2.3] — 2025-03-10

### Added
- **Glass/Solid Mode** — new admin setting under Appearance tab
  - **Glass Mode** (default): transparent cards with backdrop blur, theme background shows through
  - **Solid Mode**: opaque cards with customizable colors, ideal for themes with background images
  - 12 color pickers for Solid Mode (6 dark + 6 light): Card, Border, Surface, Selected Row, KPI boxes, Accent
  - CSS architecture refactored: `.lrc-glass` / `.lrc-solid` wrapper classes control all styling
- **Reset to Defaults** button in admin Appearance tab — resets to Glass mode + all default colors
- **Full i18n support for Guide** — all 108 text strings now use Laravel translation system
  - Translation namespace: `lrc::lrc.guide_*`
  - German (de) and English (en) 100% translated
  - 7 additional languages prepared with English fallback: es, fr, it, ja, pt-br, pt-pt, tr
- **TRANSLATION_GUIDE.md** — documentation for VA admins on how to add/edit translations

### Changed
- **Footer** always renders in Glass mode (transparent) regardless of Solid/Glass setting
- **Footer** moved outside `.lrc-wrap` container — no longer affected by mode switching
- **Footer** removed from admin pages (index, show, implausible) — only visible on pilot-facing pages
- **Admin action buttons** improved click targets with proper padding and inline-block display
- **Guide** unified into single Blade template using `__('lrc::lrc.key')` — removed duplicate EN/DE/FR hardcoded blocks
- **Translation namespace** simplified from `landingratecorecorrection` to `lrc` for cleaner syntax

### Fixed
- **Admin color pickers** not saving — form field names had incorrect prefix (`solid_solid_card` instead of `solid_card`)
- **Guide panel** not receiving Solid mode background — was outside `.lrc-wrap` container
- **Translation keys** showing as raw strings (`lrc::lrc.guide_title`) — ServiceProvider namespace mismatch fixed
- **RedirectResponse type error** on Reset to Defaults — missing `use` import in AdminController

### Technical
- Pilot index.blade.php reduced from 1616 to 1143 lines (removed duplicate language blocks)
- CSS variables for Glass mode defined without PHP conditionals
- User-defined Solid colors injected via `@if(!$isGlass)` conditional style block
- Guide wrapper `.lrc-guide-box` connects visually to tabs in Solid mode (border-radius: 0 0 14px 14px)

---

## [1.1.3] — 2025-03-07

### Fixed
- **CSS transparency bug** — structural background variables were `rgba` (3–90% opacity), causing cards, tables and navigation to be see-through when the phpVMS theme uses a background image or colored backdrop
  - `--ap-surface`, `--ap-border`, `--ap-border2`, `--ap-card-bg` now use solid hex colors in both dark and light mode
  - `backdrop-filter: blur()` removed — not needed and unreliable across browsers
  - Decorative `rgba` values (badges, hover effects, focus rings, status indicators) unchanged — these sit on now-solid backgrounds
  - Affects: `pilot/index.blade.php`, `pilot/create.blade.php`

| Variable | Dark (before) | Dark (after) | Light (before) | Light (after) |
|---|---|---|---|---|
| `--ap-surface` | `rgba(255,255,255,0.04)` | `#1a1f2e` | `rgba(255,255,255,0.9)` | `#ffffff` |
| `--ap-card-bg` | `rgba(255,255,255,0.03)` | `#171c28` | `rgba(255,255,255,0.8)` | `#f8fafc` |
| `--ap-border` | `rgba(255,255,255,0.08)` | `#2a3040` | `rgba(0,0,0,0.1)` | `#e2e8f0` |

---

## [1.1.2] — 2025-03-07

### Added
- **Page footer** — all 5 views (pilot dashboard, create form, admin panel, implausible list, review page) now show the SkyOps-style attribution footer:
  - Matches the SkyOps design exactly: 50% opacity, 85% on hover, pulsing heart
  - Link points to the GitHub repository
  - `Landing Rate Corrections — crafted with ♥ in Germany by Thomas Kant`

### Changed
- **LICENSE** replaced — was MIT, now **Modified BSD 3-Clause** with additional restrictions:
  - Redistribution requires written approval of copyright holder
  - Only blade view files may be redistributed by 3rd-party themes
  - Software name and link must remain visible in all page footers
  - Non-compliance results in removal of access to future updates and support
- **README** updated to reflect correct license (Modified BSD 3-Clause) and credits section added

---

## [1.1.1] — 2025-03-06

### Fixed
- `Undefined variable $lang` error on the Guide tab — replaced remaining `$lang` references with `app()->getLocale()` after the v1.2.0 lang file refactor
- `ServiceProvider` did not load translations when the published lang path did not exist — module now always falls back to `Resources/lang/` automatically, no `php artisan vendor:publish` required

### Added
- Language files for 6 additional locales (UI labels fully translated, guide falls back to English):
  - 🇪🇸 Spanish — `lang/es/lrc.php`
  - 🇮🇹 Italian — `lang/it/lrc.php`
  - 🇯🇵 Japanese — `lang/ja/lrc.php`
  - 🇵🇹 Portuguese (European) — `lang/pt-pt/lrc.php`
  - 🇧🇷 Portuguese (Brazilian) — `lang/pt-br/lrc.php`
  - 🇹🇷 Turkish — `lang/tr/lrc.php`
- **Mail Template Editor** — new admin tab ✏️ Mail Templates under Addons → LR Corrections
  - Edit subject and body of all 3 email notifications directly in the admin panel — no file editing required
  - Changes saved to `lrc_mail_settings` database table (migration 000005, runs via `/update`)
  - Available placeholders: `{pilot_name}` `{flight}` `{route}` `{original_rate}` `{requested_rate}` `{reason}` `{admin_note}`
  - Default templates are fully generic — no VA-specific branding

---

## [1.1.0] — 2025-03-06

### Added
- Admin URL in guide displayed as a clickable link
- Sidebar navigation hint in admin guide section: **Addons → LR Corrections**

### Changed
- Guide layout redesigned to match SkyOps style — section titles outside card, content in dark bordered card
- Abuse warning box rewritten to be clear and direct — no specific tool names, focus on the rule: no proof = no request
- Contradicting FAQ entry removed ("I don't remember the exact rate — what do I enter?") as it conflicted with the no-guessing policy
- Guide tab icon changed to 📖 with clean label "Guide" / "Handbuch"
- Admin guide URL changed from static code block to live clickable link
- Database tables renamed to follow community `lrc_` prefix convention:
  - `landing_rate_corrections` → `lrc_corrections`
  - `lrc_notification_recipients` → `lrc_recipients`
- Browser tab title now follows phpVMS language setting (DE: "Landeratenkorrekturen" / EN: "Landing Rate Corrections")

### Fixed
- Status badges (`✓ Genehmigt`, `✗ Abgelehnt`) no longer wrap across two lines (`white-space: nowrap`)
- Guide panel no longer wrapped in `lrc-card` border — removed oversized frame around guide tab
- Admin email notifications no longer cause ~30 second delay on form submit — replaced per-recipient `foreach` loop with single `Notification::send()` call (one SMTP connection for all recipients)

### Security
- `saveRecipients` now validates that submitted user IDs are actually admin users — arbitrary user IDs rejected
- `auditLog` query on pilot dashboard limited to 100 entries — prevents unbounded database reads
- Evidence filenames sanitized before storing (`getClientOriginalName` output stripped of special characters)
- `Content-Disposition` response header sanitized to prevent header injection via filenames
- Approve/reject race condition mitigated with `->fresh()->isPending()` DB-level re-check
- Composite database index added on `(pilot_id, status)` for pilot dashboard queries

---

## [1.0.0] — 2025-03-05

First public release.

### Added

**Pilot Features**
- Pilot dashboard at `/lrc` with four tabs: My Flights, Implausible, My Requests, Guide
- Automatic implausible PIREP detection — flags any PIREP with `0`, a positive value, or shallower than `-20 ft/min`
- Correction request form with reason field (min. 10 chars) and optional evidence file upload (JPG, PNG, GIF, PDF — max 5 MB)
- Request history in "My Requests" tab with full status tracking (Pending / Approved / Rejected)
- "Notify me on decision" opt-in checkbox — pilot receives an email when admin decides
- Re-apply button for rejected requests

**Admin Features**
- Admin panel at `/admin/lrc` with tabs: Pending, Approved, Rejected, All Requests, Audit Log, Recipients
- Pending queue as the default view — new requests appear here immediately
- Approve workflow: optional admin note, PIREP landing rate updated automatically on approval
- Reject workflow: admin note required (min. 3 chars) — pilot is informed of the reason
- Direct Fix at `/admin/lrc/implausible` — correct obvious errors without a pilot request
- Configurable email notification recipients — choose which admins receive new-request alerts
- Full audit log of every decision with timestamp, acting admin, and notes
- Admin sidebar link registered under **Addons → LR Corrections**

**Guide**
- Built-in bilingual guide tab (DE/EN) at `/lrc` for pilots
- Admin-only sections visible exclusively to users with the admin role
- Covers: what the module does, landing rate reference table, how to submit a request, status explanations, FAQ
- Admin section covers: tab navigation, review workflow, Direct Fix, email setup, URL reference

**Email Notifications**
- Admin notification on new pilot request (flight details, original rate, requested rate, reason, direct link to review)
- Pilot notification on admin decision (approved or rejected, with admin note if provided)
- Single SMTP connection for all admin recipients (no per-recipient reconnect)

**Technical**
- Database tables use `lrc_` prefix: `lrc_corrections`, `lrc_recipients`
- Evidence files served via authenticated route `/lrc/evidence/{filename}` — no `storage:link` required
- Full dark/light theme support (AirlinePulse / SPTheme compatible)
- Browser tab title follows phpVMS language setting (DE/EN)
- Installation via `/update` — no SSH or phpMyAdmin required

### Security
- CSRF protection on all forms
- `auth` middleware on all pilot routes, `auth + role:admin` on all admin routes
- Ownership check — pilots can only request corrections for their own PIREPs
- Recipient validation — only confirmed admin user IDs accepted in the recipients list
- Sanitized filenames in storage and HTTP `Content-Disposition` headers
- Race condition protection on approve/reject using DB-level `fresh()` re-check
- Path traversal prevention on evidence file serving

### Performance
- Composite database index on `(pilot_id, status)` for pilot dashboard queries
- Eager loading on all Eloquent relations — no N+1 queries
- Pagination on all admin and pilot tables
- Audit log limited to 100 most recent entries on pilot dashboard
