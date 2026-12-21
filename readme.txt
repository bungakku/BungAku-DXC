=== BungAku-DXC ===

Contributors: Biswajit Thokchom
Tags: docx, html, word, office, paste, converter, bungaku
Requires at least: 5.0
Tested up to: 6.9.4
Stable tag: 1.2.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Author URL:  https://github.com/bungakku

Convert .docx documents to clean, semantic HTML – paste from Word, Google Docs, or LibreOffice without the mess.

== Description ==

BungAku-DXC is designed to convert .docx documents, such as those created by Microsoft Word, Google Docs and LibreOffice, and convert them to HTML. It aims to produce simple and clean HTML by using semantic information in the document, and ignoring other details. For instance, It converts any paragraph with the style `Heading1` to `h1` elements, rather than attempting to exactly copy the styling (font, text size, colour, etc.) of the heading. This allows you to paste from Word documents easily.

**Perfect for:**  
- Importing Word documents into the WordPress editor  
- Converting Google Docs exports  
- Batch‑processing .docx files (via the meta box)

**Key Features:**

- **Headings** – mapped to `h1`–`h6`  
- **Lists** – ordered and unordered, nested up to 5 levels  
- **Tables** – with `thead` and `tbody`  
- **Quotes** – Word's `Quote` / `Intense Quote` styles map to native `<blockquote>`  
- **Footnotes & Endnotes** – preserved as ordered lists  
- **Images** – uploaded to the WordPress media library, with alt text, `wp-image-*` classes, and float-based text wrap (`alignleft`/`alignright`/`aligncenter`) carried over from the document's own layout  
- **Text formatting** – bold, italic, underline, strikethrough, highlight (`<mark>`), subscript, superscript  
- **Tab stops** – kept as real tab whitespace (not collapsed at the left edge, and not a fixed-width approximation)  
- **Hyperlinks** – internal and external, with target frames  
- **Checkboxes** – converted to `<input type="checkbox">`  
- **Symbols & dingbats** – converted to Unicode equivalents  
- **Style maps** – fully customisable (see below)  
- **Gutenberg & Classic Editor** – both supported  
- **CKEditor & TinyMCE** – supported



**Configuration:**

Advanced users can define a global JavaScript function `BUNGAKU_DXC_OPTIONS` to pass custom options to the mec.js library. This function receives the `mec` object as an argument, enabling you to use its transforms and utilities.

**GitHub Repository:**

