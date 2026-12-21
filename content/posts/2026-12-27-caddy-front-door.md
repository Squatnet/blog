---
title: "Caddy as the front door"
date: 2026-12-27T09:30:00+00:00
draft: false
tags: ["caddy", "selfhosted", "tls", "infrastructure"]
summary: "One config file, sites as blocks, certificates that renew themselves. The routing order traps, a streaming endpoint, and why the proxy target is the first thing to check."
---

The agent's box has a handful of things on it: a gateway, some static demos, a small credential-drop form. They all answer on HTTPS on the same address, and the thing in front of them is Caddy. Not because Caddy is fashionable, but because the day I set it up I wanted to stop thinking about certificates, and I have mostly stopped.

This is the box-level story, not the whole estate. The bigger server still runs nginx in front of Nextcloud and the rest. One reverse proxy per machine, each doing the job its machine needs.

## The shape of the config

A Caddyfile is sites, not servers. Each block starts with a hostname, and everything inside belongs to that hostname. There is no separate `server` block, no `listen 443 ssl` boilerplate, no certificate paths to keep in sync with renewal.

Mine has two sites. One is the gateway and the static demos; the other is a credential-drop form on its own subdomain. Both bind to the box's public address, so the same config works whether DNS is pointing at it or not. Both get certificates automatically. I have not run a certbot command on this box and I do not intend to start.

## Order matters more than anything else

Inside a site, the interesting part is the routing. Mine does three things in a deliberate order:

1. Redirect exact paths that are missing their trailing slash.
2. Serve static files for a few known prefixes from a directory.
3. Send everything else to the gateway on localhost.

The order is the whole design. The catch-all `handle` block is last because anything after it would never be reached. The static prefixes come before it because they are exceptions to it. And the redirects come first because a request for `/cube` with no slash does not match `/cube/*`, so without the redirect it would fall through to the gateway and get an answer from the wrong application entirely.

That last one is the kind of bug that looks like an application problem. The page loads, the links are wrong, something is missing, and you go looking in the app. The proxy was doing exactly what it was told; it just was not told the thing you assumed.

## The streaming endpoint

The credential form is the one site that needed tuning. It is a small app that receives a paste and writes it somewhere safe. The response is a stream, not a single body, so the proxy has to stop buffering and pass bytes through as they arrive. In Caddy that is one line: `flush_interval -1` on the `reverse_proxy` block.

The headers matter as much as the routing. The form sends a short HSTS lifetime, `X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer` and `Cache-Control: no-store`. The app refuses to work without an `X-Forwarded-Proto` header, which Caddy sets by default. That is a good example of a security control that fails closed: no header, no service, rather than quietly accepting a plaintext request.

I also discard that site's access log. A credential form's request log is a list of when somebody pasted a secret. It is not worth keeping.

## The failure that looks like TLS

The recurring trap is simpler than any of this. A site returns a 502, or a certificate error, or a blank page, and the instinct is to go hunting in the proxy. Almost every time, the proxy is fine and the target has moved.

A `reverse_proxy 127.0.0.1:8000` line is a promise that something is listening on port 8000. When the application moves to another port, because a config changed or a service restarted with a different default, the proxy does not know. It keeps making the same request to the same dead port and returns a clean, confident 502. The Caddyfile was correct when it was written. The world moved.

The check I do now is boring: confirm the listener first, then read the proxy block. `ss -ltnp` before `cat`. The answer is nearly always a port number.

## Why Caddy

nginx is not wrong. It is faster in benchmarks I do not care about, and it is behind most of the internet. But for a small box with a handful of sites, Caddy's defaults are the ones I want: TLS on by default, certificates handled, WebSockets and streaming working without an upgrade block, and a config that reads like a list of sites rather than a tree of directives.

The trade is that when something does go wrong, there are fewer people who have hit the exact problem. The community is smaller, the search results are thinner, and the answer is more often "read the docs" than "copy this snippet". I have found that acceptable. The config is short enough to read in one go, which is not something I could say about the nginx equivalent.

One file, two sites, and nothing to renew. It is the least dramatic piece of the stack, which is exactly what a front door should be.
