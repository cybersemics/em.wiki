You can find tests spread throughout the project in `__test__` directories, per Jest convention.

# Run the tests

```sh
npm run test          # unit and jsdom tests
npm run test:e2e      # puppeteer tests
npm run test:e2e:ios  # webdriverio tests (browserstack account required)
```

# Stack

- Github Actions
- Jest
- Enzyme (*DEPRECATED*)
- React Testing Library
- Puppeteer
- WebdriverIO

# Test Levels

The project has multiple "levels" of automated testing, from single function unit tests up to realistic end-to-end (E2E) tests that run tests against an actual device or browser.

Use the lowest level that is sufficient for your test case. If your test case does not require a DOM, use a unit test. If it requires a DOM but is not browser or device-specific, use an RTL test. Higher level tests may provide a more realistic testing environment, but they are slower and, in the case of webdriverio on browserstack, cost per minute of usage.

### 1. Unit Tests

Basic unit tests are great for testing pure functions directly.

Related tests: [reducers](https://github.com/cybersemics/em/tree/main/src/reducers/__tests__), [selectors](https://github.com/cybersemics/em/tree/main/src/selectors/__tests__), [util](https://github.com/cybersemics/em/tree/main/src/util/__tests__)

### 2. Store Tests

The shortcut tests require dispatching Redux actions but do not need a DOM. You can use the helpers `createTestStore` and `executeShortcut` to operate directly on a Redux store, then make assertions about `store.getState()`. This allows shortcuts to be tested independently of the user device.

Related tests: [shortcuts](https://github.com/cybersemics/em/tree/main/src/shortcuts/__tests__)

### 3. DOM Tests

Anything that tests a rendered component requires a DOM. If there are no browser or device quirks, you can get away with testing against an emulated DOM (`jsdom`) which is cheaper and faster than a real browser.

There are two types of DOM tests:

- [Enzyme](https://github.com/enzymejs/enzyme) (*DEPRECATED*)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) (RTL)

Related tests: [components](https://github.com/cybersemics/em/tree/main/src/components/__tests__)

### 4. E2E Tests

E2E, or End-to-End, tests involve running a real browser or device and controlling it with an automation driver. You can perform common user actions like touch, click, and type. These tests are the slowest and most expensive to run.

- [puppeteer](https://pptr.dev/) (Chrome)
- *[webdriverio](https://webdriver.io/) (Mobile devices)

*Requires a browserstack account.

To run WebdriverIO tests, add `BROWSERSTACK_USERNAME=your_username` and `BROWSERSTACK_ACCESS_KEY=your_access_key` to `.env.test.local` in the project root and run `npm run test:e2e:ios`.

Related tests: [e2e](https://github.com/cybersemics/em/tree/main/src/e2e)