The plugin source code is available on GitHub:  
[https://github.com/bungakku/BungAku-DXC](https://github.com/bungakku/BungAku-DXC)  
We welcome issues, pull requests, and contributions.

== Installation ==

1. Upload the `bungaku-dxc` folder to the `/wp-content/plugins/` directory, or install directly from the WordPress plugin repository.
2. Activate the plugin through the "Plugins" menu in WordPress.
3. When editing any post or page, look for the "BungAku-DXC" meta box (usually below the editor).
4. Select a `.docx` file, preview the conversion (Visual and Raw HTML tabs), and click "Insert into editor".

Tip: If you don't see the meta box, check **Screen Options** at the top of the edit screen and ensure "BungAku-DXC" is checked.

== Frequently Asked Questions ==

= Can I use this with the Gutenberg editor? =

Yes – the plugin automatically detects Gutenberg and inserts the generated HTML as a Classic block (`core/freeform`).

= How are images handled? =

Images are extracted from the .docx, uploaded to your WordPress media library, and inserted with the correct `src` and `wp-image-*` class. Alt text from the document is preserved. If the image was floated with text wrapping on to one side in Word, it's inserted with WordPress's own `alignleft`/`alignright`/`aligncenter` class so your theme wraps the surrounding text the same way.

= What about footnotes and endnotes? =

They are converted to ordered lists (`<ol>`) with back‑links, placed after the main content.

= Can I map my own styles? =

Absolutely – use embedded style maps (see above) or define a custom global `BUNGAKU_DXC_OPTIONS` to override the default mapping.

= Does it support tables with merged cells? =

Yes – the converter handles `colspan` and `rowspan` correctly.

= Is there a limit on file size? =

The plugin uses the browser's File API, so it's limited by the user's browser and server upload limits. For very large files, you may need to adjust your PHP `upload_max_filesize` and `post_max_size`.

= Where can I report bugs or request features? =

Please use the [GitHub issue tracker](https://github.com/bungakku/BungAku-DXC/issues).

== Changelog ==

= v1.2.2 =
License and attribution cleanup.
* Fixed the conflicting license statements: the plugin header now declares GPLv2 or later (with the GPL-2.0 license URI), matching this readme, and the license text ships in `LICENSE`. `README.md` now has a License section.
* Added `THIRD_PARTY_NOTICES.txt` with the copyright notices and license texts for the bundled third-party code, including the Mammoth.js BSD-2-Clause attribution for the bundled conversion engine, and corrected the license labels in the Credits section (lop, option and dingbat-to-unicode are BSD-2-Clause; ieee754 is BSD-3-Clause; JSZip is used under its MIT option).
* No functional, conversion or output changes.

= v1.2.1 =
Maintenance release.
* Fixed: a document with a picture anchored with text wrapping (Word's Wrap Text -> Square, Tight or Through) and positioned by a numeric offset (Position -> More Layout Options -> absolute position) could not be converted at all - the whole import stopped with a script error instead of showing the preview. Such an anchor has no alignment element, and the picture reader asked the empty fallback element for its text. The fallback now returns an empty string like a childless element, so the picture is imported without a float class (the same result as any anchor with no alignment) and the rest of the document converts normally. Anchors that use an alignment keep their `alignleft`/`alignright`/`aligncenter` class, and all other documents convert exactly as before.
* Fixed: a one-click update from the GitHub release could unpack into a new folder named after the repository and commit (`bungakku-BungAku-DXC-<sha>`) instead of replacing the `bungaku-dxc/` folder, leaving the old version active. An update now always lands in `bungaku-dxc/`, and stops with an error if the folder cannot be renamed.

= v1.2.0 =
Rename release.
* Renamed from MEC Docx Converter to BungAku-DXC. The plugin folder and main file are now `bungaku-dxc` / `bungaku-dxc.php`, so WordPress treats it as a new plugin: deactivate and delete the old "MEC DOCX CONVERTER", then install this one fresh. Clean break: no migration code and no legacy aliases.
* Renamed the global JavaScript options hook `MEC_OPTIONS` to `BUNGAKU_DXC_OPTIONS`. Update any custom snippet that defines it.
* Renamed all internal prefixes, asset handles and file names to `bungaku_dxc_` / `bungaku-dxc-`. The GitHub update check now targets `bungakku/BungAku-DXC`.
* No functional or output changes to the conversion engine.

= v1.1.1 =
Maintenance release.
* Fixed internal version-string drift: the plugin header correctly read 1.1.0, but four other version references (the admin CSS enqueue cache-bust parameter, both JS enqueue cache-bust parameters, and the GitHub updater's fallback default) had been left at 1.1.1 from an internal build and were never brought back down to match. All version strings are now consistent at 1.1.1.
* No functional or output changes to the conversion engine itself; this release only corrects asset cache-busting and update-check metadata.

= v1.1.0 =
Layout-fidelity release.
* Tab characters (`w:tab`) no longer collapse into a single space in the rendered page. Multiple tab-stopped words on one line (e.g. `TIME = 3 HOURS  [tabs]  FULL MARK = 100`) were being crushed together at the left edge, because HTML collapses runs of literal tab/space whitespace by default. Tabs are now rendered with non-collapsing spacing so the intended separation survives.
* Images anchored with text-wrap in Word (`wp:anchor` + wrap-square/tight/through, aligned left or right) are now inserted with WordPress's native `alignleft`/`alignright`/`aligncenter` class, so the surrounding paragraph text wraps around the image as it did in the source document. Inline images and images set to "top and bottom" wrapping are unaffected.
Correctness patch.
* Fixed: images anchored with text-wrap in Word were still being inserted without their `alignleft`/`alignright`/`aligncenter` class. The class was computed correctly and even showed up in the plugin's own Preview tab, but the actual "Insert into editor" step built its own attributes for the uploaded media (`src`, `wp-image-*`) as a separate object that was merged in afterwards, silently overwriting the alignment class rather than combining with it. Both classes are now combined so the published post wraps text around the image exactly as it did in v1.1.0's Preview.
* Hardened tab-stop handling: tabs are now kept as a real tab character wrapped in `white-space: pre`, rather than a fixed-width non-breaking-space substitute. This is closer to the source document's actual semantics and is more resistant to rich-text editors renormalizing plain whitespace text on a later manual edit.

= v1.0.0 =
First stable release.
* Semantic docx-to-HTML conversion: Word styles (Heading 1-6, lists, tables, footnotes/endnotes, Quote/Intense Quote) map to their native HTML equivalents (`h1`-`h6`, `ul`/`ol`, `table`, `blockquote`, etc.) instead of copying inline presentation (fonts, sizes, colors, alignment), which are stripped by default.
* Underline and highlighted text are preserved as `<u>` and `<mark>` — these two rich-text marks were previously dropped even though bold, italic, and strikethrough converted correctly.
* Fixed a bundling issue where the converter's internal module references were not resolved, preventing the preview and "Insert into editor" features from working.
* Please read the [installation instructions](#installation) carefully.

== Credits ==

Developed by: Biswajit Thokchom

This plugin bundles the following open-source libraries in `bungaku-dxc-editor.js`:

* [Mammoth.js](https://github.com/mwilliamson/mammoth.js) — the `.docx` conversion engine, bundled under the internal name `mec`. (c) 2013 Michael Williamson. BSD 2-Clause.
* [JSZip](https://stuk.github.io/jszip/) — reads the `.docx` file's zip container. (c) 2009-2016 Stuart Knightley, David Duponchel, Franz Buchinger and António Afonso. MIT (chosen from its MIT/GPLv3 dual license).
* [pako](https://github.com/nodeca/pako) — compression, embedded in JSZip's browser build. (c) 2014-2017 Vitaly Puzrin and Andrei Tuputcyn. MIT.
* lie, immediate, setimmediate and readable-stream — promise, scheduling and stream helpers embedded in JSZip's browser build. MIT.
* [@xmldom/xmldom](https://github.com/xmldom/xmldom) — parses the underlying OOXML part files. (c) Christopher J. Brody, @jindw and contributors. MIT.
* [Bluebird](http://bluebirdjs.com/) — promise implementation used throughout the conversion pipeline. (c) 2013-2018 Petka Antonov. MIT.
* [Underscore.js](https://underscorejs.org/) — utility functions used throughout. (c) 2009-2026 Jeremy Ashkenas, Julian Gonggrijp, and DocumentCloud and Investigative Reporters & Editors. MIT.
* [lop](https://github.com/mwilliamson/lop) — parses the style-map syntax (e.g. `p[style-name='Foo'] => h1`). (c) 2013 Michael Williamson. BSD 2-Clause.
* [option](https://github.com/mwilliamson/node-options) — option type used by lop. (c) 2013 Michael Williamson. BSD 2-Clause.
* [dingbat-to-unicode](https://github.com/mwilliamson/dingbat-to-unicode) — converts Word's Wingdings/Symbol dingbat characters to their Unicode equivalents. (c) 2021 Michael Williamson. BSD 2-Clause.
* [xmlbuilder-js](https://github.com/oozcitak/xmlbuilder-js) — builds XML for the embedded style-map feature. (c) 2013 Ozgur Ozcitak. MIT.
* [slug](https://github.com/dodo/node-slug) — generates clean filenames for uploaded images. (c) 2014 dodo. MIT.
* [buffer](https://github.com/feross/buffer) — Node.js `Buffer` API polyfill for the browser. (c) Feross Aboukhadijeh and contributors. MIT.
* [base64-js](https://github.com/beatgammit/base64-js) — base64 helpers used by `buffer`. (c) 2014 Jameson Little. MIT.
* [ieee754](https://github.com/feross/ieee754) — IEEE-754 helpers used by `buffer`. (c) 2008 Fair Oaks Labs, Inc. BSD 3-Clause.
* process — Node.js `process` shim. (c) 2013 Roman Shtylman. MIT.

The full copyright notices and license texts are in `THIRD_PARTY_NOTICES.txt`.