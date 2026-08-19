# M28.1 Asset Reliability Correction

M28.1 preserves the M28 content and page refinements.

## Correction
All website imagery used by the HTML pages is embedded directly into each HTML document as data URIs.

This includes:
- Supreme Tennis logo
- Warsash homepage hero
- Warsash venue image
- Jake Norris photograph
- programme photography
- pathway photography
- other page hero and supporting imagery

## Why
M28 used separate local image files. Although the references were valid inside the extracted folder,
the user's viewing/deployment method rendered no images. M28.1 removes that dependency entirely.

Each HTML page is now self-contained for imagery, so it can be opened directly after extraction and
does not depend on an assets folder resolving correctly.

M27 and M28 remain untouched.
