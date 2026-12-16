# KIscore for Next.js

See which AI crawlers read your pages and which AI assistants send you visitors.
The package reports page requests in the background without adding scripts or cookies.

**Next.js 15 and 16 · Node.js or Edge · Server runtime required**

[Set up tracking](#setup) · [Einrichtung auf Deutsch](#schnellstart) · [Troubleshooting](#troubleshooting)

## Setup

### 1. Install the package

```bash
npm install next-ki-score
```

### 2. Connect your site

Select your project in KIscore, open [Settings → Traffic tracking](https://toolkit.kiscore.ai/dashboard/integration)
and choose **Next.js**. Copy the connection key to a private environment
variable on your host. For local development, use `.env.local`.

```dotenv
KISCORE_CONNECTION_KEY=your-site-id.your-tracking-secret
```

**On Vercel**, the package uses `x-real-ip` automatically. **On other hosts**,
also set `KISCORE_CLIENT_IP_HEADER` to the name of the header your proxy
overwrites with one visitor IP on each request. See [Visitor IP](#visitor-ip)
for examples. A missing or invalid IP prevents delivery.

Keep the key out of source control and variables starting with `NEXT_PUBLIC_`.

### 3. Enable tracking

Place one file next to `app` or `pages`, inside `src` if your project uses it.

| Next.js version | File |
| --- | --- |
| 16 | `proxy.ts` |
| 15 | `middleware.ts` |

```ts
import { withKiScore } from "next-ki-score"

export default withKiScore()
```

If the file already exists, [wrap your current handler](#existing-proxy-or-middleware)
and keep your matcher. Restart the server or redeploy after making changes.

### 4. Verify tracking

On a staging site connected to a test project, open a page in a browser and
append the following to its URL. If the URL already has a query, start with `&`.

```text
?utm_source=chatgpt.com&utm_campaign=kiscore-integration-test
```

This test counts as a ChatGPT visit in [Analytics → AI referrals](https://toolkit.kiscore.ai/dashboard/ai-referrals).
The same visitor counts once per day and source. Crawler requests appear
separately in [Analytics → AI crawlers](https://toolkit.kiscore.ai/dashboard/crawlers).

## Schnellstart

1. Installiere `next-ki-score` mit `npm install next-ki-score`.
2. Kopiere den Schlüssel unter [Einstellungen → Traffic-Tracking](https://toolkit.kiscore.ai/dashboard/integration) → **Next.js**. Speichere ihn als private Servervariable `KISCORE_CONNECTION_KEY`. Außerhalb von Vercel braucht das Paket zusätzlich `KISCORE_CLIENT_IP_HEADER`. Wähle einen Header, den dein Proxy mit genau einer Besucher-IP überschreibt.
3. Übernimm das [Codebeispiel](#3-enable-tracking) in `proxy.ts` (Next.js 16) oder `middleware.ts` (Next.js 15). Bei einer vorhandenen Datei umschließe deine Funktion mit `withKiScore(existingProxy)`. Starte die App neu oder veröffentliche die Änderungen.
4. Öffne auf einer Testwebsite im Browser eine Seite mit `?utm_source=chatgpt.com&utm_campaign=kiscore-integration-test`.
   Bei vorhandenen Parametern beginne mit `&`. Der Aufruf zählt unter **Analytics → KI-Verweise** als ChatGPT-Besuch, einmal je Besucher, Tag und Quelle. Crawler findest du unter **Analytics → KI-Crawler**.

## Existing proxy or middleware

Add the import to your existing file and wrap the handler with
`withKiScore`. Keep its authentication, redirects and matcher. For example, a
Next.js 16 proxy can guard account pages and report the remaining page views.

```ts
import { NextResponse } from "next/server"
import type { NextRequest } from "next/server"
import { withKiScore } from "next-ki-score"

export const proxy = withKiScore((request: NextRequest) => {
  if (!request.cookies.has("session") && request.nextUrl.pathname.startsWith("/account")) {
    return NextResponse.redirect(new URL("/login", request.url))
  }
  return NextResponse.next()
})

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
}
```

The wrapper skips redirects, errors and explicit non-HTML responses returned
by your proxy. A redirect target is reported when the browser
requests it. The wrapper cannot inspect the final page response when your
proxy continues or rewrites the request. Downstream errors and content types
are decided later by Next.js.

### Manual tracking

For custom routing, call `trackKiScore` directly instead of using the wrapper.

```ts
import { NextResponse } from "next/server"
import type { NextFetchEvent, NextRequest } from "next/server"
import { trackKiScore } from "next-ki-score"

export function proxy(request: NextRequest, event: NextFetchEvent) {
  trackKiScore(request, event)
  return NextResponse.next()
}
```

A `matcher` is optional. The package skips assets itself, but a matcher saves
your proxy from running on them at all. Next.js reads the matcher at build time,
so it has to be written in your own `proxy.ts`.

## Visitor IP

KIscore uses a daily hash to count a visitor once per source. It does not
store IP addresses for human visits. Crawler records include the IP address.
The proxy reads the visitor address from a header set by your host.

| Hosting | `KISCORE_CLIENT_IP_HEADER` |
| --- | --- |
| Vercel | Automatic (`x-real-ip`) |
| Netlify | `x-nf-client-connection-ip` |
| Cloudflare with direct access to the origin blocked | `cf-connecting-ip` |
| nginx setting `X-Real-IP` from `$remote_addr` | `x-real-ip` |

Only trust a header your proxy overwrites. A forwarded list such as
`x-forwarded-for` cannot identify a single visitor reliably.

## What is sent

For each eligible page view, the server sends one authenticated `POST` to
`https://api.kiscore.ai/track/<site-id>`. KIscore classifies the traffic and
keeps AI crawler requests and AI referrals. Other traffic is discarded.

| Field | Value |
| --- | --- |
| `url` | Page path and `utm_*` parameters, such as `/pricing?utm_source=chatgpt.com` |
| `user_agent` | Browser or crawler user agent |
| `referer` | Origin of the referring page, without the path or query |
| `ip` | A single IPv4 or IPv6 address |

The server sends the secret in `X-Kiscore-Tracking-Secret` and refuses
redirects. The page does not wait for delivery. The package uses
`waitUntil` with a two-second timeout by default.

The proxy skips non-GET requests, API routes, Next.js internals, common
assets, React Server Component requests and prefetches. Client navigation
does not count as a new document request. Static exports and pages served
entirely by an upstream CDN bypass the proxy.

> **Unreleased changes after 1.0.1**
>
> The development version also filters AJAX, previews and additional
> prefetch headers. It rejects unspecified IPs and normalizes equivalent
> IPv6 and IPv4-mapped addresses.

## Configuration

A connection key replaces separate environment credentials. Existing
`KISCORE_SITE_ID` and `KISCORE_TRACKING_SECRET` values still work when
no key is set. Explicit `siteId` and `trackingSecret` options override the
corresponding key parts. A malformed key stops delivery.

```ts
export default withKiScore({
  excludePaths: ["/admin/", "/preview/"],
  debug: true,
})
```

For an existing proxy, pass the options as the second argument to
`withKiScore(myProxy, options)`.

| Option | Environment variable | Default |
| --- | --- | --- |
| `connectionKey` | `KISCORE_CONNECTION_KEY` | Required unless using separate credentials |
| `siteId` | `KISCORE_SITE_ID` | From the connection key |
| `trackingSecret` | `KISCORE_TRACKING_SECRET` | From the connection key |
| `clientIpHeader` | `KISCORE_CLIENT_IP_HEADER` | Automatic on Vercel, required elsewhere |
| `apiEndpoint` | `KISCORE_API_ENDPOINT` | `https://api.kiscore.ai/track` |
| `enabled` | `KISCORE_ENABLED` | `true` |
| `debug` | `KISCORE_DEBUG` | `false` |
| `timeout` | — | `2000` ms |
| `excludePaths` | — | `[]` in addition to built-in exclusions |

## Troubleshooting

Set `KISCORE_DEBUG=true` temporarily and inspect your **server logs**.
Check that the connection key is available at runtime, the proxy runs on
the requested path and the configured header contains one valid IP.
A local `next dev` server usually has no proxy to set this header.

A successful HTTP response means KIscore processed the request. A new
analytics entry requires `tracked: true`. Ordinary traffic, excluded
visitor IPs and repeat visits can return `tracked: false`.

| HTTP status | What to check |
| --- | --- |
| 401 | Copy the full connection key for the selected project. |
| 403 | Check whether the plan includes AI traffic analytics. |
| 413 | A field exceeds its size limit. Check custom request data. |
| 422 | The report could not be processed or saved. Check the payload and account status. |
| 429 | The site exceeded 600 reports per minute. Wait for the next minute. |
| 500 | KIscore encountered an internal error. |

If you have an `error_id` from the API response, include it when contacting
support. Keep your connection key private.

## Development

```bash
bun install
bun run test        # unit tests
bun run test:e2e    # builds a Next.js 16 app with proxy.ts and checks what reaches a local collector
bun run typecheck
bun run build
bun run test:package # installs the archive in a clean npm consumer; checks Node ESM and CommonJS
```

`test:e2e` uses one small Next.js app and a local HTTP collector. It checks the
actual production proxy, authenticated reports, excluded requests and delivery
when the collector is slow or unavailable. It does not provision hosted
platforms. Hosted deployments still need a manual check of the trusted IP
header and the resulting traffic in KIscore.

## Releases

Run the checks above, then `npm pack --pack-destination /tmp`. The archive
contains the built ESM/CommonJS code, declarations, README and MIT license.
Tag the checked commit, publish the archive and its SHA-256 checksum on GitHub,
and keep the GitLab mirror on the same commit and tag. GitHub source archives
do not include the built `dist` directory. Install the `.tgz` release asset.

## License

MIT
