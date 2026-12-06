# ConveyerTilt technical inventory

[Open the public webshop](https://rimorzell.github.io/conveyertilt/)

Scope: the static IndustriaInc webshop. Resource paths in the tables are relative to the project root at https://rimorzell.github.io/conveyertilt/. Generated with `npm run inventory`. The user-supplied legal text and this technical record serve different purposes.

## Deployed artwork, sound, models and fonts

| Production resource | Bytes | Use | Creator, source and licence evidence |
| --- | --- | --- | --- |
| `/assets/Factory.mp3` | 2126262 | 4 min 36 s music track on About Us, user-initiated playback and download | Moustafa Nassli, per supplied author credit. Source: supplied Factory.wav, composed in [LMMS](https://lmms.io/). Stereo MP3 encoded from the full 44.1 kHz, 24-bit PCM stereo master with FFmpeg/libmp3lame. The WAV stays outside the site. [Composition licence, sample sources and sample permissions to confirm.] |
| `/assets/assembly.webp` | 36500 | Robot-arm system card, 720 × 400 | Project render from `src/factory.js` using `scripts/render-previews.mjs`. Kenney, [Factory Kit 3.0](https://kenney.nl/assets/factory-kit). [Supplied CC0 notice](notices/kenney.txt). [Project scene and render licence to confirm.] |
| `/assets/factory.glb` | 570980 | Live factory mesh library | Kenney, [Factory Kit 3.0](https://kenney.nl/assets/factory-kit). [Supplied CC0 notice](notices/kenney.txt). Project repack, baked vertex colours, generated paint UVs and one shared, embedded grain JPEG via `scripts/prepare_models.py`. |
| `/assets/floor-portrait.webp` | 65788 | Portrait opening poster, 720 × 1080 | Project render from `src/factory.js` using `scripts/render-previews.mjs`. Kenney, [Factory Kit 3.0](https://kenney.nl/assets/factory-kit). [Supplied CC0 notice](notices/kenney.txt). [Project scene and render licence to confirm.] |
| `/assets/floor-small.webp` | 41788 | About Us illustration, 720 × 461 | Project render from `src/factory.js` using `scripts/render-previews.mjs`. Kenney, [Factory Kit 3.0](https://kenney.nl/assets/factory-kit). [Supplied CC0 notice](notices/kenney.txt). [Project scene and render licence to confirm.] |
| `/assets/floor.webp` | 95826 | Wide opening poster, 1280 × 820 | Project render from `src/factory.js` using `scripts/render-previews.mjs`. Kenney, [Factory Kit 3.0](https://kenney.nl/assets/factory-kit). [Supplied CC0 notice](notices/kenney.txt). [Project scene and render licence to confirm.] |
| `/assets/ibm-plex-mono-latin-500-normal-DSY6xOcd.woff2` | 14888 | Labels and captions, IBM Plex Mono Latin Medium | IBM Corp. Self-hosted Fontsource subset. [Upstream](https://github.com/IBM/plex) · [OFL 1.1 notice](notices/ibm-plex-mono.txt). |
| `/assets/inter-latin-wght-normal-Dx4kXJAl.woff2` | 48256 | Main text and headings, Inter Latin variable | The Inter Project Authors. Self-hosted Fontsource subset. [Upstream](https://github.com/rsms/inter) · [OFL 1.1 notice](notices/inter.txt). |
| `/assets/processing.webp` | 31820 | Hopper system card, 720 × 400 | Project render from `src/factory.js` using `scripts/render-previews.mjs`. Kenney, [Factory Kit 3.0](https://kenney.nl/assets/factory-kit). [Supplied CC0 notice](notices/kenney.txt). [Project scene and render licence to confirm.] |
| `/assets/transport.webp` | 41752 | Conveyor and shipping crates on the landing and checkout pages, 720 × 400 | Project render from `src/factory.js` using `scripts/render-previews.mjs`. Kenney, [Factory Kit 3.0](https://kenney.nl/assets/factory-kit). [Supplied CC0 notice](notices/kenney.txt). [Project scene and render licence to confirm.] |
| `/favicon.svg` | 799 | Browser tab icon | Project variant of the robot-arm mark. The Word document credits the original logo to Moustafa Nassli. The project SVG was implemented with Codex from the robot-arm and hay-bale brief. Source: `public/mark.svg`. [Confirm final design credit and licence.] |
| `/mark.svg` | 2740 | Shared logo and About illustration | The Word document credits the original logo to Moustafa Nassli. The project SVG was implemented with Codex from the robot-arm and hay-bale brief. Source: `public/mark.svg`. [Confirm final design credit and licence.] |
| `/shiftworks-logo.png` | 24241 | Additional PNG export, available by file URL only | Legacy project export of the same mark. No page loads it. The Word document credits the original logo to Moustafa Nassli. The project SVG was implemented with Codex from the robot-arm and hay-bale brief. Source: `public/mark.svg`. [Confirm final design credit and licence.] |

**Embedded meshes.** The GLB contains 26 component roots: `robot-arm-a`, `machine-fortified`, `machine-connection-hole`, `machine-window`, `conveyor-long-stripe-sides`, `conveyor-corner`, `conveyor-bars-stripe`, `box-small`, `box-wide`, `crane`, `crane-lift`, `hopper-high-round`, `hopper-square`, `scanner-high`, `pipe-large-long`, `pipe-large-bend`, `pipe-large-valve`, `catwalk-straight`, `catwalk-stairs`, `structure-medium`, `screen-wide`, `warning-traffic`, `cone`, `cog-a`, `piston-round`, `door-wide-closed`. Each comes from the same-named source GLB in `kenney_factory-kit_3.0/Models/GLB format/`. The packer samples Kenney’s `Textures/colormap.png` offline. Visitors receive a single GLB. The rest of the downloaded kit is outside the deployment.

**Inline icons.** `bag`, `theme-icon`, `down`, `pc`, `person`, `pause`, `play`, `rotate`, `speed-icon`, `inspect-icon`. Source: project SVG paths in `src/partials/icons.html`. The theme, shopping, machine and camera icons ship inside the HTML. [Confirm project artwork credit and licence.] Audio transport icons and their native focus/volume behaviour come from the visitor’s browser.

**Scene and other graphics.** The project assembles and animates the conveyors, cargo and machine joints in `src/factory.js`. The local workshop module builds the steel hall, window panes, concrete grain, pendant fixture and its glow. One swinging shadow-casting spotlight and a translucent shaft share the bulb’s movement. Canvas 2D also generates machine decals and a catalogue ground shadow. The model loader decodes the embedded grain image using a temporary local blob URL, then revokes it. The belt shader, floor markings and interface graphics are generated locally. Font fallbacks are Arial, Consolas and system sans-serif/monospace. They come from the device when available. [Confirm project-created graphic and code licences.]

**Text.** Interior pages reproduce the author’s supplied ConveyerTilt_Webshop_Shortened.docx. Interface labels, alternative text and the existing landing-page copy belong to the website implementation. [Confirm any reuse licence and final editorial credits.]

## Storage and processing in the visitor’s browser

| Activity | Information involved | Destination and lifetime |
| --- | --- | --- |
| Cookies / web storage | No application cookie, localStorage or sessionStorage keys | Current site code does not read or write them. An older build used shiftworks-theme and shiftworks-paused. Existing keys may still be in a returning visitor’s profile, untouched by this build. |
| Offline and database APIs | No application IndexedDB, Cache Storage or service worker | No app-managed database, offline copy or background synchronization. The 3D worker is a dedicated rendering worker. |
| Appearance and accessibility | System colour scheme, reduced-motion and optional data-saver preference, selected theme | Evaluated locally. A manual theme selection lasts for the current document. New documents open in the dark theme. Light and system modes are selectable. |
| Rendering | Viewport size, pixel ratio, tab/scene visibility, camera, selected component, speed, animation time and loaded geometry | In page/worker memory and GPU resources. Motion pauses offscreen or in a hidden tab. No rendering telemetry. |
| Audio | Playback position, buffering, playback and volume controls | Handled by the native audio player and browser. Selecting the download link saves a file at the visitor’s direction. |
| Contact form | Selected topic and drafted message | Only native controls hold the values. The application does not read, save, serialize or transmit the draft. The form has no named fields and uses method="dialog" outside a dialog. |
| Checkout | Fixed item, quantity, €9.99 and a static receipt fragment | The button moves to #order-preview on the same document. No customer fields, order record, payment, account, download delivery or provider request. |
| Direct email | Address of the studio in a mailto link | Activation hands off to the visitor’s configured email client. Choosing to send shares their address, message, headers and any attachments with the email services and recipient. The website itself has no mail endpoint. |
| Browser-managed state | Normal navigation/history, fragments, optional browser form restoration, HTTP/media caches and downloaded files | Depends on the browser and host response headers. These facilities are independent of application storage. |


## Network and hosting

Every automatically loaded page resource is served from the webshop origin. Ordinary GET requests can cover the document, CSS, JS, local fonts, logo, favicon, responsive posters and lazy system cards. The optional module worker or main-thread renderer loads the local GLB. With JavaScript disabled the HTML and still images remain available. Reduced motion and data-saver preferences defer 3D startup until requested.

The native audio uses preload="none". Playback or download can request the local MP3, including byte ranges. Contact submission and order review send no form data. Fragments stay in the browser. The production code includes no analytics, tracking beacons, third-party embed, remote fonts, payment SDK, API endpoint or WebSocket.

**Outbound destinations in production HTML** are listed below. They are ordinary links and become external navigation only when activated. The destination may receive ordinary connection headers and a referrer according to browser/host policy.
- `https://creativecommons.org/publicdomain/zero/1.0/`
- `https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection`
- `https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement`
- `https://dsb.gv.at/`
- `https://github.com/IBM/plex`
- `https://github.com/Rimorzell/conveyertilt/blob/main/README.md`
- `https://github.com/mrdoob/three.js`
- `https://github.com/rsms/inter`
- `https://kenney.nl/assets/factory-kit`
- `https://lmms.io/`
- `https://tmclass.tmdn.org/ec2/`
- `https://www.tmdn.org/tmview/`

**Items for the Privacy Policy owner.** The webshop is configured for GitHub Pages under /conveyertilt/. GitHub documents that it logs visitor IP addresses for security. The host can receive connection IPs, timestamps, requested paths, HTTP status, client headers such as User-Agent or Referer, and byte-range requests. Confirm the service-specific operators, access logs, retention, access, locations/transfers, headers, cookies and deletion handling. See the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) and [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection). Confirm the email provider, recipients and mailbox retention. The local build cannot establish those facts.

**Public deployment check, 6 December 2026.** A signed-out Chrome session exercised all nine GitHub Pages routes, the 3D worker, audio, contact and checkout. It recorded only GET requests to the Pages origin, no Set-Cookie headers, no browser cookies, and no application web storage, service worker, IndexedDB or Cache Storage entries. The raw local observations are in `.checks/github-pages-live.json`.

**Development traffic.** Vite’s local hot-reload WebSocket and module requests, package downloads from npm, browser installation downloads, optional tooling and testing are development operations. WAVE runs in a local browser extension. No audit scripts or test extension are shipped to customers.

**Measurement.** `npm test` uses fresh Chrome contexts and captures requests during navigation, audio use, contact and checkout, checks for third-party traffic, bodies, query strings and WebSockets, and probes cookies and browser storage. The observed paths are written to `.checks/shop-requests.json`. Additional conditional production resources, including the portrait poster and the non-worker renderer, appear in the build inventory below or in the media table.

## Other files in the static build

| Resource | Bytes | When used |
| --- | --- | --- |
| `/about-us/index.html` | 8633 | Static document requested when navigating to this route. |
| `/accessibility-statement/index.html` | 6648 | Static document requested when navigating to this route. |
| `/assets/factory-BuFmJ42p.js` | 651636 | Optional main-thread Three.js renderer for browsers without transferable canvas support. |
| `/assets/index-CVaIDK7g.js` | 6116 | Landing-page factory controls and progressive enhancement. |
| `/assets/pages-ClzAhyl-.css` | 4902 | Interior-page styles. |
| `/assets/render-worker-DsyzQEaD.js` | 656626 | Optional worker with Three.js, scene and GLB loader. |
| `/assets/site-CMq5vbZV.js` | 1051 | Theme controls and Vite module-preload support. |
| `/assets/site-DkPZEKhR.css` | 10725 | Shared site and landing-page styles. |
| `/checkout/index.html` | 5899 | Static document requested when navigating to this route. |
| `/contact/index.html` | 5552 | Static document requested when navigating to this route. |
| `/impressum/index.html` | 5566 | Static document requested when navigating to this route. |
| `/index.html` | 9968 | Static document requested when navigating to this route. |
| `/media-credits/index.html` | 7846 | Static document requested when navigating to this route. |
| `/notices/ibm-plex-mono.txt` | 5299 | Bundled upstream licence or creator notice, available on request. |
| `/notices/inter.txt` | 4477 | Bundled upstream licence or creator notice, available on request. |
| `/notices/kenney.txt` | 700 | Bundled upstream licence or creator notice, available on request. |
| `/notices/three.txt` | 1081 | Bundled upstream licence or creator notice, available on request. |
| `/notices/vite.txt` | 1163 | Bundled upstream licence or creator notice, available on request. |
| `/privacy-policy/index.html` | 9681 | Static document requested when navigating to this route. |
| `/robots.txt` | 23 | Instructions for crawlers. |
| `/software-licence/index.html` | 7272 | Static document requested when navigating to this route. |


## Libraries and tools

Three.js and its GLTFLoader and BufferGeometryUtils addons supply the browser renderer. The original MIT notice credits the three.js authors. Vite’s module-preload helper is included in client code. The WOFF2 assets are extracted from the two Fontsource packages. The remaining tooling runs outside the delivered application. [Three.js notice](notices/three.txt) · [Vite core notice](notices/vite.txt).

The table lists every locked package, including nested and optional packages for other systems. Versions and licence identifiers come from the lockfile or installed manifest. Credits use a named author, contributor or upstream project where identifiable, and the link points to the exact package version. Package-level declarations do not establish licensing for the project’s own material.

| Locked dependency | Version | Scope | Credit / source project | Declared licence | Source |
| --- | --- | --- | --- | --- | --- |
| `@fontsource-variable/inter` | 5.3.0 | Site library / font | The Inter Project Authors (font), Fontsource (distribution) | OFL-1.1 | [Package](https://www.npmjs.com/package/@fontsource-variable/inter/v/5.3.0) |
| `@fontsource/ibm-plex-mono` | 5.3.0 | Site library / font | IBM Corp. (font), Fontsource (distribution) | OFL-1.1 | [Package](https://www.npmjs.com/package/@fontsource/ibm-plex-mono/v/5.3.0) |
| `@formatjs/fast-memoize` | 3.1.8 | Transitive | Long Ho | MIT | [Package](https://www.npmjs.com/package/@formatjs/fast-memoize/v/3.1.8) |
| `@formatjs/icu-messageformat-parser` | 3.5.23 | Transitive | formatjs (upstream repository) | MIT | [Package](https://www.npmjs.com/package/@formatjs/icu-messageformat-parser/v/3.5.23) |
| `@formatjs/icu-skeleton-parser` | 2.1.13 | Transitive | formatjs (upstream repository) | MIT | [Package](https://www.npmjs.com/package/@formatjs/icu-skeleton-parser/v/2.1.13) |
| `@oxc-project/types` | 0.160.0 | Transitive | Boshen and oxc contributors | MIT | [Package](https://www.npmjs.com/package/@oxc-project/types/v/0.160.0) |
| `@paulirish/trace_engine` | 0.0.70 | Transitive | The Chromium Authors (bundled notice) | BSD-3-Clause | [Package](https://www.npmjs.com/package/@paulirish/trace_engine/v/0.0.70) |
| `@puppeteer/browsers` | 3.3.1 | Transitive | The Chromium Authors | Apache-2.0 | [Package](https://www.npmjs.com/package/@puppeteer/browsers/v/3.3.1) |
| `@rolldown/binding-android-arm-eabi` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-android-arm-eabi/v/1.3.4) |
| `@rolldown/binding-android-arm64` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-android-arm64/v/1.3.4) |
| `@rolldown/binding-darwin-arm64` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-darwin-arm64/v/1.3.4) |
| `@rolldown/binding-darwin-x64` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-darwin-x64/v/1.3.4) |
| `@rolldown/binding-freebsd-x64` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-freebsd-x64/v/1.3.4) |
| `@rolldown/binding-linux-arm-gnueabihf` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-linux-arm-gnueabihf/v/1.3.4) |
| `@rolldown/binding-linux-arm64-gnu` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-linux-arm64-gnu/v/1.3.4) |
| `@rolldown/binding-linux-arm64-musl` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-linux-arm64-musl/v/1.3.4) |
| `@rolldown/binding-linux-ppc64-gnu` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-linux-ppc64-gnu/v/1.3.4) |
| `@rolldown/binding-linux-s390x-gnu` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-linux-s390x-gnu/v/1.3.4) |
| `@rolldown/binding-linux-x64-gnu` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-linux-x64-gnu/v/1.3.4) |
| `@rolldown/binding-linux-x64-musl` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-linux-x64-musl/v/1.3.4) |
| `@rolldown/binding-openharmony-arm64` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-openharmony-arm64/v/1.3.4) |
| `@rolldown/binding-wasm32-wasi` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-wasm32-wasi/v/1.3.4) |
| `@rolldown/binding-win32-arm64-msvc` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-win32-arm64-msvc/v/1.3.4) |
| `@rolldown/binding-win32-x64-msvc` | 1.3.4 | Transitive · optional | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/binding-win32-x64-msvc/v/1.3.4) |
| `@rolldown/pluginutils` | 1.1.1 | Transitive | Rolldown project | MIT | [Package](https://www.npmjs.com/package/@rolldown/pluginutils/v/1.1.1) |
| `@types/node` | 26.6.11 | Transitive | Microsoft TypeScript, Alberto Schiabel, Andrew Makarov | MIT | [Package](https://www.npmjs.com/package/@types/node/v/26.6.11) |
| `ansi-colors` | 4.1.3 | Transitive | Brian Woodward | MIT | [Package](https://www.npmjs.com/package/ansi-colors/v/4.1.3) |
| `ansi-regex` | 5.0.1 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/ansi-regex/v/5.0.1) |
| `ansi-styles` | 6.2.3 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/ansi-styles/v/6.2.3) |
| `atomically` | 2.1.1 | Transitive | Fabio Spampinato | MIT | [Package](https://www.npmjs.com/package/atomically/v/2.1.1) |
| `axe-core` | 4.14.1 | Direct tool | Deque Systems, Inc. | MPL-2.0 | [Package](https://www.npmjs.com/package/axe-core/v/4.14.1) |
| `chrome-launcher` | 1.2.3 | Transitive | The Chromium Authors | Apache-2.0 | [Package](https://www.npmjs.com/package/chrome-launcher/v/1.2.3) |
| `chromium-bidi` | 157.0.8090-0 | Transitive | The Chromium Authors | Apache-2.0 | [Package](https://www.npmjs.com/package/chromium-bidi/v/157.0.8090-0) |
| `cliui` | 9.0.1 | Transitive | Ben Coe | ISC | [Package](https://www.npmjs.com/package/cliui/v/9.0.1) |
| `cliui/node_modules/ansi-regex` | 6.6.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/ansi-regex/v/6.6.0) |
| `cliui/node_modules/string-width` | 7.2.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/string-width/v/7.2.0) |
| `cliui/node_modules/strip-ansi` | 7.2.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/strip-ansi/v/7.2.0) |
| `configstore` | 8.0.0 | Transitive | Sindre Sorhus | BSD-2-Clause | [Package](https://www.npmjs.com/package/configstore/v/8.0.0) |
| `csp_evaluator` | 1.1.8 | Transitive | Lukas Weichselbaum | Apache-2.0 | [Package](https://www.npmjs.com/package/csp_evaluator/v/1.1.8) |
| `debug` | 4.4.3 | Transitive | Josh Junon | MIT | [Package](https://www.npmjs.com/package/debug/v/4.4.3) |
| `detect-libc` | 2.1.2 | Transitive | Lovell Fuller | Apache-2.0 | [Package](https://www.npmjs.com/package/detect-libc/v/2.1.2) |
| `devtools-protocol` | 0.0.1759784 | Transitive | The Chromium Authors | BSD-3-Clause | [Package](https://www.npmjs.com/package/devtools-protocol/v/0.0.1759784) |
| `dot-prop` | 10.2.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/dot-prop/v/10.2.0) |
| `emoji-regex` | 10.6.0 | Transitive | Mathias Bynens | MIT | [Package](https://www.npmjs.com/package/emoji-regex/v/10.6.0) |
| `enquirer` | 2.4.1 | Transitive | Jon Schlinkert | MIT | [Package](https://www.npmjs.com/package/enquirer/v/2.4.1) |
| `escalade` | 3.2.0 | Transitive | Luke Edwards | MIT | [Package](https://www.npmjs.com/package/escalade/v/3.2.0) |
| `escape-string-regexp` | 4.0.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/escape-string-regexp/v/4.0.0) |
| `fdir` | 6.5.0 | Transitive | thecodrr | MIT | [Package](https://www.npmjs.com/package/fdir/v/6.5.0) |
| `fsevents` | 2.3.3 | Transitive · optional | [Philipp Dunkel, Ben Noordhuis, Elan Shankar and Paul Miller](https://github.com/fsevents/fsevents/blob/v2.3.3/LICENSE) | MIT | [Package](https://www.npmjs.com/package/fsevents/v/2.3.3) |
| `get-caller-file` | 2.0.5 | Transitive | Stefan Penner | ISC | [Package](https://www.npmjs.com/package/get-caller-file/v/2.0.5) |
| `get-east-asian-width` | 1.7.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/get-east-asian-width/v/1.7.0) |
| `graceful-fs` | 4.2.12 | Transitive | isaacs (upstream repository) | BlueOak-1.0.0 | [Package](https://www.npmjs.com/package/graceful-fs/v/4.2.12) |
| `http-link-header` | 1.1.4 | Transitive | Jonas Hermsmeier | MIT | [Package](https://www.npmjs.com/package/http-link-header/v/1.1.4) |
| `image-ssim` | 0.2.0 | Transitive | Jan Forst | MIT | [Package](https://www.npmjs.com/package/image-ssim/v/0.2.0) |
| `intl-messageformat` | 12.2.1 | Transitive | Eric Ferraiuolo | BSD-3-Clause | [Package](https://www.npmjs.com/package/intl-messageformat/v/12.2.1) |
| `is-docker` | 2.2.1 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/is-docker/v/2.2.1) |
| `is-safe-filename` | 0.1.1 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/is-safe-filename/v/0.1.1) |
| `is-wsl` | 2.2.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/is-wsl/v/2.2.0) |
| `jpeg-js` | 0.4.4 | Transitive | Eugene Ware | BSD-3-Clause | [Package](https://www.npmjs.com/package/jpeg-js/v/0.4.4) |
| `js-library-detector` | 6.7.0 | Transitive | John Michel | MIT | [Package](https://www.npmjs.com/package/js-library-detector/v/6.7.0) |
| `lighthouse` | 13.7.0 | Direct tool | Google LLC | Apache-2.0 | [Package](https://www.npmjs.com/package/lighthouse/v/13.7.0) |
| `lighthouse-logger` | 2.0.2 | Transitive | GoogleChrome (upstream repository) | Apache-2.0 | [Package](https://www.npmjs.com/package/lighthouse-logger/v/2.0.2) |
| `lighthouse-stack-packs` | 1.12.3 | Transitive | The Chromium Authors | Apache-2.0 | [Package](https://www.npmjs.com/package/lighthouse-stack-packs/v/1.12.3) |
| `lightningcss` | 1.33.0 | Transitive | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss/v/1.33.0) |
| `lightningcss-android-arm64` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-android-arm64/v/1.33.0) |
| `lightningcss-darwin-arm64` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-darwin-arm64/v/1.33.0) |
| `lightningcss-darwin-x64` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-darwin-x64/v/1.33.0) |
| `lightningcss-freebsd-x64` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-freebsd-x64/v/1.33.0) |
| `lightningcss-linux-arm-gnueabihf` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-linux-arm-gnueabihf/v/1.33.0) |
| `lightningcss-linux-arm64-gnu` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-linux-arm64-gnu/v/1.33.0) |
| `lightningcss-linux-arm64-musl` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-linux-arm64-musl/v/1.33.0) |
| `lightningcss-linux-x64-gnu` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-linux-x64-gnu/v/1.33.0) |
| `lightningcss-linux-x64-musl` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-linux-x64-musl/v/1.33.0) |
| `lightningcss-win32-arm64-msvc` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-win32-arm64-msvc/v/1.33.0) |
| `lightningcss-win32-x64-msvc` | 1.33.0 | Transitive · optional | Lightning CSS project | MPL-2.0 | [Package](https://www.npmjs.com/package/lightningcss-win32-x64-msvc/v/1.33.0) |
| `marky` | 1.3.0 | Transitive | Nolan Lawson | Apache-2.0 | [Package](https://www.npmjs.com/package/marky/v/1.3.0) |
| `mitt` | 3.0.1 | Transitive | Jason Miller | MIT | [Package](https://www.npmjs.com/package/mitt/v/3.0.1) |
| `modern-tar` | 0.8.7 | Transitive | Ayuhito | MIT | [Package](https://www.npmjs.com/package/modern-tar/v/0.8.7) |
| `ms` | 2.1.3 | Transitive | Vercel, Inc. | MIT | [Package](https://www.npmjs.com/package/ms/v/2.1.3) |
| `nanoid` | 3.3.20 | Transitive | Andrey Sitnik | MIT | [Package](https://www.npmjs.com/package/nanoid/v/3.3.20) |
| `napi-windows-process-start-time` | 0.1.0 | Transitive · optional | sapphi-red (upstream repository) | MIT | [Package](https://www.npmjs.com/package/napi-windows-process-start-time/v/0.1.0) |
| `picocolors` | 1.1.1 | Transitive | Alexey Raspopov | ISC | [Package](https://www.npmjs.com/package/picocolors/v/1.1.1) |
| `picomatch` | 4.0.7 | Transitive | Jon Schlinkert | MIT | [Package](https://www.npmjs.com/package/picomatch/v/4.0.7) |
| `playwright` | 1.65.2 | Direct tool | Microsoft Corporation | Apache-2.0 | [Package](https://www.npmjs.com/package/playwright/v/1.65.2) |
| `playwright-core` | 1.65.2 | Transitive | Microsoft Corporation | Apache-2.0 | [Package](https://www.npmjs.com/package/playwright-core/v/1.65.2) |
| `postcss` | 8.5.34 | Transitive | Andrey Sitnik | MIT | [Package](https://www.npmjs.com/package/postcss/v/8.5.34) |
| `puppeteer-core` | 26.0.0 | Transitive | The Chromium Authors | Apache-2.0 | [Package](https://www.npmjs.com/package/puppeteer-core/v/26.0.0) |
| `puppeteer-core/node_modules/devtools-protocol` | 0.0.1724436 | Transitive | The Chromium Authors | BSD-3-Clause | [Package](https://www.npmjs.com/package/devtools-protocol/v/0.0.1724436) |
| `robots-parser` | 3.0.1 | Transitive | Sam Clarke | MIT | [Package](https://www.npmjs.com/package/robots-parser/v/3.0.1) |
| `rolldown` | 1.3.4 | Transitive | VoidZero Inc. and contributors | MIT | [Package](https://www.npmjs.com/package/rolldown/v/1.3.4) |
| `source-map-js` | 1.3.0 | Transitive | Valentin 7rulnik Semirulnik | BSD-3-Clause | [Package](https://www.npmjs.com/package/source-map-js/v/1.3.0) |
| `speedline-core` | 1.4.3 | Transitive | paulirish (upstream repository) | MIT | [Package](https://www.npmjs.com/package/speedline-core/v/1.4.3) |
| `string-width` | 8.3.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/string-width/v/8.3.0) |
| `string-width/node_modules/ansi-regex` | 6.6.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/ansi-regex/v/6.6.0) |
| `string-width/node_modules/strip-ansi` | 7.2.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/strip-ansi/v/7.2.0) |
| `strip-ansi` | 6.0.1 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/strip-ansi/v/6.0.1) |
| `stubborn-fs` | 2.0.0 | Transitive | Fabio Spampinato | MIT | [Package](https://www.npmjs.com/package/stubborn-fs/v/2.0.0) |
| `stubborn-utils` | 1.0.2 | Transitive | Fabio Spampinato | MIT | [Package](https://www.npmjs.com/package/stubborn-utils/v/1.0.2) |
| `tagged-tag` | 1.0.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/tagged-tag/v/1.0.0) |
| `third-party-web` | 0.30.0 | Transitive | Patrick Hulce | MIT | [Package](https://www.npmjs.com/package/third-party-web/v/0.30.0) |
| `three` | 0.187.0 | Site library / font | three.js authors | MIT | [Package](https://www.npmjs.com/package/three/v/0.187.0) |
| `tinyglobby` | 0.2.17 | Transitive | Superchupu | MIT | [Package](https://www.npmjs.com/package/tinyglobby/v/0.2.17) |
| `tldts-core` | 7.6.4 | Transitive | Rémi Berson | MIT | [Package](https://www.npmjs.com/package/tldts-core/v/7.6.4) |
| `tldts-icann` | 7.6.4 | Transitive | Rémi Berson | MIT | [Package](https://www.npmjs.com/package/tldts-icann/v/7.6.4) |
| `type-fest` | 5.10.0 | Transitive | Sindre Sorhus | (MIT OR CC0-1.0) | [Package](https://www.npmjs.com/package/type-fest/v/5.10.0) |
| `typed-query-selector` | 2.12.4 | Transitive | Pig Fang | MIT | [Package](https://www.npmjs.com/package/typed-query-selector/v/2.12.4) |
| `undici-types` | 8.9.0 | Transitive | Daniele Belardi, Ethan Arrowood, Matteo Collina | MIT | [Package](https://www.npmjs.com/package/undici-types/v/8.9.0) |
| `vite` | 8.4.1 | Direct tool | VoidZero Inc. and Vite contributors | MIT | [Package](https://www.npmjs.com/package/vite/v/8.4.1) |
| `webdriver-bidi-protocol` | 1.0.2 | Transitive | The Chromium Authors | Apache-2.0 | [Package](https://www.npmjs.com/package/webdriver-bidi-protocol/v/1.0.2) |
| `when-exit` | 2.1.5 | Transitive | Fabio Spampinato | MIT | [Package](https://www.npmjs.com/package/when-exit/v/2.1.5) |
| `wrap-ansi` | 9.0.2 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/wrap-ansi/v/9.0.2) |
| `wrap-ansi/node_modules/ansi-regex` | 6.6.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/ansi-regex/v/6.6.0) |
| `wrap-ansi/node_modules/string-width` | 7.2.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/string-width/v/7.2.0) |
| `wrap-ansi/node_modules/strip-ansi` | 7.2.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/strip-ansi/v/7.2.0) |
| `ws` | 8.23.1 | Transitive | Einar Otto Stangvik | MIT | [Package](https://www.npmjs.com/package/ws/v/8.23.1) |
| `xdg-basedir` | 5.1.0 | Transitive | Sindre Sorhus | MIT | [Package](https://www.npmjs.com/package/xdg-basedir/v/5.1.0) |
| `y18n` | 5.0.8 | Transitive | Ben Coe | ISC | [Package](https://www.npmjs.com/package/y18n/v/5.0.8) |
| `yargs` | 18.2.0 | Transitive | Yargs Contributors | MIT | [Package](https://www.npmjs.com/package/yargs/v/18.2.0) |
| `yargs-parser` | 22.0.0 | Transitive | Ben Coe | ISC | [Package](https://www.npmjs.com/package/yargs-parser/v/22.0.0) |
| `zod` | 4.6.7 | Transitive | Colin McDonnell | MIT | [Package](https://www.npmjs.com/package/zod/v/4.6.7) |

Other authoring and audit tools run outside the web bundle. The model pipeline uses Python (Python Software Foundation, PSF licence), NumPy 2.5.2 (NumPy developers, installed licence expression BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0) and Pillow 12.3.0 (Pillow contributors, installed metadata MIT-CMU). Poster capture uses Playwright and Chrome. The recording was supplied from LMMS. The web encode used FFmpeg 7.1 with libmp3lame through imageio-ffmpeg 0.6.0 (BSD-2-Clause). Audio tool licensing is separate from rights in the music.

Tool sources: [Python notices](https://docs.python.org/3/license.html) · [NumPy](https://github.com/numpy/numpy) · [Pillow](https://github.com/python-pillow/Pillow) · [LMMS](https://github.com/LMMS/lmms) · [FFmpeg](https://ffmpeg.org/) · [LAME](https://lame.sourceforge.io/) · [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg) · [Node.js](https://github.com/nodejs/node) · [npm CLI](https://github.com/npm/cli) · [WAVE by WebAIM](https://wave.webaim.org/extension/).
