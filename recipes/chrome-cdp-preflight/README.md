# Check remote Chrome before a browser job

Run this check immediately before a test that attaches to an existing Chrome desktop. It separates a broken debugging connection from a failed browser test and reports whether Chrome answered a real protocol command.

## Prerequisites

- Dagu 2.13.0 or newer.
- Node.js 24.22.1 available on the Dagu worker PATH.
- Network access to a browser-level CDP endpoint from your desktop or browser provider. For Cloudbrowser, resume the intended browser and provision its secure CDP URL using the [Cloudbrowser connection guide](https://cloudbrowser.tv/docs/connections).

## Inputs and secrets

Set `CHROME_CDP_URL` in the Dagu process environment. Use the full `wss://` browser endpoint, including its path and any query string. The URL can grant browser control. Store it as a secret and avoid copying it into job arguments or logs.

## What it changes

The workflow opens a WebSocket, sends `Browser.getVersion`, prints the Chrome product and version, then disconnects. It opens no tabs and makes no browser lifecycle calls. A successful probe briefly counts as a client connection on services with idle-based pausing. Run it before jobs that already need the browser running.

## Verify

Run the workflow against a browser you have started and check for `"ready":true` and a Chrome version. Then run against the same URL while that browser is intentionally paused. The run should fail within the connection timeout and leave the browser paused.

## Recovery

Check that the browser was started, that the endpoint and its credential are still valid, and that the worker can reach it over TLS. Retry the workflow after fixing the connection.
