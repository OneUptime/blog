# How to Mask Sensitive Fields in Synthetic Monitor Failure Screenshots

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Synthetic Monitoring, Playwright, Security, Observability, OneUptime

Description: Mask passwords, tokens, billing inputs, and PII in Playwright and OneUptime synthetic monitor failure screenshots using locators, CSS style rules, and custom fixtures.

A synthetic browser check fails halfway through checkout or right after an SSO redirect. The page stalls on a `502 Bad Gateway` banner, your assertion times out, and the monitor attaches a failure screenshot to the incident. Within seconds, that PNG is sitting in Slack, PagerDuty, email alerts, an S3 artifact bucket, and sometimes a status page. Right in the middle of the frame sit an API key, an MFA setup code, a customer email address, or a partially filled billing form.

Most teams assume Playwright's built-in failure screenshots can accept a global `mask` list, or they drop a single `page.screenshot()` call into a `catch` block without testing what happens across Shadow DOM, cross-origin iframes, or hard timeouts.

This guide shows how Playwright's masking internals actually work, why automatic `screenshot: 'only-on-failure'` cannot mask fields natively, and how to build reliable, defense-in-depth failure screenshot redaction for both OneUptime Synthetic Monitors and standalone Playwright Test runners.

> Behavior in this guide was verified against **Playwright 1.63.0** (live-tested locally in Chromium build 1243, matching OneUptime Probe's Playwright runtime) and pinned upstream source for **Playwright v1.65.2** and **OneUptime 18.3.0**.

## Why Automatic Failure Screenshots Leak Secrets

Failure screenshots leak sensitive fields through two distinct gaps: one in Playwright Test's built-in artifact recorder, and one in how synthetic monitor runners handle unhandled timeouts and incident fan-out.

### 1. Playwright Test's `only-on-failure` Does Not Support `mask`

In `@playwright/test`, enabling `use: { screenshot: 'only-on-failure' }` in `playwright.config.ts` does not allow passing `mask`, `maskColor`, or `style`. Feature request [`microsoft/playwright#20375`](https://github.com/microsoft/playwright/issues/20375) asked to add masking support to automatic screenshots; it was closed in November 2023 without implementation.

In Playwright `v1.65.2` (`packages/playwright/types/test.d.ts`), the `use.screenshot` option type is strictly restricted to:

```typescript
export type ScreenshotMode = 'off' | 'on' | 'only-on-failure' | 'on-first-failure';

// Inside PlaywrightWorkerOptions:
screenshot: ScreenshotMode | (
  { mode: ScreenshotMode } & Pick<PageScreenshotOptions, 'fullPage' | 'omitBackground'>
);
```

Inside `ArtifactsRecorder` (`packages/playwright/src/index.ts`), the built-in recorder invokes `page.screenshot({ ...screenshotOptions, timeout: 5000, path, caret: 'initial' })` with no locator masks and no redaction stylesheet. Even if you bypassed TypeScript, `mask` requires live `Locator` instances bound to a runtime `Page`, not static config strings.

### 2. OneUptime Timeout Fallbacks and Notification Fan-Out

In [OneUptime Synthetic Monitors](https://oneuptime.com/docs/en/monitor/synthetic-monitor), scripts run inside an isolated browser worker with pre-declared `page` and `screenshots` globals. Assigning `screenshots['step'] = await page.screenshot(...)` preserves that image even when a later step throws.

Two operational traps still cause leaks if you do not plan for them:

- **Hard script timeout captures are unmasked:** When a monitor hits the 60-second script deadline (`PROBE_SYNTHETIC_MONITOR_SCRIPT_TIMEOUT_IN_MS`), OneUptime's `PlaywrightCapabilityBroker.captureTimedOutPages()` takes a fallback screenshot (`timed-out-page`, `timed-out-page-2`, etc.) of every open page using plain `page.screenshot({ timeout })` with no `mask` list.
- **Incident templates fan images out widely:** Embedding `{{syntheticResponses[0].screenshots.failure}}` inside a Markdown image in an [incident or alert template](https://oneuptime.com/docs/en/monitor/incident-alert-templating) renders that image on the incident page, in email notifications, in Slack and Microsoft Teams messages, and on any status page showing the incident.

```mermaid
flowchart TD
    A["Synthetic step fails (timeout, 502, assertion)"] --> B{"Capture path?"}
    B -->|"Playwright use: only-on-failure"| C["ArtifactsRecorder calls page.screenshot without mask"]
    B -->|"OneUptime 60s hard script timeout"| D["Probe captureTimedOutPages captures unmasked timed-out-page"]
    B -->|"Controlled masked failure handler"| E["Short step timeout throws into catch or fixture"]
    C --> F["Unmasked PNG leaks PII to CI, Slack, email, status page"]
    D --> F
    E --> G["Scrub dynamic text nodes in failure path"]
    G --> H["Call page.screenshot with visible mask locators and CSS style"]
    H --> I["Attach redacted screenshot to screenshots map or testInfo"]
```

## How Playwright Masks Screenshots Under the Hood

Knowing how `page.screenshot()` implements `mask`, `maskColor`, and `style` in `packages/playwright-core/src/server/screenshotter.ts` and `packages/injected/src/highlight.ts` explains every edge case you will hit in production:

1. **`style` runs first across all frames and open Shadow DOM:** `inPagePrepareForScreenshots()` walks `document` and every open `ShadowRoot` (`node.shadowRoot`), appends a temporary `<style>` tag to each root across every frame via `safeNonStallingEvaluateInAllFrames()`, and removes it inside a `finally` block after capture.
2. **`mask` draws top-layer boxes over bounding rects:** `_maskElements()` resolves each locator with `strict: false` via `callOnSelector()`, calls `injected.addMaskedElements(elements, color)`, creates a `<x-pw-glass popover="manual">` overlay, reads each element's `getBoundingClientRect()`, and paints solid `<x-pw-highlight>` rectangles (default `#FF00FF`, customized with `maskColor`). Highlights are hidden again immediately after capture.
3. **The page DOM is restored after `mask` and `style`:** Neither `mask` nor `style` permanently mutates the page, so you can safely capture masked checkpoints mid-journey without breaking later interactions.

| Mechanism | Scope | Mutates Live DOM | Pierces Open Shadow DOM | Pierces Closed Shadow DOM | Cross-Origin Iframes | Supported in OneUptime |
| --- | --- | --- | --- | --- | --- | --- |
| `mask: [page.locator(...)]` | Main frame elements | No (temporary overlay) | Yes | No (mask host element instead) | No (use `iframe` host or explicit `frameLocator`) | Yes (viewport only) |
| `style: "..."` | All frames and open shadow roots | No (temporary `<style>`) | Yes | No | Yes (matching inner selectors only) | Yes |
| `mask: [page.locator('iframe')]` | Entire iframe bounding box | No (temporary overlay) | N/A | N/A | Yes (covers entire frame blindly) | Yes |
| Failure-path `page.evaluate()` text scrub | Text nodes and input values in main frame | Yes (run only on failure) | Optional (recurse `shadowRoot`) | No | No (blocked by browser SOP) | Yes |

## Pattern 1: Masked Failure Screenshots in OneUptime Synthetic Monitors

OneUptime's `PlaywrightCapabilityBroker` (`OneUptime 18.3.0`) recursively deserializes `Locator` descriptors inside options objects, so `page.screenshot({ mask, maskColor, style })` works natively in OneUptime Synthetic Monitor scripts.

Keep four OneUptime-specific rules in mind:

- **Assign to the pre-declared `screenshots` object:** Do not declare `const screenshots = {}` or rely on the legacy `return { data, screenshots }` shape. The legacy return payload is lost when a script throws; assignments to the pre-declared `screenshots` global are kept on both success and failure.
- **Do not pass `fullPage: true` or `path`:** OneUptime's capability broker explicitly rejects `fullPage: true` (`Full-page screenshots are not available.`) and host filesystem paths (`cannot use host paths`) for sandbox isolation. Capture viewport screenshots, and consider `type: 'jpeg', quality: 80` to stay well under OneUptime's 10 MB per-screenshot limit and 2 MB email image cap.
- **Keep step timeouts well under 60 seconds:** Call `await page.setDefaultTimeout(10000)` and `await page.setDefaultNavigationTimeout(15000)` (in OneUptime's browser-worker sandbox, both methods are async RPC calls) so a slow page throws cleanly into your `catch` block instead of hitting the 60-second probe deadline and triggering an unmasked `timed-out-page` capture.
- **Store credentials in Monitor Secrets:** Never hardcode credentials or log substituted values. See [OneUptime Monitor Secrets](https://oneuptime.com/docs/en/monitor/monitor-secrets) and our walkthrough on [monitoring an SSO login flow in OneUptime](https://oneuptime.com/blog/post/2026-09-06-oneuptime-monitor-sso-login/view).

```mermaid
sequenceDiagram
    participant P as OneUptime Probe
    participant W as Browser Worker Script
    participant A as Target Web App
    participant I as Incident and Channels

    P->>W: Start run (60s hard timeout, secrets injected)
    W->>W: Set step timeout to 10s (well below 60s)
    W->>A: Navigate and sign in with dedicated test account
    A-->>W: Checkout page renders with token and payment iframe
    W->>A: Wait for #order-confirmation (10s timeout)
    A--xW: TimeoutError after 10s
    W->>W: Enter catch block before hard 60s deadline
    W->>W: Scrub unclassed email/token text nodes on page
    W->>W: page.screenshot with visible masks, iframe masks, and CSS style
    W->>P: Store redacted JPEG in screenshots["failure-state"]
    W--xP: Rethrow sanitized error (no secrets in message)
    P->>I: Open incident with redacted failure-state image
```

Here is a complete OneUptime Synthetic Monitor script using resilient selectors, CSS defense in depth, failure-path text redaction, and safe error handling:

```javascript
// OneUptime Synthetic Monitor script (Chromium / Firefox)
// Uses pre-declared globals: page, screenshots, browserType, screenSizeType

const SENSITIVE_SELECTORS = [
  'input[type="password"]',
  'input[autocomplete*="cc-"]',
  'input[autocomplete="one-time-code"]',
  'input[name*="token" i]',
  'input[name*="secret" i]',
  'input[name*="ssn" i]',
  '[data-sensitive]',
  '[data-mask]',
  '[data-testid="api-key-value"]',
  '[data-testid="billing-card-summary"]',
  // Mask third-party payment and SSO iframes as solid blocks from the parent page
  'iframe[src*="stripe.com"]',
  'iframe[src*="adyen.com"]',
  'iframe[src*="braintreegateway.com"]',
  'iframe[data-sensitive-frame]',
  // Mask custom elements that use closed Shadow DOM by their host tag
  'secure-card-widget',
];

const REDACTION_CSS = `
  input[type="password"],
  input[autocomplete*="cc-"],
  input[autocomplete="one-time-code"],
  [data-sensitive],
  [data-mask] {
    color: transparent !important;
    text-shadow: none !important;
    background: #111827 !important;
    caret-color: transparent !important;
  }
`;

async function scrubSensitiveDomForFailure(targetPage) {
  await targetPage.evaluate(() => {
    const patterns = [
      /[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g,
      /\b(?:sk|pk|rk)_(?:live|test)_[A-Za-z0-9]{16,}\b/g,
      /\bBearer\s+[A-Za-z0-9\-._~+/]+=*/gi,
      /\beyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\b/g,
      /\b(?:\d[ -]*?){13,19}\b/g,
    ];
    const skippedTags = new Set(['SCRIPT', 'STYLE', 'NOSCRIPT']);

    const scrubRoot = (root) => {
      const walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT);
      let node;
      while ((node = walker.nextNode())) {
        if (node.parentElement && skippedTags.has(node.parentElement.tagName)) {
          continue;
        }
        let text = node.nodeValue || '';
        let changed = false;
        for (const regex of patterns) {
          const next = text.replace(regex, '[REDACTED]');
          if (next !== text) {
            text = next;
            changed = true;
          }
        }
        if (changed) {
          node.nodeValue = text;
        }
      }

      // Clear sensitive input values in case a field is type="text"
      const sensitiveInputs = root.querySelectorAll(
        'input[type="password"], input[autocomplete*="cc-"], input[autocomplete="one-time-code"], input[name*="token" i], input[name*="secret" i], input[name*="ssn" i], input[data-sensitive], input[data-mask], textarea[data-sensitive], textarea[data-mask]'
      );
      for (const input of sensitiveInputs) {
        input.value = '';
      }

      // Recurse into open shadow roots
      const elements = root.querySelectorAll('*');
      for (const el of elements) {
        if (el.shadowRoot) {
          scrubRoot(el.shadowRoot);
        }
      }
    };

    if (document.body) {
      scrubRoot(document.body);
    }
  });
}

function sanitizeErrorMessage(err) {
  const raw = err && err.message ? String(err.message) : String(err);
  return raw
    .replace(/https?:\/\/[^\s"'<>]+/gi, (match) => {
      try {
        const parsed = new URL(match);
        return `${parsed.origin}${parsed.pathname}${parsed.search ? '?[REDACTED]' : ''}`;
      } catch {
        return '[REDACTED_URL]';
      }
    })
    .replace(/\bBearer\s+[A-Za-z0-9\-._~+/]+=*/gi, 'Bearer [REDACTED]')
    .replace(/\b(?:sk|pk|rk)_(?:live|test)_[A-Za-z0-9]{16,}\b/g, '[REDACTED]')
    .replace(/\beyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\b/g, '[REDACTED]')
    .replace(/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g, '[REDACTED]');
}

async function captureMaskedScreenshot(targetPage, options = {}) {
  const { extraSelectors = [], isFailure = false } = options;

  if (isFailure) {
    // Only mutate text nodes when the check is already failing
    await scrubSensitiveDomForFailure(targetPage).catch(() => {});
  }

  const allSelectors = [...SENSITIVE_SELECTORS, ...extraSelectors];
  const mask = allSelectors.map((selector) =>
    targetPage.locator(selector).filter({ visible: true })
  );

  return await targetPage.screenshot({
    type: 'jpeg',
    quality: 80,
    mask,
    maskColor: '#111827',
    style: REDACTION_CSS,
    animations: 'disabled',
    timeout: 5000,
  });
}

// Bound step timeouts well below the 60s probe script limit so failures land in catch.
// In OneUptime's browser worker, these are async RPC calls.
await page.setDefaultTimeout(10000);
await page.setDefaultNavigationTimeout(15000);

const username = '{{monitorSecrets.SyntheticEmail}}';
const password = '{{monitorSecrets.SyntheticPassword}}';
let currentStep = 'load-login';

try {
  await page.goto('https://app.example.com/login', { waitUntil: 'domcontentloaded' });

  currentStep = 'submit-login';
  await page.getByLabel('Email').fill(username);
  await page.getByLabel('Password').fill(password);
  await page.getByRole('button', { name: 'Sign in' }).click();

  currentStep = 'wait-dashboard';
  await page.waitForSelector('[data-testid="dashboard-ready"]');
  screenshots['dashboard'] = await captureMaskedScreenshot(page);

  currentStep = 'verify-checkout';
  await page.goto('https://app.example.com/checkout/sandbox', { waitUntil: 'domcontentloaded' });
  await page.waitForSelector('[data-testid="checkout-summary"]');
  screenshots['checkout-ready'] = await captureMaskedScreenshot(page);

  return {
    data: {
      status: 'ok',
      browser: browserType,
      screen: screenSizeType,
    },
  };
} catch (error) {
  if (!page.isClosed()) {
    try {
      screenshots['failure-state'] = await captureMaskedScreenshot(page, {
        isFailure: true,
      });
    } catch (screenshotError) {
      const msg =
        screenshotError && screenshotError.message
          ? screenshotError.message
          : String(screenshotError);
      console.error(`Masked failure screenshot failed: ${msg}`);
    }
  }

  // Log pathname only; never log full query strings or substituted secret values
  let safeLocation = 'unknown';
  try {
    const parsed = new URL(page.url());
    safeLocation = `${parsed.origin}${parsed.pathname}`;
  } catch {
    // Ignore malformed URLs such as about:blank
  }

  console.error(`Step "${currentStep}" failed on ${safeLocation}`);
  throw new Error(`Synthetic step "${currentStep}" failed: ${sanitizeErrorMessage(error)}`);
}
```

When configuring the incident description template in OneUptime, reference your explicitly masked screenshot name (`failure-state`) rather than `timed-out-page`:

```text
Synthetic check failed on {{syntheticResponses[0].browserType}} ({{syntheticResponses[0].screenSizeType}}).

Error: {{syntheticResponses[0].scriptError}}

![Redacted failure state](data:image/jpeg;base64,{{syntheticResponses[0].screenshots.failure-state}})
```

Remember that any incident linked to a public status page also displays its description. Keep failure screenshots inside internal alert descriptions or private status pages unless every pixel on the page is verified safe for public viewing.

## Pattern 2: Replacing `screenshot: 'only-on-failure'` in Playwright Test

If you run synthetic checks as standalone `@playwright/test` suites (for example, inside Kubernetes CronJobs, CI runners, or an [air-gapped synthetic browser runner](https://oneuptime.com/blog/post/2026-11-20-synthetic-browser-monitoring-air-gapped-network/view)), disable Playwright's unmasked automatic screenshots and replace them with an automatic test fixture.

First, turn off built-in unmasked capture in `playwright.config.ts`:

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './checks',
  timeout: 45_000,
  retries: 1,
  use: {
    // Disabled because built-in screenshots cannot accept `mask` (issue #20375)
    screenshot: 'off',
    // Traces and videos capture unmasked DOM snapshots and frames
    trace: 'off',
    video: 'off',
  },
});
```

Next, create a shared fixture in `fixtures/masked-check.ts` that intercepts every failed test, iterates over every open page in `context.pages()` (including SSO popups), scrubs text nodes, applies both `mask` and `style`, writes the PNG to `testInfo.outputPath(...)`, and attaches it to the test report:

```typescript
// fixtures/masked-check.ts
import { test as base, expect, type Page } from '@playwright/test';

export const DEFAULT_MASK_SELECTORS = [
  'input[type="password"]',
  'input[autocomplete*="cc-"]',
  'input[autocomplete="one-time-code"]',
  '[data-sensitive]',
  '[data-mask]',
  'iframe[src*="stripe.com"]',
  'iframe[src*="adyen.com"]',
  'iframe[data-sensitive-frame]',
  'secure-card-widget',
];

const MASK_COLOR = '#111827';

const REDACTION_STYLE = `
  input[type="password"],
  input[autocomplete*="cc-"],
  input[autocomplete="one-time-code"],
  [data-sensitive],
  [data-mask] {
    color: transparent !important;
    text-shadow: none !important;
    background: #111827 !important;
    caret-color: transparent !important;
  }
`;

async function redactDynamicTextNodes(page: Page): Promise<void> {
  await page.evaluate(() => {
    const patterns = [
      /[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g,
      /\b(?:sk|pk|rk)_(?:live|test)_[A-Za-z0-9]{16,}\b/g,
      /\bBearer\s+[A-Za-z0-9\-._~+/]+=*/gi,
      /\beyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\b/g,
    ];
    const skippedTags = new Set(['SCRIPT', 'STYLE', 'NOSCRIPT']);

    const scrubRoot = (root: ParentNode): void => {
      const walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT);
      let node: Node | null;
      while ((node = walker.nextNode())) {
        if (node.parentElement && skippedTags.has(node.parentElement.tagName)) {
          continue;
        }
        let text = node.nodeValue || '';
        let changed = false;
        for (const re of patterns) {
          const next = text.replace(re, '[REDACTED]');
          if (next !== text) {
            text = next;
            changed = true;
          }
        }
        if (changed) {
          node.nodeValue = text;
        }
      }

      const sensitiveInputs = root.querySelectorAll<HTMLInputElement | HTMLTextAreaElement>(
        'input[type="password"], input[autocomplete*="cc-"], input[autocomplete="one-time-code"], input[data-sensitive], input[data-mask], textarea[data-sensitive], textarea[data-mask]'
      );
      for (const input of sensitiveInputs) {
        input.value = '';
      }

      for (const el of root.querySelectorAll('*')) {
        if (el.shadowRoot) {
          scrubRoot(el.shadowRoot);
        }
      }
    };

    if (document.body) {
      scrubRoot(document.body);
    }
  });
}

type MaskedFixtures = {
  extraMaskSelectors: string[];
  autoMaskedFailureScreenshot: void;
};

export const test = base.extend<MaskedFixtures>({
  extraMaskSelectors: [[], { option: true }],

  autoMaskedFailureScreenshot: [
    async ({ context, extraMaskSelectors }, use, testInfo) => {
      await use();

      const failed = testInfo.status !== testInfo.expectedStatus || testInfo.errors.length > 0;
      if (!failed) {
        return;
      }

      const selectors = [...DEFAULT_MASK_SELECTORS, ...extraMaskSelectors];
      const openPages = context.pages().filter((p) => !p.isClosed());

      for (let i = 0; i < openPages.length; i++) {
        const currentPage = openPages[i];
        try {
          await redactDynamicTextNodes(currentPage).catch(() => {});

          const mask = selectors.map((sel) =>
            currentPage.locator(sel).filter({ visible: true })
          );

          const fileName =
            openPages.length === 1
              ? 'failure-screenshot-masked.png'
              : `failure-screenshot-masked-page-${i + 1}.png`;
          const screenshotPath = testInfo.outputPath(fileName);

          await currentPage.screenshot({
            path: screenshotPath,
            mask,
            maskColor: MASK_COLOR,
            style: REDACTION_STYLE,
            animations: 'disabled',
            timeout: 5000,
          });

          await testInfo.attach(fileName.replace(/\.png$/, ''), {
            path: screenshotPath,
            contentType: 'image/png',
          });
        } catch (err) {
          // Do not mask the primary test failure if the browser page already crashed
          console.error(`Failed to capture masked failure screenshot for page ${i + 1}:`, err);
        }
      }
    },
    { auto: true },
  ],
});

export { expect };
```

Notice why we write to `path: testInfo.outputPath(fileName)` and pass `{ path: screenshotPath }` to `testInfo.attach(...)`: if you pass only `{ body: buffer }`, Playwright keeps the PNG in memory for reporters rather than writing a top-level `.png` file inside `test-results/`. Passing `path` guarantees both HTML/JSON reporters and downstream CI uploaders see the redacted PNG file.

Tests import `test` and `expect` from `fixtures/masked-check.ts` and can add journey-specific selectors per file with `test.use(...)`:

```typescript
// checks/checkout.spec.ts
import { test, expect } from '../fixtures/masked-check';

test.use({
  extraMaskSelectors: ['[data-testid="promo-code-input"]', '.invoice-tax-id'],
});

test('checkout page loads payment summary', async ({ page }) => {
  await page.goto('https://app.example.com/checkout/sandbox');
  await expect(page.getByTestId('order-confirmation')).toBeVisible({ timeout: 10_000 });
});
```

If your synthetic journey restores authenticated state before hitting protected pages, combine this fixture with the origin-guarded approach in [How to Restore Session Storage for Playwright Synthetic Checks](https://oneuptime.com/blog/post/2026-11-15-how-to-restore-session-storage-for-playwright-synthetic-checks/view).

## Pattern 3: Defense in Depth for Edge Cases (Shadow DOM, Iframes, Overflow)

A single `mask` array is fragile on real production pages: a frontend deploy renames a class, a payment provider renders inside two separate iframes, or an error toast injects an email address as a plain text node. Treat redaction as five layered defenses rather than a single selector list:

```mermaid
flowchart LR
    L1["Layer 1: Dedicated synthetic account with dummy data"] --> L2["Layer 2: Failure-path text-node and input scrub"]
    L2 --> L3["Layer 3: Temporary CSS style across frames and open shadow roots"]
    L3 --> L4["Layer 4: Visible mask locators plus iframe and closed-shadow hosts"]
    L4 --> L5["Layer 5: Artifact and log hygiene (strip error-context.md, trace, HAR)"]
```

### Live-Verified Edge-Case Matrix

Every row below was verified locally in Chromium 1243 (Playwright 1.63.0) by rendering red text (`#ee0000`) inside sensitive regions and inspecting output PNG pixels directly:

| Edge Case | What Happens by Default | Observed Pixel Result | Safe Production Fix |
| --- | --- | --- | --- |
| Missing selector on an error page (e.g. `#billing-card` absent on a 502 page) | `screenshotter.ts` runs `callOnSelector(..., { strict: false })` | Does not throw; skips missing locator cleanly | Safe to keep one shared global selector list across all pages |
| One selector matching multiple elements (`[data-sensitive]`) | All matched elements are passed to `addMaskedElements()` | 100% of matching elements masked | Use semantic attributes (`[data-sensitive]`, `[data-mask]`) broadly |
| Invisible element (`visibility: hidden`) | Still has a non-zero `getBoundingClientRect()` and gets painted with `maskColor` | Solid `#111827` block drawn over empty space | Append `.filter({ visible: true })` to mask locators |
| Open Shadow DOM (`attachShadow({ mode: 'open' })`) | Both `page.locator(...)` and `style` walk open shadow roots automatically | 100% masked (`0` leaked red pixels) | Standard `mask` + `style` cover open Shadow DOM |
| Closed Shadow DOM (`attachShadow({ mode: 'closed' })`) | `node.shadowRoot` is `null`; neither `mask` inner selectors nor `style` can penetrate | **961 red pixels leaked** unmasked | Mask the custom element host tag itself (e.g. `page.locator('secure-card-widget')`) |
| Main-page locator vs cross-origin `iframe` | `page.locator('[data-sensitive]')` queries only the main document | **766 red pixels leaked** inside cross-origin iframe | Mask the `<iframe>` host element in the parent page (`page.locator('iframe[src*="stripe"]')`) |
| Generic `page.frameLocator('iframe').locator(...)` when 2+ iframes exist | Does **not** throw; enters only the first matching iframe | Frame 1 masked (`#111827`), **Frame 2 completely unmasked** | Never use an unspecific `frameLocator('iframe')` in `mask`; mask `page.locator('iframe')` host elements, target each frame with a unique ID, and layer `style` |
| Element scrolled outside an `overflow: auto` container | `x-pw-glass` popover paints at raw `getBoundingClientRect()` coordinates | Mask rectangle painted **outside** the scroll container over unrelated UI | Use `style` (`color: transparent !important; background: #111827 !important;`) for scrollable lists, or mask the scroll container |
| `fullPage: true` with below-the-fold sensitive elements | Works in standalone Playwright (`y = 1320` masked at 100%); rejected in OneUptime | 100% masked in standalone Playwright | Use `fullPage: true` only in standalone Playwright; keep viewport captures in OneUptime |

That seventh row is one of the easiest ways to introduce a silent security regression. Modern payment forms (Stripe Elements, Adyen Drop-in) routinely split card number, expiration date, and CVC into separate `<iframe>` elements. Calling `page.frameLocator('iframe').locator('input')` inside `mask` does not raise a strict-mode error - it silently masks only the first iframe and leaves every remaining iframe exposed. Always mask the `<iframe>` host elements themselves (`page.locator('iframe[src*="stripe"], iframe[data-sensitive-frame]')`) when you do not want vendor DOM changes or multi-iframe layouts to leak card data.

## Automated CI Verification: Proving Your Masks Leave Zero Leaked Pixels

Do not wait for a production outage to discover that a frontend refactor dropped `data-sensitive` or switched a widget to a closed shadow root. Add a small CI check that renders a high-contrast sentinel color (`#ee0000`) inside every sensitive region, triggers a failure capture, and asserts that zero sentinel pixels survive inside the PNG.

```javascript
// scripts/verify-mask-coverage.mjs
import { chromium } from '@playwright/test';
import { PNG } from 'pngjs';

const MASK_HEX = '#111827';
const MASK_RGB = [0x11, 0x18, 0x27];

function auditBoxPixels(pngBuffer, box) {
  const png = PNG.sync.read(pngBuffer);
  // Inset 2px to avoid border antialiasing artifacts
  const x0 = Math.max(0, Math.ceil(box.x) + 2);
  const y0 = Math.max(0, Math.ceil(box.y) + 2);
  const x1 = Math.min(png.width - 1, Math.floor(box.x + box.width) - 2);
  const y1 = Math.min(png.height - 1, Math.floor(box.y + box.height) - 2);

  let total = 0;
  let masked = 0;
  let leakedRed = 0;

  for (let y = y0; y <= y1; y++) {
    for (let x = x0; x <= x1; x++) {
      const idx = (png.width * y + x) << 2;
      const r = png.data[idx];
      const g = png.data[idx + 1];
      const b = png.data[idx + 2];
      total++;
      if (r === MASK_RGB[0] && g === MASK_RGB[1] && b === MASK_RGB[2]) {
        masked++;
      }
      if (r > 180 && g < 80 && b < 80) {
        leakedRed++;
      }
    }
  }

  return { total, masked, leakedRed, coverage: total ? masked / total : 0 };
}

const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: 1280, height: 720 } });

await page.setContent(`
  <body style="margin:0;padding:16px;background:#fff;font:bold 20px monospace;">
    <h1>Checkout Failure Simulation</h1>
    <div id="token" data-sensitive style="width:240px;height:40px;color:#e00;">sk_live_secret_token_999</div>
    <div id="status">Payment Gateway 502</div>
  </body>
`);

const tokenBox = await page.locator('#token').boundingBox();
const screenshot = await page.screenshot({
  mask: [page.locator('[data-sensitive]').filter({ visible: true })],
  maskColor: MASK_HEX,
  animations: 'disabled',
});

const audit = auditBoxPixels(screenshot, tokenBox);
console.log(audit);

await browser.close();

if (audit.leakedRed > 0 || audit.coverage < 1) {
  throw new Error(`Mask coverage check failed: ${JSON.stringify(audit)}`);
}
```

Running `node scripts/verify-mask-coverage.mjs` locally against Playwright 1.63.0 (Chromium 1243) prints:

```text
{ total: 8532, masked: 8532, leakedRed: 0, coverage: 1 }
```

Running the full Playwright Test fixture (`autoMaskedFailureScreenshot`) on the same failure page likewise yields `0` leaked red pixels across all `9,600` pixels (`240 x 40`) of the masked token container.

Wire this test into CI against your staging login error page, checkout 502 page, and a partially loaded DOM state so any selector drift fails the build before it reaches your monitoring probes.

## What `page.screenshot({ mask })` Does NOT Protect

Masking screenshots only redacts the pixels of that image. In real incidents, secrets frequently escape through sibling artifacts produced by the exact same failure:

| Leak Channel | Why It Leaks Even With Masked Screenshots | Concrete Mitigation |
| --- | --- | --- |
| Playwright Test `error-context.md` | Verified live in Playwright 1.63.0: even with `screenshot: 'off'`, `trace: 'off'`, `video: 'off'`, and `PLAYWRIGHT_NO_COPY_PROMPT=1`, a failed `expect(locator)` assertion still writes an unmasked YAML ARIA snapshot of the page (including visible secret text) to `test-results/.../error-context.md` | Exclude `error-context.md` from CI/S3/incident artifact uploads, or strip `error-context` attachments in a custom reporter before forwarding notifications |
| Playwright Trace (`trace.zip`) and Video (`video.webm`) | Traces record full unmasked DOM snapshots, request headers, and action frames; videos record every rendered pixel | Keep `trace: 'off'` and `video: 'off'` for production synthetic checks touching real secrets, or restrict them to short-lived, access-controlled internal storage |
| OneUptime `timed-out-page` fallback screenshot | Taken unmasked by the probe if the script exceeds the 60s hard timeout | Call `await page.setDefaultTimeout(10000)` and `await page.setDefaultNavigationTimeout(15000)` so failures enter `catch`; never embed `timed-out-page` in incident templates |
| Assertion errors and `console.log()` | Logging response payloads, OAuth callback URLs, or asserting directly on runtime tokens prints secrets into `scriptError` and `logMessages` (OneUptime auto-redacts static `{{monitorSecrets.*}}` values of 4+ chars, not runtime-issued tokens or PII, and standalone Playwright redacts neither) | Log status codes, step names, and key names only; sanitize thrown error messages and never log substituted `{{monitorSecrets.*}}` values |
| URLs with query strings and HAR files | OAuth callbacks (`?code=`, `?access_token=`) and magic links embed secrets in `page.url()` | Log only `${parsed.origin}${parsed.pathname}` without `.search`; disable HAR capture in production monitors |
| Over-privileged synthetic accounts | An admin synthetic user renders real customer records if redirected unexpectedly | Provision a dedicated least-privilege synthetic account with synthetic billing data and zero access to customer PII |

Here is what Playwright Test actually wrote into `test-results/.../error-context.md` during our live failure test, even while the masked PNG had `0` leaked pixels:

```yaml
- heading "Checkout" [level=1]
- text: sk_live_secret_token_999 Payment Gateway 502
```

If your pipeline uploads the entire `test-results/` directory to S3 or posts `error-context.md` into an incident ticket, restrict uploads to `**/failure-screenshot-masked*.png` rather than shipping raw Playwright directories.

## Production Rollout Checklist

1. **Mark sensitive fields once in the app:** Add a stable attribute like `data-sensitive` to tokens, billing summaries, PII blocks, and sensitive iframe wrappers so synthetic monitors do not chase generated CSS classes.
2. **Disable unmasked auto-capture:** Set `screenshot: 'off'`, `trace: 'off'`, and `video: 'off'` in Playwright Test configs, and keep OneUptime step timeouts well below the 60-second probe deadline so your `catch` block captures the masked screenshot before `timed-out-page` fires.
3. **Layer your redaction:** Combine `.filter({ visible: true })` `mask` locators, `iframe` and closed-Shadow-DOM host masks, CSS `style` injection, and failure-path text-node scrubbing.
4. **Test failure paths in CI:** Run a pixel-audit test against simulated login errors, checkout timeouts, and cross-origin iframes to confirm `0` leaked pixels.
5. **Audit downstream sinks:** Confirm incident templates only embed explicitly redacted screenshot names, exclude `error-context.md` from external uploads, and keep failure screenshots off public status pages.

## Official Documentation and References

- [Playwright `page.screenshot()` API documentation](https://playwright.dev/docs/api/class-page#page-screenshot)
- [Playwright GitHub issue #20375: `mask` option for automatic screenshots](https://github.com/microsoft/playwright/issues/20375)
- [Playwright `v1.65.2` `screenshotter.ts` implementation](https://github.com/microsoft/playwright/blob/v1.65.2/packages/playwright-core/src/server/screenshotter.ts)
- [Playwright `v1.65.2` `highlight.ts` mask overlay rendering](https://github.com/microsoft/playwright/blob/v1.65.2/packages/injected/src/highlight.ts)
- [Playwright `v1.65.2` `ArtifactsRecorder` in `packages/playwright/src/index.ts`](https://github.com/microsoft/playwright/blob/v1.65.2/packages/playwright/src/index.ts)
- [OneUptime Synthetic Monitor documentation](https://oneuptime.com/docs/en/monitor/synthetic-monitor)
- [OneUptime Incident and Alert Templating (showing screenshots)](https://oneuptime.com/docs/en/monitor/incident-alert-templating)
- [OneUptime `18.3.0` `PlaywrightCapabilityBroker.ts`](https://github.com/OneUptime/oneuptime/blob/18.3.0/packages/Probe/Utils/Monitors/SyntheticRuntime/PlaywrightCapabilityBroker.ts)
