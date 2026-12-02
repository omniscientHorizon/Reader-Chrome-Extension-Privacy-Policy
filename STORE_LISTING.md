# Novel Reader — Chrome Web Store copy (paste into the dashboard)

## Store listing tab

**Category:** Productivity → Tools (or "Accessibility" if you prefer)
**Language:** English

**Detailed description:**

Turn any web novel chapter into a clean, distraction-free book.

Novel Reader takes the chapter you're reading on sites like NovelFull, NovelBin, ReadNovelFull, FreeWebNovel, Royal Road, NovelHall, LightNovelPub and NovelFire and opens it in a beautiful reading view. No ads, no pop-ups, no cluttered sidebars. Just the story.

TWO READING MODES
📖 Book: a two-page spread with a classic serif (EB Garamond), drop caps and page turns.
▯ E-reader: a single page with Literata, a progress percentage and "minutes left in chapter".

KEEP READING WITHOUT LEAVING
When you reach the end of a chapter, the next one loads right inside the reader. It's prefetched in the background, so it's instant.

EASY TO CONTROL
• ← → arrow keys, click, scroll or swipe to turn pages
• M switches between Book and E-reader
• + / − changes text size
• Esc exits
• Alt+R or the toolbar button opens or closes the reader

WORKS ON OTHER SITES TOO
On a novel site that isn't built in, click the toolbar icon or press Alt+R and Novel Reader will try to find the chapter text. It only runs on that site when you ask it to.

PRIVATE BY DESIGN
No accounts, no tracking, no analytics. Your font size and mode preferences are stored locally in your browser and never leave your device.

---

## Privacy practices tab

**Single purpose:**
Novel Reader reformats web novel chapter pages into a clean, paginated book or e-reader reading view.

**Permission justifications:**

- **storage:** Saves the user's reading preferences (Book or E-reader mode, font size, and whether to reopen the reader on the next chapter) locally in chrome.storage. Nothing is sent anywhere.
- **activeTab:** When the user clicks the toolbar button or presses Alt+R on a site that isn't in the built-in list, the extension gets temporary access to that one tab so it can open the reader there. This avoids asking for access to all websites.
- **scripting:** Used together with activeTab to inject the reader script into the current tab, only after the user clicks the toolbar button or presses the shortcut.
- **Host permissions (content scripts on the listed novel sites):** On these web novel sites the reader detects chapter pages and shows a small "Reader mode" button, so users can open the reader with one click. It also fetches the next and previous chapter pages from the same site to show them inside the reader.

**Remote code:** No, I am not using remote code. (All JavaScript and fonts are bundled in the package.)

**Data usage:** Leave every data-type box unchecked. Then tick all three certifications:
- I do not sell or transfer user data to third parties, outside of the approved use cases
- I do not use or transfer user data for purposes that are unrelated to my item's single purpose
- I do not use or transfer user data to determine creditworthiness or for lending purposes

**Privacy policy URL:** Host the text below somewhere public (for example kshitijagarwal.com/novel-reader/privacy or a GitHub page) and paste the link.

---

## Privacy policy (host this)

**Novel Reader — Privacy Policy**
Last updated: December 2026

Novel Reader does not collect, store, transmit or sell any personal data.

- The extension reads the text of the web novel page you're viewing only to display it in the reader. This happens entirely in your browser.
- Your reading preferences (reading mode, font size, and whether the reader reopens automatically) are saved locally with Chrome's storage API and never leave your device.
- To load the next or previous chapter inside the reader, the extension requests that page from the same website you're already reading, just as clicking the link would.
- There are no analytics, trackers, ads or third-party services.

Questions: [your email]

---

## Distribution tab
- Visibility: **Public**
- Regions: **All regions**
- Pricing: **Free**

## Fonts
EB Garamond and Literata are licensed under the SIL Open Font License 1.1. The license files are included in /fonts, so no further action is needed.
