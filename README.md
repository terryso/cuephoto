# CuePhoto (有迹)

Search every photo. Offline.

English · [简体中文](README.zh-CN.md)

On-device AI writes searchable keywords straight into your Apple Photos metadata. No cloud upload. No weekly subscription.

[Download on the App Store](https://apps.apple.com/us/app/cuephoto-ai-photo-tags/id6849714029) · Requires iOS 27 or later.

| AI tagging | Word cloud |
|:---:|:---:|
| <img src="assets/en-1-ai-tagging.webp" width="300" alt="Suggested keywords for a photo in CuePhoto"> | <img src="assets/en-2-tags-word-cloud.webp" width="300" alt="Photo tags displayed as a word cloud"> |

## Features

- **Apple Photos search.** Save keywords to a photo’s IPTC/XMP metadata, then type a saved keyword into Search in Apple Photos to find it.
- **Offline tagging.** Download the vision-language model once. By default, Apple’s MLX runs it entirely on your iPhone, even in airplane mode.
- **Word cloud and metadata editor.** Browse tags in a word cloud. Review the suggested keywords and caption before saving, edit them, or remove a keyword with a tap.
- **Smart Cleanup.** Apple Vision aesthetics scores help flag blurry shots, screenshots, and other photos you may no longer need. You confirm every deletion. Nothing is deleted automatically.

## Privacy

Local tagging keeps photos on your iPhone. Both options below are off by default.

- **Cloud engine.** Only after you configure an OpenAI-compatible endpoint, supply your own API key, and select the cloud engine does CuePhoto send compressed thumbnails of selected photos directly to that endpoint.
- **Place names.** CuePhoto rounds GPS coordinates on your device to roughly 1 km before asking Apple MapKit to look up a place name.

## Pricing

Previewing suggestions is free. Saving keywords and a caption to one photo counts as one write to your Photos library.

| Plan | Price | Writes |
| --- | --- | --- |
| Free | $0 | 50 |
| CuePhoto Pro Yearly | $3.99/year | Unlimited |
| CuePhoto Pro Lifetime | $9.99 once | Unlimited |

No weekly subscription. No ads.

## Launch offer

Through January 1, 2027, the code **CUEPHOTO3M** redeems 3 months of CuePhoto Pro on the yearly plan for free. When the offer ends, the plan expires — it does not auto-renew and nothing is charged. New subscribers only, one redemption per Apple ID.

[Redeem the code](https://apps.apple.com/redeem?ctx=offercodes&id=6849714029&code=CUEPHOTO3M), or tap Upgrade to Pro → Redeem Offer Code in the app and enter CUEPHOTO3M. The code cannot be entered in the App Store's "Redeem a Gift Card or Code" field.

## Links

[Website](https://cuephoto.terryso.dev/) · [Support](https://cuephoto.terryso.dev/support) · [Privacy Policy](https://cuephoto.terryso.dev/privacy) · [Terms](https://cuephoto.terryso.dev/terms) · [Changelog](CHANGELOG.md)

## Feedback

Open a GitHub Issue in this repository to report a bug or request a feature, or email [oxtiger@gmail.com](mailto:oxtiger@gmail.com). Please keep private photos and personal details out of public issues.
