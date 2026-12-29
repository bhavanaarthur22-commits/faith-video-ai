# FAITH VIDEO AI

Mobile-first creator studio for planning Bible stories, prayers and inspirational videos in English, Hindi and Chhattisgarhi.

## Current features
- Responsive mobile-first interface
- Storyboard templates from a user topic or Bible reference
- English, Hindi and Chhattisgarhi narration templates
- Browser speech preview (device voice availability varies; Chhattisgarhi currently uses a Hindi voice where supported)
- Copy and download storyboard
- Download narration text, subtitle (.srt) file, and scene-by-scene visual prompts
- Web-app manifest

## Limitations
This is a storyboard and narration-planning prototype, not a full AI video generator. It does not generate video footage, MP4 files or publish to YouTube. AI generation requires external services and secure server-side integrations. Never place API secrets in public front-end code.

## Cloudflare Pages deployment
1. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
2. Select only `bhavanaarthur22-commits/faith-video-ai`.
3. Framework preset: None. Build command: leave blank. Build output directory: `/` (or `.` if requested).
4. Deploy. Cloudflare will provide a `*.pages.dev` URL.

Before publishing, verify Bible translation permissions, use licensed/original media and follow YouTube synthetic-content disclosure requirements.

## Current deployment note
The latest source includes one narration download button, one subtitle export button, and one visual-prompt export button. Cloudflare must deploy the latest `main` commit for these changes to appear publicly.
