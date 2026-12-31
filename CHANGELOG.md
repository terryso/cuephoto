# Changelog

## 1.2 — 2026-12-29

### Added

- On supported devices, tagging uses the vision model built into iOS 27 first. That model needs no download. If it is unavailable, CuePhoto falls back to the local MLX model, or to a cloud model with your own API key.
- Cloud tagging stays optional and off by default. Version 1.2 asks for explicit permission before sending any media.
- Smart Cleanup lets you set the large-video threshold. You can delete from the word cloud, keyword results, or a photo’s detail view. Each deletion moves items to Recently Deleted after the system confirmation. Nothing is deleted automatically. Cleanup stats show how many items you cleaned and roughly how much space was freed.
- Tagging records, cleanup stats, and supported settings can back up to your private iCloud, with automatic sync and manual restore. Reinstalling does not lose that work. The backup stores records, not copies of photos or videos.
- Tagging covers photos and videos.

## 1.1 — 2026-12-22

### Added

- AI tagging for photos, screenshots, and videos, with editable keywords and captions.
- Save metadata to Apple Photos and search by keyword.
- Word cloud, categories, media-type filter, and video details.
- Review photo and video cleanup candidates before confirming a move to Recently Deleted.
- On-device tagging offline, or an optional cloud model with your own configuration.

## 1.0 — Initial release

### Added

- Offline keyword and caption suggestions on iPhone.
- A tag word cloud and metadata editor for reviewing suggestions before saving searchable keywords to Apple Photos.
- Smart Cleanup with manual confirmation for every deletion.
- Optional cloud analysis and place name lookup, both off by default.
