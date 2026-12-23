# Mobile Automation: Belajar Bareng Android App

End-to-end tests for the **Belajar Bareng** Android app (built with Flutter, package `com.example.belajar_bareng`) with **WebdriverIO**, **Appium** (UiAutomator2) and **Mocha**, reported with **Allure**.

| | |
| --- | --- |
| **App under test** | Belajar Bareng (Flutter, Android, Supabase backend) |
| **Stack** | Node.js (ESM), WebdriverIO 9, Appium 2 with UiAutomator2, Mocha, Allure Report |
| **Design** | Page Object Model, Allure steps and screenshots on every test, credentials in `.env` |

## Test cases

| ID | Scenario | Expected result |
| --- | --- | --- |
| TC-LOGIN-001 | Log in with a registered account | Snackbar **"Login berhasil"** (login successful) is shown |
| TC-LOGIN-002 | Log in with a wrong password | An error message is shown and the user stays on the login page |
| TC-POST-001 | Log in, then create a feed post with a random caption | Snackbar **"Post berhasil"** (post successful) is shown and the caption appears in the feed |

## Evidence

| Login success | Wrong password | Post created | Caption in feed |
| --- | --- | --- | --- |
| ![Login success](evidence/01_login_berhasil.png) | ![Wrong password](evidence/02_login_gagal.png) | ![Post created](evidence/03_post_berhasil.png) | ![Caption in feed](evidence/04_caption_di_feed.png) |

Screenshots are saved to `evidence/` during each run and attached to the Allure report.

## Project structure

```
MobileAutomation/
├── wdio.conf.js               # WebdriverIO, Appium service and Allure settings
├── config.js                  # Constants and values read from .env
├── test/
│   ├── pageobjects/           # base.page.js, login.page.js, home.page.js
│   ├── specs/                 # login.spec.js, post.spec.js
│   └── helpers/               # Allure step helper, random caption generator
├── evidence/                  # Screenshots from test runs
└── app/                       # Put the APK here (not committed)
```

## How to run

### Requirements

- Node.js 18.20 or newer (20 or 22 recommended)
- Android SDK with an emulator, or an Android phone with USB debugging. Check with `adb devices`.
- Java JDK 11 or newer, for the Allure command line

### Setup

```bash
npm ci
npm run setup:driver          # install the Appium UiAutomator2 driver (once)

cp .env.example .env          # Windows: copy .env.example .env
```

Then fill in `.env`:

- `TEST_EMAIL` and `TEST_PASSWORD`: an account that is already registered in the app
- Optional: `DEVICE_NAME` and `APP_PATH` (default `app/app-release.apk`)

Put the APK at `app/app-release.apk`.

### Run the tests

Start the emulator or connect the phone, then:

```bash
npm test               # all tests
npm run test:login     # login tests only
npm run test:post      # feed post test only
```

WebdriverIO starts Appium automatically. TC-POST-001 creates one real post in the backend per run.

### Allure report

```bash
npm run report:serve                          # build the report and open it
npm run report:generate && npm run report:open
```

## Troubleshooting

- **Login page not found**: the app may have opened on another screen. Check the element in Appium Inspector and update the selector in `test/pageobjects/login.page.js`.
- **Snackbar not detected**: snackbars disappear after a few seconds. Check the text (content-desc or text) in Appium Inspector and update `MSG_LOGIN_SUCCESS` in `config.js`.
- **Appium session fails to start**: make sure the device shows in `adb devices`, the driver is installed (`npm run setup:driver`) and `DEVICE_NAME` is correct.
- **`allure` does not run**: make sure Java is installed (`java -version`).

## Related projects

- [API-Automation](https://github.com/dikaapd/API-Automation): API tests for the same Belajar Bareng platform
- [QA portfolio overview](https://github.com/dikaapd)
