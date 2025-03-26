# Dating Safety Notes

Our checklist before meeting someone from an app, including a photo check.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

**Be upfront about limits.** Use photos you were sent by the match, and keep the check to your own safety.

**Small.** Hugo escapes some content in Markdown; keep the shortcodes on their own lines.

## Using it

1. Install Hugo (extended not required).
2. Set `faceseekRef` in `hugo.toml`.
3. `hugo server`

```bash
hugo server
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

## Related

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT
