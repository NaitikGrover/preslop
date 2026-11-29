# Right-to-Left (RTL) Craft

Apply these rules whenever building interfaces in **Arabic, Persian, Urdu, or Hebrew**. These rules override Latin defaults where they differ.

## 1. Document & Logical Layout
- Set `dir="rtl"` and the exact `lang` attribute (e.g., `lang="ar"`, `lang="he"`, `lang="fa"`, `lang="ur"`) on `<html>`.
- **Use CSS Logical Properties exclusively:** `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`, `text-end`, `rounded-s-*`, `rounded-e-*`. Never hardcode `ml-*`, `mr-*`, `left-*`, `right-*`, or `text-left`.
- **Mirror the App Shell:** Sidebar, brand mark, and primary navigation move to the right (`start`); action clusters and user menus move to the left (`end`).
- **Progress & Fill Direction:** Progress bars and horizontal charts fill from right to left.

## 2. Icons & Bidirectional Text
- **Mirror Directional Icons Only:** Flip back/forward arrows, chevrons, and breadcrumbs (`rtl:rotate-180` or mirrored SVG). Do **not** mirror media playback controls (play/pause), checkmarks, clocks, or physical objects.
- **Isolate Mixed Content:** Wrap embedded Latin product names, URLs, code, or signed numbers in `<bdi>` or `<bdi dir="ltr">` (e.g., `<bdi dir="ltr">+12.4%</bdi>`) so punctuation and signs never jump to the wrong side.
- **Consistent Digit System:** Use one digit system across the entire interface (either Western `0–9` or Eastern Arabic `٠–٩` consistently—never mix both).

## 3. Arabic & Hebrew Typography
- **Zero Letter Spacing:** Never apply positive or negative `letter-spacing` (`tracking-*`) to Arabic script—it breaks connected letterforms.
- **Real Weights Only:** Choose a typeface with genuine weights suited to the Creative Brief (e.g., `IBM Plex Sans Arabic`, `Readex Pro`, `Noto Sans Arabic`, `Heebo`, `Rubik`). Avoid synthetic bold/italic.
- **Generous Line Height:** Use `1.6–1.8` line-height for body text and `1.3–1.4` for headings so diacritics and vowel marks never clip.
- **Native Punctuation:** Use Arabic comma (`،`) and question mark (`؟`) in Arabic/Persian/Urdu copy.
