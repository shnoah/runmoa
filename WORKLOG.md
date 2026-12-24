## 2026-12-24 RNL 1.3.5 (49) 한영 약관·방침과 FAQ [Codex]

- 기록 제보 항목 축소와 Garmin 중단·재개를 12월 24일 반영. 180일 보관은 12월 29일 0시(KST) 이후 동의 후 최초 수신분에만 적용.

## 2026-11-18 Garmin 개인정보 안내 경로 수정 [Codex]

- 작성: Codex
- 한영 개인정보처리방침의 Garmin 연결 해제 안내를 앱·기기 연결 / Apps & Devices 경로로 수정. 언어별 2곳, 로컬 RunOnly 방침과 동일함을 확인했다.

# RunMoa public website work log

## 2026-12-23 — Announce the optional 180-day storage change [Claude Code]

- At the user's request, the Korean and English privacy policies and Terms announce a change effective January 22, 2027: Garmin activities the app has not received may be kept up to 180 days for accounts that separately agree in the app, for activities received after agreeing. Otherwise the limit stays at 30 days. Current effective date (December 22, 2026) is unchanged.
- Not included: the draft on narrower run report contents for app 1.3.5. FAQ still states the current 30 days; update it on January 22, 2027.

## 2026-12-06 — Rename the run report menu in the privacy policy [Claude Code]

- At the user's request, the Korean and English privacy policies now name the in-app menu ‘기록 제보’ / “Report Run”, matching the app. No change to data handling; effective date unchanged (December 6, 2026).
- Source: `docs/ko|en/privacy/index.html` in the app repository (byte-identical).

## 2026-12-06 — Publish Terms of Use and the December 6 privacy revision [Claude Code]

- At the user's request, published the Korean and English Terms of Use (new `ko|en/terms/`, effective December 6, 2026) and the privacy policies effective December 6, 2026 for RunMoa 1.3.3. The privacy policy adds run problem reports and in-app Contact Us (what is sent, deleted after 30 days) and links to the Terms in the footer. The RunMoa app now opens these web pages instead of in-app copies.
- Source: `docs/ko|en/terms|privacy/index.html` in the app repository (byte-identical). Sitemap lists the terms pages.
- Not changed: root `privacy.md` and `privacy/index.html`.

## 2026-11-24 — Publish the November 24 privacy revision [Claude Code]

- At the user's request, published the Korean and English privacy policies effective November 24, 2026 for RunMoa 1.3.2: deleting Garmin records also removes them, with their notes and shoe assignments, from the iCloud personal backup at the next iCloud backup, after an in-app confirmation; the Overview now lists Flyover with Run Detail and Sticker Editing as screens that show AdMob banners. A revision line was added; section anchors and links are unchanged.
- Source: `docs/ko|en/privacy/index.html` in the app repository (byte-identical).
- Not changed: root `privacy.md` still carries the October 29 text.

## 2026-11-08 — Publish the Garmin-era privacy policy (Claude Code)

- At the user's request, replaced the Korean and English privacy policies with the November 8, 2026 revision for RunMoa 1.3.0: the Direct Garmin integration is described as offered (no longer "in development"), with current categories, purposes, retention, operational diagnostics, international processing, consent and safeguards.
- Added that user-initiated iCloud personal backups (CloudKit private database) and backup files include runs received from Garmin, and that earlier Garmin runs can be restored only from such a backup. Corrected the in-app menu path to More > Data Management > Import Runs > Garmin.
- Source: `docs/GARMIN_PRIVACY_POLICY_KO.md` / `_EN.md` in the app repository. Existing section anchors (`garmin-0`…`garmin-6`, `providers`) and outbound links are kept; a new `garmin-diagnostics` section was added. Header, navigation, styles and footer structure are unchanged; footer dates updated.
- Validation: HTML tag balance, no draft or internal notes, no horizontal overflow at 390px, Korean and English pages rendered locally.

## 2026-10-23 — Introduction copy refresh

- Updated Korean, English, and the root English fallback introduction to describe Apple Health run review, monthly/weekly goals, shoe mileage, stickers, photo compositions, and Flyover route videos.
- Updated the supported-workout FAQ to cover Apple Health records from Apple Watch, iPhone, Garmin, COROS, and other apps, with availability depending on the saved data.
- Updated page titles, search/social descriptions, application descriptions, and footer dates together.
- Preserved HTML structure, styles, scripts, screenshots, navigation, and download destinations.
- Validation: parsed all three pages and their JSON-LD; confirmed identical tag/attribute structure except description metadata; checked five feature items, four FAQs, unchanged links/assets, and matching English fallback content. No browser visual validation was performed.
- This is a website copy change, not confirmation of an App Store or TestFlight release.

## 2026-10-23 — Match the app's visual style

- Replaced broad mint emphasis with white headings and primary actions, muted supporting text, and restrained blue accents drawn from PNR2026.water.
- Matched PNR2026.canvas/canvasLift, translucent surfaces, fine borders, and 20px card corners; retained the page sections and content, existing images, links, and language routing.
- Versioned the shared stylesheet reference on all pages for consistent styling and cache refresh.
- Replaced the old promotional screenshot with the app's existing Korean Home onboarding asset, removing the large green framing without generating new App Store screenshots.
- Validation: Chrome at 320/390/1280px in Korean and English (six cases), with no horizontal overflow, broken images, or page errors; five feature items and FAQ interaction confirmed. Inspected the captured Korean mobile page. HTML changes outside the landing-page copy are stylesheet cache-version changes only.

## 2026-10-23 — Use factual product copy and narrow support wording

