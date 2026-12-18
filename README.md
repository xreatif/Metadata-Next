# Metadata-Next

A client-side web tool that generates **titles, keywords, and categories** for stock images using Google Gemini and exports them as CSVs ready for **Adobe Stock**, **Shutterstock**, and **Magnific**.

No backend required—everything runs in your browser using your own **Gemini API Key**.

## Key Features

- **Bulk Processing:** Multi-image upload via drag-and-drop or file picker, with duplicate detection and instant thumbnails.
- **Stock-Ready Metadata:** Generates English titles (up to 100 characters), categories, illustration flags, people count, and **50 keywords** per image (exports 49 for Adobe Stock, 50 for Shutterstock and Magnific).
- **Magnific Export:** Semicolon-separated CSV (UTF-8 with BOM) with `filename;title;tags;is_ai;people_count`. Only images with exactly 50 keywords and a 5–100 character title are exported. `is_ai` is set by you in the editor (empty by default); it is never guessed by the AI.
- **Smart API Key Rotation:** Automatically rotates keys every 3 images and fails over on rate limits or errors.
- **Resilient & Editable:** Includes 60s timeouts, auto-retries, manual regeneration, real-time status tracking, and inline editing before export.
- **Clean Top-Bar UI:** Single top-bar navigation with a live, copyable Activity Log modal and smooth light/dark mode switching.

## Quick Notes

- **Multiple API Keys:** Google enforces free-tier limits **per Google Cloud project**, not per key. Use keys from different projects/accounts to effectively scale quotas (subject to Google's ToS).
- **Privacy:** Keys stay in your browser's `localStorage`. Images are resized (max 1024px) and sent directly to Gemini. Avoid using the free tier for sensitive/unreleased work, as Google may use free-tier data to improve its models.
- **Review Required:** Always verify AI-generated metadata against platform guidelines (trademarks, releases, AI disclosure). `Releases`, `Mature Content`, and `Editorial` fields export as empty or `No`. Set **AI generated** and check **People count** in Edit before exporting to Magnific.

*Disclaimer: Not affiliated with Adobe, Shutterstock, Magnific, Google, or Anthropic.*

## License

MIT — see [LICENSE](LICENSE).
