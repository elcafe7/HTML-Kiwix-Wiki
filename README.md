# HTML-Kiwix-Wiki

**Take Wikipedia offline with one HTML file and a ZIM archive.** No server, installation, account, or network connection is required to read.

[Download the reader](https://github.com/elcafe7/HTML-Kiwix-Wiki/raw/refs/heads/main/index.html) · [Get a Wikipedia ZIM](https://dumps.wikimedia.org/kiwix/zim/wikipedia/) · [Browser compatibility](#remembering-an-archive)

![A Wikipedia article and its infobox in the offline reader](docs/images/article.png)

A single HTML file for reading a local Kiwix ZIM archive in your browser. The reader runs offline: it needs no server, account, installation, or internet connection after you have the HTML file and an archive. The ZIM is read from disk in pieces; it is not uploaded or copied into browser storage.

## Get started

1. Download `index.html` and a compatible Wikipedia `.zim` archive (for example, a no-picture Wikipedia dump from [Wikimedia](https://dumps.wikimedia.org/kiwix/zim/wikipedia/). Downloading the archive requires internet access; reading it does not.
2. Open `index.html` in a modern desktop browser.
3. Select **Choose .zim file** and pick your archive, or drag the archive onto the page.
4. Search, open the main page, or choose a random article. To change archives, select **Open a different archive**.

The reader supports uncompressed and Zstandard-compressed clusters, and zlib clusters when the browser supports `DecompressionStream`. Other ZIM compression types are not supported. Archives and their content have their own licenses; see their source for details.

## Remembering an archive

Browsers do not allow a local HTML page to scan its own folder automatically or open an arbitrary path without your permission. In browsers that support the File System Access API, choosing an archive can save a *file handle* in browser storage. The reader may offer to reopen it later; the browser may ask you to grant access again. Choose a different archive at any time. Dragged files and the ordinary fallback file picker cannot be remembered this way. Private browsing, cleared site data, browser settings, moved files, and browser restrictions may prevent remembering.

Browser support for the file and directory pickers, checked November 2026:

| Desktop browser | File System Access API default | Remembering an archive |
| --- | --- | --- |
| Chrome | Supported by default | Available where file handles and browser storage work for the local page; permission may be requested again. |
| Microsoft Edge | Supported by default | Same as Chrome. |
| Brave | Disabled by default | Optional flag may enable it; see below. |
| Firefox | Local file/directory picker API not supported | Select or drop the archive each time. |
| Safari | Local file/directory picker API not supported | Select or drop the archive each time. |

These are API compatibility statements, not a guarantee that reopening works in every browser version or `file://` configuration. The complete reader and remembered-file flow should be tested on each supported browser before release. Browser support can change.

### Optional: enable the API in Brave

1. Enter `brave://flags/#file-system-access-api` in Brave's address bar.
2. Set **File System Access API** to **Enabled**, then relaunch Brave.
3. Reopen the reader and select your archive using **Choose .zim file**. Look for the confirmation that it was remembered, then reload to check.

This experimental browser-wide setting also makes the API available to websites. Sites must still ask you to choose files or folders and grant access; write access requires permission. If you prefer not to enable it, leave the flag at its default and select or drop the ZIM each time. Availability and behavior of experimental flags may change.

## Screenshots

![The reader home screen with a loaded archive](docs/images/home.png)

The article screenshot shows [Albert Einstein](https://en.wikipedia.org/wiki/Albert_Einstein), text by Wikipedia contributors, available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The linked article provides its authorship history. Wikipedia content and the reader have separate licenses.

## License and attribution

The reader is available under the [MIT License](LICENSE). It includes [fzstd](https://github.com/101arrowz/fzstd) 0.1.1, Copyright 2020 Arjun Barrett, under the MIT License; its complete notice is embedded in `index.html`. Wikipedia and Kiwix are trademarks of their respective owners. This independent project is not affiliated with or endorsed by Wikimedia or Kiwix.

## Sources and release checks

- [Web Platform DX: File system access browser support](https://web-platform-dx.github.io/web-features-explorer/features/file-system-access/)
- [Chrome Developers: File System Access API](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access)
- [Brave: deviations from Chromium](https://github.com/brave/brave-browser/wiki/Deviations-from-Chromium-%28features-we-disable-or-remove%29)
- [Brave issue discussing the optional flag](https://github.com/brave/brave-browser/issues/29411)

Before distribution, verify opening and searching an actual ZIM offline, reload and browser restart behavior, switching archives, and the fallback picker in each advertised browser. Confirm third-party license notices and archive redistribution rights for the release package.
