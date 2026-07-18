# puppeteer-stealth-launcher

A lightweight utility to launch a stealthy [Puppeteer](https://pptr.dev) browser instance, pre-configured with evasions and adblocking capabilities.

It uses the following plugins out of the box:
- [@zorilla/puppeteer-extra-plugin-adblocker](https://github.com/zorillajs/zorilla/blob/main/packages/puppeteer-extra-plugin-adblocker)
- [@zorilla/puppeteer-extra-plugin-stealth](https://github.com/zorillajs/zorilla/blob/main/packages/puppeteer-extra-plugin-stealth)

## ⚙️ Installation

You can install the package using your favorite package manager:

```sh
# npm
npm install puppeteer-stealth-launcher

# yarn
yarn add puppeteer-stealth-launcher

# pnpm
pnpm add puppeteer-stealth-launcher
```

> **Note:** Depending on your setup, you might also need to install the browser runtime:
> `npx puppeteer browsers install chrome`

## 📖 Usage

```ts
import launchBrowser from 'puppeteer-stealth-launcher'

// Launch the browser instance (Promise-based)
const browser = await launchBrowser({
  headless: false, // Default is false
  args: ['--start-maximized'] // Additional launch arguments
  hide: false // Disable hide browser window
  filters: [
    '||example.com^', // block example.com
    '@@||example.com/allow', // except for this specific path
    'https://raw.githubusercontent.com/easylist/easylist/master/easylist/easylist_adservers.txt'
  ]
})

const page = await browser.newPage()
await page.goto('https://bot.sannysoft.com')

// Test stealth mode
await page.screenshot({ path: 'stealth-test.png', fullPage: true })

await browser.close()
```

## 🛠️ Options

The `launchBrowser(options)` function accepts an optional configuration object combining standard Puppeteer [LaunchOptions](https://pptr.dev/browsers-api/browsers.launchoptions).

Default values:

- `headless` *(boolean)*: Whether to run the browser in headless mode. Default to `false`.
- `hide` *(boolean)*: Use argument `--window-position=-2400,-2400` to move the browser window off-screen and avoid user interaction. Default to `true`.
- `args` *(string[])*: Additional command line arguments to pass to the browser instance. Default to essential arguments:
  - `--no-sandbox`
  - `--disable-setuid-sandbox`
  - `--disable-search-engine-choice-screen`
  - `--disable-dev-shm-usage`
- `filters` *(string[])*: An array of custom adblocker filter URLs. These are merged with the default tracker and annoyance blocklists. _Note: Browser instances are fully isolated, meaning you can safely launch multiple browsers with different filters simultaneously without conflicts._

| Option | Type | Default | Description
| - | - | - | -
| `headless` | `boolean` | `false` | Whether to run the browser in headless mode.
| `hide` | `boolean` | `true` | Appends `--window-position=-2400,-2400` to move the browser window off-screen, preventing user interaction while remaining non-headless.
| `filters` | `string[]` | `undefined` | An array of custom adblocker filter URLs or raw syntax rules. These are merged with the default tracker/annoyance blocklists. _Instances are fully isolated, allowing different filters across concurrent browsers._
| `args` | `string[]` | * | Additional command line arguments. Defaults to:<br>- `--no-sandbox`<br>- `--disable-setuid-sandbox`<br>- `--disable-search-engine-choice-screen`<br>- `--disable-dev-shm-usage`

> \* Any other valid Puppeteer `LaunchOptions` passed to the function will be forwarded directly to the browser instance.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
