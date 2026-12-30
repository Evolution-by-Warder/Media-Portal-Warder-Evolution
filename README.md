# Media Portal Warder Evolution

IPTV · Stalker · YouTube · World TV · Webkamery · Radio · Media Player

[Signed base IPK 1.0.2 and corresponding GPL source](https://github.com/Evolution-by-Warder/Media-Portal-Warder-Evolution/releases/tag/v1.0.2)

Current signed incremental runtime (generation 28): **Core 1.0.12 · IPTV / Stalker component 1.0.11 · World TV / Webcams 1.0.15 · Radio 1.0.1 · YouTube 1.0.0**. Stalker is a separate module. World TV and Webcams now have independent data catalogues, search, favourites and history, retaining their previous catalogue and preferences as migration fallback. Webcams also recover retained legacy custom sources and exact old favourites without modifying the original files. Existing station identities, playback and settings remain unchanged. World TV, Webcams and Radio show country names consistently in the selected interface language. [Signed runtime manifest](plugin/update/runtime/manifest.json) · [signature](plugin/update/runtime/manifest.sig).

For new installations use the signed base IPK. Existing supported installations use the built-in update menu; the incremental runtime does not require a new IPK. The 20-language release notes retain Russian (RU).

Installation migrates the former Warder plugins and restarts the GUI after OPKG completes. System directory permission compatibility; private Warder settings remain protected.
