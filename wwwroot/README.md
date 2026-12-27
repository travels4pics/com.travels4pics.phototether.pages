# PhotoTether product website

Self-contained, responsive HTML/CSS site. Only the session handoff uses JavaScript. No build step, packages, remote fonts, tracking, or external asset requests. All website files live in this folder.

## Local preview and packaging

Work from the files in this folder and follow the project’s [access instructions](../AGENTS.md). Keep website work local. Open [the homepage](index.html) directly or run `python -m http.server 8088 --bind 127.0.0.1 --directory docs` from the project root. Visit `http://127.0.0.1:8088/`.

Check the homepage, feature guide, support and privacy pages at narrow and wide widths. Test links to headings and screenshots. All images, the icon and the stylesheet use relative paths. The site should work at the root of a static server or under a subdirectory.

A distribution copy needs `index.html`, `styles.css`, `.nojekyll`, `.well-known/`, `assets/`, `features/`, `privacy/`, `session/` and `support/`. Keep the directory structure intact, including hidden files and folders. Exclude this README, app source code, test sessions and working files. Creating a local copy does not publish the site.

## Apple Universal Links

[apple-app-site-association](.well-known/apple-app-site-association) lists PhotoTether Lite and Mirror with the Apple App ID prefix `K9K4469W8X`. Each full ID must match the signed app’s `application-identifier` entitlement. Keep this extensionless JSON file at the domain root under `/.well-known/`. Serve it directly over HTTPS with status 200 and `Content-Type: application/json`, without a redirect. A local preview server may assign a different MIME type.

Only the exact path `/session/` is associated. Both iOS apps declare `applinks:phototether.travels4pics.com` in their signing entitlements. See [Apple’s associated domains guide](https://developer.apple.com/documentation/xcode/supporting-associated-domains).

Append the percent-encoded direct invitation after the `#` in `https://phototether.travels4pics.com/session/#`. Keep the trailing slash before the fragment. For Admin, append `#admin=` and the token to the direct viewer URL **before** encoding. Never put credentials in the public path or query. Browsers remove the Admin credential before opening the read-only viewer. Only the native apps use it.

The [browser fallback](session/index.html) reads the fragment locally. It accepts HTTP or HTTPS viewer URLs on private IPv4 networks (10/8, 172.16/12 and 192.168/16) with an optional port and an optional UUID access key. Browsers need internet access to load this page and a route to the host to view photos. Keep direct viewer links available for offline shoots.

## Feature guide

The homepage links to [the feature guide](features/index.html) by task. Keep the section IDs stable for links from the homepage and support page. Check the root README, the iOS host, both Mirror projects, and the Apple USB and lighting guides when updating feature availability. Distinguish development features and unverified hardware from store releases.

Use the [invitation guide](../README.md#read-and-admin-invitations) and [Apple Watch guide](../ios/README.md#apple-watch-remote) to check remote access. Keep the browser handoff read-only. The Admin QR grants remote controls in native apps. Apple Watch pairing uses its own code. Check both [desktop](../README.md#network-tethering-beta) and [mobile](../ios/README.md#fast-transfers) settings when updating Canon Fast Transfers.

## Support and privacy pages

`support/index.html` and `privacy/index.html` provide the `/support/` and
`/privacy/` pages under the site's published base URL. The homepage and both
pages include footer links to them. Directory-based pages and relative links
work under a subdirectory or a custom domain.

Both pages provide a clickable `mailto:support.app.phototether@travels4pics.com`
link. The privacy policy covers the apps' local storage and local-network
transfers, no analytics or tracking, and users' continued ownership of their
content. It distinguishes voluntary support emails from automatic app data
collection. Review and update the policy if the app's data practices change.

## Updating store links

The app sections and the download area under `id="availability"` in `index.html` link to the [Mac app](https://apps.apple.com/app/6826692302) and [Mirror for iPhone and iPad](https://apps.apple.com/app/6826690102). Keep both locations in sync when updating either listing. Windows remains marked as coming soon. Add a separate Windows download link when its destination is available.

## Assets and product details

- The homepage and feature guide use the five 2880 × 1800 PNGs from `artifacts/PhotoTether-Lite-Mac-App-Store/`. In order, the copies in `assets/` are `host-gallery.png`, `session-tools.png`, `qr-manager.png`, `shoot-checklist.png` and `shot-plan.png`. The portrait session uses generated headshots, fictional camera details and a sample subject code.
- When replacing the gallery, Session Tools or Shot Plan PNG, refresh its matching 1440 × 900 WebP preview too. The screenshot links open the full PNGs. The two smaller manager files use the PNGs directly.
- `assets/join-session.png` shows the empty desktop Join dialog.
- `assets/preferences.png` shows Fast Transfers with Raw + JPG from `artifacts/fast-preference-preview/preferences-paired.png`. To refresh, set `PHOTOTETHER_UI_PREVIEW_DIR` and run `LocalGalleryStartsWithoutNetworkOrHiddenCredentials`. The correction preview in `assets/color-checker.png` comes from `.tools/colorchecker-test/`.
- `assets/burst-pick.png` uses the sample filmstrip in `.tools/cherrypick-preview/single-pick.png`. The test portrait is from the public-domain NASA astronaut image used by the eye analysis tests.
- `assets/phototether-icon.png` uses the icon from `src/PhotoTether/Assets/phototether-icon.png`. The Mirror section and download listing use a copy of the project’s `assets/mirror-icon.png`.

Use development sessions with sample data for screenshots. Check names, serial numbers, access keys, QR codes and file paths before including a capture. Use the address and ports displayed by your own host for camera setup.

Keep the [USB compatibility chart](index.html#usb) aligned with the [camera profiles](../apple/USB/Platforms.h) and the [camera test plan](../apple/USB/README.md). USB tethering can run alongside FTP on Windows, Mac, Linux, iPad and iPhone hosts. Standalone Mirror is a viewer. Keep untested cameras marked as such until the named body, firmware and host have passed physical tests. Pricing and approval dates are intentionally not claimed.

The FAQ uses native HTML `details` elements. Navigation and screenshot links work without JavaScript. Responsive layouts, visible keyboard focus, a skip link, image descriptions, and reduced-motion support are included.
