# hs-zoom-embed

Static hosting for the **live Zoom participant counter** page, so it can be
embedded via `<iframe>` on hosts that only allow iframes (e.g. Mighty Networks).

Served by GitHub Pages: **https://luka-at-hs.github.io/hs-zoom-embed/**

The page shows a single live integer (participants currently in the meeting).
It contains only public-safe values — the Supabase **publishable** anon key and
the public count — the same data any visitor's browser receives once embedded.
No secrets here; the backend (edge function, Zoom Secret Token, service-role
key) lives in the private `hs-zoom-integration` repo / Supabase.

## Embed
```html
<iframe src="https://luka-at-hs.github.io/hs-zoom-embed/"
        style="border:0;width:140px;height:120px;overflow:hidden"
        title="Live participants" loading="lazy"></iframe>
```
Optional styling via query string: `?size=96&color=%23ffffff&label=live%20now`
