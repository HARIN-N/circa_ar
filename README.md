# AR viewer for your 3D model

A single page that lets anyone tap a link, drop your object into their own room with their phone's camera, and walk around it — works on both iPhone and Android. Built on `<model-viewer>`, the same library Shopify, eBay, and Google use for "view in your space" buttons.

## Why you need two files, not just the USDZ

USDZ only works for AR on iPhone (it's Apple's format, used by Quick Look). Android has no idea what to do with it, and no web browser can show it as a normal spinning 3D preview either. To support Android — and to show the live preview on the page itself, on any device — you also need a **.glb** of the same model.

Good news: Hitem3D, the tool that generated your file, exports GLB too. Go back to your project there and export/download the GLB version, so you end up with both:

- `model.glb` — drives the in-page preview, Android AR (Scene Viewer / WebXR)
- `model.usdz` — drives iPhone AR (Quick Look) — this is the file you already have

If you skip the GLB, the page will still work perfectly on iPhone, but Android visitors and desktop visitors will see nothing.

## Set up the repo

1. Create a new GitHub repository (or use an existing one).
2. Add three files to the **same folder**:
   - `index.html` (provided)
   - `model.glb`
   - `model.usdz` — rename your uploaded `Hitem3d-1781676655242.usdz` to this, or open `index.html` and change the two filenames in the `<model-viewer>` tag (`src="..."` and `ios-src="..."`) to match whatever you actually name them.
3. Commit and push.
4. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, save.
5. GitHub gives you a URL like `https://yourusername.github.io/yourrepo/`. That's the link you share — it's already HTTPS, which AR requires.

## About that camera permission

You don't need to write any code for it. When someone taps "View in your space," the phone's own AR system (ARKit on iOS, ARCore/Scene Viewer on Android) takes over and asks for camera access itself — a normal one-time system prompt, the same as any camera app. The page just hands off to it.

## Testing

- Open the GitHub Pages link **on an actual phone**, not a desktop browser pretending to be mobile.
- iPhone: open it in **Safari** (or any browser — they all hand off to Quick Look the same way), not inside an app's built-in browser like Instagram or Facebook's, which sometimes block the handoff.
- Android: open it in **Chrome**. Most phones already have Google Play Services for AR installed; if not, Chrome prompts to install it automatically.
- On a laptop/desktop you'll just see the 3D model spinning — drag to rotate it — with a note that AR needs a phone. That's expected.

## If iPhone downloads the file instead of opening AR

Rare, but some static hosts serve `.usdz` with the wrong file type, which can make Safari download it instead of launching Quick Look. If that happens on GitHub Pages, swap the `ios-src` in `index.html` for a jsDelivr link to the same file in your repo, which always serves the correct type:

```
ios-src="https://cdn.jsdelivr.net/gh/yourusername/yourrepo@main/model.usdz"
```

## Customizing

Everything visual lives at the top of the `<style>` block in `index.html` (`--bg`, `--accent`, etc.) and the headline/subtext sit right under `<div class="wrap">` — change the copy to describe your actual object. The `alt="3D model"` attribute on `<model-viewer>` is also worth a quick edit for accessibility/SEO.

A couple of optional attributes you may want to tweak on the `<model-viewer>` tag:
- `ar-scale="fixed"` instead of `"auto"` — locks the object to its true real-world size instead of letting people pinch-resize it.
- `ar-placement="wall"` instead of `"floor"` — for objects meant to hang, like art or shelves.
