Welcome to **em**'s testing documentation. **em** is a powerful editor with precise behavior across platforms. Automated testing helps to maintain this precise behavior, prevents regressions, makes refactoring easier, and facilitates code reviews. But you already knew that.

Read below to learn about what testing frameworks and platforms we use. You can find tests spread throughout the project in `__test__` directories, per Jest convention.

# Run the tests

```sh
npm run test          # normal tests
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

Use the lowest level that is sufficient for your test case. If your test case does not require a DOM, use a unit test. If it requires a DOM but is not a browser or device-specific issue, use an RTL test. Higher level tests may provide a more realistic testing environment, but they are slower and, in the case of webdriverio on browserstack, cost per minute of usage.

### 1. Unit Tests

Basic unit tests are great for testing pure functions directly.

Related tests: `reducers`, `selectors`, `util`

### 2. Store Tests

Some tests require dispatching Redux actions but do not need a DOM. You can use the helpers `createTestStore` and `executeShortcut` to operate directly on a Redux store, then make assertions about `store.getState()`. Normally you should not use this level of testing, though it is useful for testing shortcuts independently from the user's device.

Related tests: `action-creators`, `shortcuts`

### 3. DOM Tests

Anything that tests a rendered component requires a DOM. If there are no browser or device quirks, you can get away with testing against an emulated DOM (`jsdom`) which is cheaper and faster than a real browser.

There are two types of DOM tests:

- [Enzyme](https://github.com/enzymejs/enzyme) (*DEPRECATED*)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) (RTL)

Related tests: `components`

### 4. E2E Tests

E2E, or End-to-End, tests involve running a real browser or device and controlling it with an automation driver. You can perform common user actions like touch, click, and type. These tests are the slowest and most expensive to run.

- [puppeteer](https://pptr.dev/) (Chrome)
- *[webdriverio](https://webdriver.io/) (Mobile devices)

*Requires a browserstack account.

To run WebdriverIO tests, add `BROWSERSTACK_USERNAME=your_username` and `BROWSERSTACK_ACCESS_KEY=your_access_key` to `.env.test.local` in the project root and run `npm run test:e2e:ios`.

Related tests: `e2e`