- Replaced emotional headlines and section introductions with direct descriptions of the iPhone app and its record, chart, goal, shoe, sticker, photo, and Flyover features in Korean, English, and the root fallback.
- Added the Korean product name to the Korean page title and introduction heading and aligned search/social descriptions with the functional copy.
- Removed named third-party device support claims from the introduction FAQ. The FAQ now describes running workouts saved to Apple Health, read permission, and data-dependent detail availability.
- Historical work-log entries are retained. Styling, sections, navigation, and app behavior are unchanged.
- Validation: all three pages retained their HTML structure, links, and JSON-LD; English fallback copy matches the English page; removed support names and emotional phrases are absent. Chrome checks at Korean/English 320/390/1280px passed without horizontal overflow, broken images, or page errors, and FAQ interaction worked; narrow mobile captures were inspected.

## 2026-10-23 — Use the exact product name runmoa

- At the user's request, the introduction uses the exact lowercase Latin name `runmoa` in both languages to distinguish the app from a separate Korean-named product.
- Replaced the Korean transliteration and mixed-case name in landing headings, navigation, footer, search/social metadata, image/accessibility labels, and application JSON-LD. Historical work-log entries remain intact.
- Validation: all three introduction pages use `runmoa`; no Korean transliteration or mixed-case product name remains in those files. Structure, links, styling, and app behavior are preserved.

## 2026-10-23 — Clarify product features and pre-install questions

- Preserved the introduction page's sections and direct product tone. Expanded the feature grid from five to six concise cards so photo sharing and 3D route videos have distinct descriptions while retaining records, goals, readiness, and shoe mileage.
- Used feature-specific Korean/English wording, including running stats on photos and running shoe mileage, without adding blog articles or unsupported device claims.
- Added two FAQs covering sample runs before Health permission and the route-data requirement for Flyover.
- Set the six-card grid to three desktop columns, two tablet columns, and one mobile column, and refreshed shared stylesheet cache references.
- Validation: Korean/English Chrome at 320/390/1280px passed (six cases), with six feature cards, no horizontal overflow, no broken images or page errors, and working FAQ expansion. Inspected Korean desktop and English narrow-mobile captures. Verified six FAQs per page, preserved links/headings/JSON-LD, matching English fallback content, exact runmoa naming, and absence of unsupported third-party device claims.
- Visual review found the Korean desktop hero's automatic image column could compress the text to near zero despite no document overflow. Set an explicit responsive image-column limit and let the English text-only hero span its grid. Rechecked all six cases with a minimum text-column-width assertion; Korean desktop text is about 738px wide and mobile text is 292/362px. Final desktop capture was inspected.

## 2026-10-25 — Separate the hero name and supporting headline

- At the user's request, the hero uses `Runmoa` while keeping its existing responsive font size. Korean supporting lines read `더 편하고 쉬운` and `iPhone 러닝 기록 앱` in smaller text.
- Applied the same hierarchy to English and the root fallback with `Simpler, easier` and `Running records for iPhone`.
- Preserved the descriptive search titles and metadata, existing sections, and product behavior. Other product-name references keep the existing `runmoa` spelling; this case change is scoped to the hero.
- Updated introduction footer dates and refreshed shared stylesheet cache references.
- Validation: Korean/English Chrome at 320/390/1280px passed. The app name retains 42.4/46.8/76.8px at those widths, while the supporting text is 20/20/32px and stays on exactly two lines. No horizontal overflow; six features and FAQs and one h1 remain. Inspected Korean mobile/desktop captures; search metadata is unchanged except the stylesheet cache version.

## 2026-10-25 — Put feature numbers and titles on the same row

- Placed each numbered badge beside its feature title with a 10px gap; descriptions remain below across the card width.
- Applied the shared layout to Korean, English, and the root fallback while preserving copy, title sizes, hero styling, and card order. Removed the badge's previous 24px bottom margin and refreshed stylesheet cache references.
- Validation: all six cards in Korean/English at 320/390/1280px show single-line titles beside the badge, vertically centered with a 10px gap; descriptions sit below, and there is no horizontal overflow. Inspected the Korean mobile capture. HTML copy and structure are byte-identical except for stylesheet cache references.

## 2026-10-25 — Remove notices menus and content

- Removed Korean and English notice pages and the root language-routing notice page, including their old release announcements.
- Removed notice links from introduction footers, support pages, privacy-page footers, and the 404 page; removed notice URLs from the sitemap.
- Old notice routes now resolve as missing pages rather than displaying announcements or redirecting into the deleted section. Historical work-log entries are retained; privacy policy text and app behavior are unchanged.
- Validation: no notice menu/content references remain in served HTML; all 67 remaining local links resolve to existing files/pages; sitemap XML contains six remaining URLs. Local HTTP checks confirm all three notice routes return 404 and the six Korean/English home/support/privacy routes return 200. Privacy documents differ only by removed navigation links. Diff checks passed; no new browser visual validation was needed for this removal.


## 2026-10-29 Garmin registration assets and privacy policy

- Published the existing RunMoa logo as a 300×300 PNG at assets/runmoa-300.png for Garmin app registration.
- Updated Korean and English policies with confirmed individual operator/privacy officer Seungho Noah and public contact details, optional iCloud backup, the selected Garmin delivery/retention/deletion plan, separate sensitive-data consent, provider disclosures, and current Cloud logging settings. Garmin integration remains in development and ingestion is disabled.
- Preserved the website header, navigation and stylesheet. Updated privacy language entry and Markdown policy entry. No other home-page content changed.
- Changes were explicitly requested by the operator. The policy does not claim that unimplemented Garmin controls are already operating or that all processing takes place in Korea.
