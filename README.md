# linkcord-transcript-cdn

The viewer for LinkCord's offline Discord transcripts, hosted for jsDelivr. These are **build outputs**, not source — the source lives elsewhere.

- `renderer.min.js` — the viewer (obfuscated).
- `renderer.min.css` — its styles.
- `highlight.min.js` — highlight.js with the common languages, for code colours (third-party, unmodified minified build).

## Use

Pin to a tag and point a transcript at this folder:

```
https://cdn.jsdelivr.net/gh/7xrrr/linkcord-transcript-cdn@v0.2.1/
```

The files are obfuscated, so they don't match the transcript package's own Subresource Integrity hashes — generate transcripts with `integrity: false`, or host a build whose hashes you control.

Each released tag is immutable; old transcripts keep pointing at theirs. See `NOTICE` for attribution.
