# dailyos-auth

One static page, `withings.html`, served by GitHub Pages at
`https://pelkazach.github.io/dailyos-auth/withings.html`. It is the redirect URL registered with Withings for a
personal, single-user app. Withings checks redirect URLs from the public internet, and the app itself lives only on
a private Tailscale network, so this page forwards the sign-in result to it:

- It reads `code`, `state` and `error` from its own query string and nothing else.
- It replaces itself with `https://mini-1.taile0ed28.ts.net:8443/oauth/withings/callback?...`, which only resolves
  and answers inside that private network. The app checks `state` server-side, once, against the browser that
  started the sign-in.
- The code lives 30 seconds, works once, and is useless without the client secret, which never leaves the app.

No secrets, no health data, no analytics, no third-party requests (a strict Content-Security-Policy allows only the
page's own inline script and style, pinned by hash).
