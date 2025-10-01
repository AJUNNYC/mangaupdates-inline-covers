# MangaUpdates Inline Covers

A userscript that automatically displays manga/series cover images inline next to series links on MangaUpdates release pages.

![Version](https://img.shields.io/badge/version-2.2-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## Screenshots

![Demo](screenshots/demo.png)

## Features

- ✨ **Automatic Cover Display** - Fetches and displays cover images next to series links
- ⚡ **Fast Performance** - Parallel fetching with configurable concurrency limits
- 💾 **Persistent Caching** - Covers are cached in localStorage for instant loading
- 🔄 **Smart Updates** - Debounced mutation observer handles dynamic page updates
- 🛡️ **Error Handling** - Failed images are automatically retried on next load
- 🎨 **Clean Design** - Properly scaled images with subtle borders

## Installation

### Prerequisites

You need a userscript manager extension installed in your browser:

- [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Firefox, Safari, Edge, Opera)
- [Greasemonkey](https://www.greasespot.net/) (Firefox)
- [Violentmonkey](https://violentmonkey.github.io/) (Chrome, Firefox, Edge)

### Install Steps

1. Install one of the userscript managers above
2. Click on the raw userscript file: [mangaupdates-inline-covers.user.js](https://raw.githubusercontent.com/AJUNNYC/mangaupdates-inline-covers/main/mangaupdates-inline-covers.user.js)
3. Your userscript manager should prompt you to install it
4. Navigate to [MangaUpdates Releases](https://www.mangaupdates.com/releases) and enjoy!

## Usage

Once installed, the script works automatically:

1. Visit any releases page on MangaUpdates (e.g., `https://www.mangaupdates.com/releases`)
2. Cover images will appear inline next to each series link
3. Cached covers load instantly; new covers are fetched automatically
4. The cache persists across browser sessions

## Configuration

You can customize the script by editing these constants at the top of the file:

```javascript
/** @const {number} Maximum height for cover images in pixels */
const MAX_IMAGE_HEIGHT = 200;

/** @const {number} Number of concurrent fetch requests allowed */
const CONCURRENCY_LIMIT = 8;

/** @const {number} Debounce delay for mutation observer in milliseconds */
const DEBOUNCE_DELAY = 100;
```

### Configuration Options

| Constant | Default | Description |
|----------|---------|-------------|
| `MAX_IMAGE_HEIGHT` | 200 | Maximum height of cover images in pixels |
| `CONCURRENCY_LIMIT` | 8 | Number of covers to fetch simultaneously |
| `DEBOUNCE_DELAY` | 100 | Delay in ms before processing DOM changes |

## How It Works

1. **Initial Load**: Scans the page for series links matching `a[title="Click for Series Info"]`
2. **Cache Check**: Immediately displays covers from localStorage cache
3. **Fetching**: Fetches missing covers in parallel batches
4. **Caching**: Stores newly fetched covers in localStorage
5. **Observation**: Watches for page updates (pagination, filtering) and processes new links

## Performance

- **Cached covers**: Load instantly (0ms delay)
- **Uncached covers**: Fetched in parallel batches of 8
- **Memory efficient**: Only stores URLs in cache, not image data
- **Smart debouncing**: Prevents excessive processing during rapid DOM changes

## Troubleshooting

### Images don't show up

1. Check browser console for errors (F12)
2. Verify localStorage is enabled in your browser
3. Try clearing the cache by incrementing `CURRENT_VERSION` in the script

### Duplicate images appear

This should be fixed in v2.2+, but if it occurs:
1. Refresh the page
2. Check if another script is conflicting
3. Report the issue with browser/version info

### Performance issues

If the page feels slow:
1. Reduce `CONCURRENCY_LIMIT` (try 4 or 6)
2. Increase `DEBOUNCE_DELAY` (try 200 or 300)
3. Clear your cache: `localStorage.removeItem('mangaupdates_coverCache')`

## Browser Compatibility

Tested and working on:

- ✅ Chrome/Chromium 90+
- ✅ Firefox 88+
- ✅ Edge 90+
- ✅ Safari 14+
- ✅ Opera 76+

## Development

### Repository Structure

```
mangaupdates-inline-covers/
├── README.md                              # Documentation
├── mangaupdates-inline-covers.user.js    # The userscript
└── screenshots/
    └── demo.png                          # Demo screenshot
```

### Building

No build step required - it's a single JavaScript file!

### Code Structure

The userscript is organized into clear sections:

```
mangaupdates-inline-covers.user.js
├── Constants          # Configuration values
├── Cache Management   # localStorage persistence
├── Cover Fetching     # Async fetch logic
├── DOM Manipulation   # Image insertion
├── Link Processing    # Batch processing
└── Initialization     # Setup and observers
```

### Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

```
MIT License

Copyright (c) 2025 Antonio Jun

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Acknowledgments

- [MangaUpdates](https://www.mangaupdates.com/) for their excellent manga database
- Userscript community for tools and inspiration

## Support

If you encounter any issues or have suggestions:

1. Check the [Issues](https://github.com/AJUNNYC/mangaupdates-inline-covers/issues) page
2. Create a new issue with:
   - Browser and version
   - Userscript manager and version
   - Console errors (if any)
   - Steps to reproduce

---

**Enjoy your enhanced MangaUpdates experience! 📚✨**