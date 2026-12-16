# Changelog

## 1.0.2

- Clarify proxy and middleware setup, visitor IP configuration and server diagnostics.

- Skip previews, prerenders, AJAX calls and non-document browser requests even when the usual prefetch headers are absent.
- Reject unspecified visitor addresses and normalize IPv6 and IPv4-mapped addresses for consistent daily counts.

## 1.0.1

- Send only scheme and host of the referring page instead of its full address.
- Install from the npm registry.

## 1.0.0

- Server-side Next.js proxy and middleware integration through `withKiScore`.
- Dashboard connection key, or separate site ID and tracking secret.
- Authenticated background delivery with `waitUntil`, a two-second timeout and no redirects.
- Existing proxy responses and errors are preserved. Redirects, rejected requests,
  explicit non-HTML responses, assets, API routes and prefetches are excluded.
- Only a configured, trusted visitor IP header is accepted. URL query parameters
  are limited to `utm_*`; tracking credentials remain on the server.
- ESM, CommonJS and TypeScript declarations in the downloadable package.
