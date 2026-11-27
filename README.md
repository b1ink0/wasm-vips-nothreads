# wasm-vips without threads

An experiment: [wasm-vips](https://github.com/kleisauke/wasm-vips) compiled without WebAssembly threads, to find out whether client-side media processing in WordPress needs a cross-origin isolated page.

> [!IMPORTANT]
> This is an experiment, not a maintained package. It is not affiliated with or supported by wasm-vips. For anything other than testing, use the official [wasm-vips](https://github.com/kleisauke/wasm-vips).

## Finding

In the browser, the release build of wasm-vips already runs libvips with one worker thread, and WordPress runs all processing in one worker. So in WordPress its threads do no parallel work, yet they are the only reason the editor must be cross-origin isolated: threads share memory through `SharedArrayBuffer`, which browsers only allow on isolated pages.

The same wasm-vips commit built without threads needs no isolation, and its output is byte-identical. For the work WordPress does, it ran between 15% faster and 3% slower than the release build, except AVIF in WebKit, where it was 15% slower.

Every WordPress image size of a 24 MP camera photo, encoded as JPEG and WebP, in one worker. Median of 5 runs on an Apple M3:

| Browser | Release build, isolated page | Release build, plain page | Without threads, plain page |
|---|:-:|:-:|:-:|
| Chromium | 3405 ms | ❌ | 2889 ms |
| Firefox | 3474 ms | ❌ | 3237 ms |
| WebKit | 2979 ms | ❌ | 3067 ms |

- Both builds come from the wasm-vips 0.0.19 source with the fix for [wasm-vips#135](https://github.com/kleisauke/wasm-vips/issues/135). See [How it works](docs/how-it-works.md#what-the-build-without-threads-changes).
- ❌: the release build does not work without isolation. Start-up does not finish within 60 seconds in Chromium and Firefox, and WebKit throws on the first image.
- The build without threads also ran in every browser tried on an Android phone and an iPhone. See [Phones](docs/benchmarks.md#phones).
- In WordPress, the build without threads starts 1 worker per upload where the release build starts 9, and had the lowest rise in browser memory of the client-side setups in 22 of 24 default and WebP cases. See [WordPress plugin](docs/wordpress-plugin.md#results).
- The media e2e tests of Gutenberg run in Chromium, Firefox and WebKit without isolation. The tests for animated GIF and WebP, palette PNG, UltraHDR, 10 and 12-bit AVIF and cancelling an upload pass in all three. See [Gutenberg e2e tests](docs/gutenberg-e2e.md) for every failure.
- The unit tests of wasm-vips pass with the build without threads in Node, and in Chromium, Firefox and WebKit without isolation: 235 passed, 3 skipped, 0 failed in each. See [wasm-vips unit tests](docs/wasm-vips-tests.md) for what they cover and what they don't.

> [!NOTE]
> The vips worker in WordPress 7.2 uses wasm-vips 0.0.19, which can run out of memory while encoding AVIF ([wasm-vips#135](https://github.com/kleisauke/wasm-vips/issues/135)). The fix is planned for wasm-vips 0.0.20, which is not released yet. Until then, WordPress uploads with AVIF output are only compared for the build without threads. See [WordPress plugin](docs/wordpress-plugin.md#avif-output).

All tables and the method: [Benchmarks](docs/benchmarks.md).

## Where it runs in WordPress 7.2

Where an image uploaded in the block editor is processed: ✅ in the browser, ❌ on the server.

| Browser | Release build (core) | Build without threads |
|---|:-:|:-:|
| Chrome, Edge and other Chromium browsers, desktop | ✅ | ✅ |
| Chrome and Samsung Internet, Android | ✅ | ✅ |
| Firefox, desktop | ❌ | ✅ |
| Firefox, Android | ❌ | ✅ |
| Safari, macOS | ❌ | ✅ |
| Safari, iPhone | ❌ | ✅ |

- Core isolates the editor with `Document-Isolation-Policy`, which only Chromium browsers support. Chrome 158 and Samsung Internet 31 on Android supported it in the test.
- The build without threads was tested in WordPress through the demo plugin below: in Chromium, Firefox and WebKit on macOS, in Chrome, Samsung Internet and Firefox on an Android phone, and in Safari on an iPhone. See [WordPress plugin](docs/wordpress-plugin.md).
- [Client Side Media Everywhere](https://wordpress.org/plugins/client-side-media-everywhere/) makes the release build work in Firefox and Safari by sending COOP and COEP headers, on the iPhone too. On the Android phone, Firefox 160 received those headers but did not isolate the page, so the upload went to the server. See [Android phone](docs/wordpress-plugin.md#android-phone).

## One build with and without threads

Shipping both builds doubles the wasm files. The combined build is the release build changed to start worker threads only on cross-origin isolated pages, and to run libvips on the calling thread everywhere else. It is 719 bytes larger than the release build.

- The wasm-vips unit tests pass in Node, and in Chromium, Firefox and WebKit with and without isolation.
- Every image it saved in the benchmark is byte-identical to the build without threads on pages without isolation, and to the release build on isolated pages.
- In WordPress without isolation, it ran in Chromium, Firefox and WebKit with 1 worker per upload.

See [One build with and without threads](docs/how-it-works.md#one-build-with-and-without-threads).

## What it could mean for WordPress

- Core could load a build without threads when the page is not cross-origin isolated, and keep the release build where it is.
- Or core could replace the release build with the combined build, so one set of files covers both.
- `@wordpress/upload-media` would then check whether the loaded build needs `SharedArrayBuffer`, instead of always requiring it.
- Using more cores without threads means more workers, each with its own wasm-vips heap of 256 MiB or more. See [Where the parallelism goes](docs/how-it-works.md#where-the-parallelism-goes).

## Try it

- **In your browser:** the [benchmark pages](https://b1ink0.github.io/wasm-vips-nothreads/) run both builds and show the images they make. You can also pick your own image.
- **In WordPress:** open the demo plugin in [WordPress Playground](https://playground.wordpress.net/?blueprint-url=https://b1ink0.github.io/wasm-vips-nothreads/blueprint.json), which starts the latest WordPress 7.2 beta or RC with the plugin active, or download the [test build](https://b1ink0.github.io/wasm-vips-nothreads/wasm-vips-nothreads-demo-0.1.0.zip) and upload it on the **Plugins** screen.

The demo plugin replaces the vips worker of WordPress 7.2 with one that bundles the build without threads, stops core's `Document-Isolation-Policy` header, and defines a placeholder `SharedArrayBuffer` so the editor's check passes. It is not meant to run alongside Client Side Media Everywhere. Details and limits: [WordPress plugin](docs/wordpress-plugin.md).

## Development

Needs Node.js 22.22.2 or 24.15 and later, Docker for the wasm-vips build and the WordPress test, and Composer for the PHP coding standards.

```sh
npm install
npm run setup           # download, verify and clone the pinned sources, apply the patches
npm run build           # build both wasm-vips variants in Docker (the first build takes a while), or: npm run build combined
npm run bench           # every Node and browser benchmark, written to results/
npm run wordpress       # build the plugin worker, start WordPress at http://localhost:8889 (admin, password)
npm run wordpress:test  # upload images in Chromium, Firefox and WebKit with each plugin setup
npm run gutenberg:test  # the media e2e tests of Gutenberg with both builds (about an hour)
npm run wasm-vips:test  # the unit tests of wasm-vips with the build without threads, in Node and three browsers
npm run plugin:zip      # zip the plugin into build/
npm run deploy          # publish the benchmark pages, the plugin zip and the Blueprint to GitHub Pages
```

To test WordPress on a phone, expose it through an HTTPS tunnel, for example `cloudflared tunnel --url http://localhost:8889`, and change the `admin` password first. Every command is listed in [AGENTS.md](AGENTS.md).

## Documentation

| Document | Contents |
|---|---|
| [How it works](docs/how-it-works.md) | Why the release build needs isolation, each patch, the combined build, and where the parallelism goes. |
| [Benchmarks](docs/benchmarks.md) | Method, setups and every result table. |
| [WordPress plugin](docs/wordpress-plugin.md) | What the plugin changes, the test setup and its results. |
| [Gutenberg e2e tests](docs/gutenberg-e2e.md) | The media e2e tests of Gutenberg with both builds, the tests added and every failure. |
| [wasm-vips unit tests](docs/wasm-vips-tests.md) | The unit tests of wasm-vips with the build without threads, what they cover and what they don't. |
| [Updating](docs/updating.md) | Where each version is pinned and how to move to a new release. |
| [AGENTS.md](AGENTS.md) | Layout, commands and conventions for coding agents. |

## Test photos

All test images come from Wikimedia Commons under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

| File | Image | Author |
|---|---|---|
| `images/input.jpg` | [Looking down Rue du Gros-Horloge, with balloons, Rouen, 2024](https://commons.wikimedia.org/wiki/File:Looking_down_Rue_du_Gros-Horloge,_with_balloons,_Rouen,_2024.jpg) | DimiTalen |
| `images/input-8685x5789.jpg` | [Worcester Guildhall Assembly Room](https://commons.wikimedia.org/wiki/File:Worcester_Guildhall_Assembly_Room.jpg) | Michael D Beckwith |
| `images/phone.jpg` | [20200801 021556 things places IMG 7366](https://commons.wikimedia.org/wiki/File:20200801_021556_things_places_IMG_7366.jpg), an iPhone X photo with EXIF orientation 6 | Choi Kwang-mo |
| `images/screenshot.png` | [Screenshot Arc Browser](https://commons.wikimedia.org/wiki/File:Screenshot_Arc_Browser.png) | Temaro |

## License

The scripts, pages and patches are released under the MIT license, see [LICENSE](LICENSE). The WordPress plugin is released under GPL-2.0-or-later, see its [readme](plugins/wasm-vips-nothreads-demo/readme.txt).

Third-party code keeps its own license:

| Code | License | Where |
|---|---|---|
| [wasm-vips](https://github.com/kleisauke/wasm-vips) | MIT | Built from source, bundled in the plugin worker |
| [libvips](https://github.com/libvips/libvips) | LGPL-2.1-or-later | Built from source, bundled in the plugin worker |
| [`@wordpress/vips` and `@wordpress/worker-threads`](https://github.com/WordPress/gutenberg) | GPL-2.0-or-later | Bundled in the plugin worker |
| [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker) 0.1.7 | MIT | `site/iso/coi-serviceworker.js` |
| Upstream patches by the wasm-vips author | Licenses of the projects they patch | `upstream/*.patch` |

🤖 Made with [Claude Code](https://claude.com/claude-code)
