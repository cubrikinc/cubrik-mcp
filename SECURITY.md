# Security

## Reporting a vulnerability

E-mail **security@cubrik.ai** (or help@cubrik.ai) with the details and, if you can, steps to
reproduce. Please do not open a public issue for a vulnerability. We answer within three working
days.

## How the connection is protected

- **OAuth 2.1 with PKCE (S256).** Apps register themselves (RFC 7591) or present a client metadata
  document; codes are only ever sent to callbacks on a fixed list (Claude, ChatGPT, the editors,
  the user's own machine) and are spent once.
- **Opaque tokens, stored hashed.** Access tokens last an hour; refresh tokens rotate on every use,
  and a reused one ends the whole connection.
- **Permissions chosen by the user** at sign-in: read, and manage agents. This version, listed in
  Claude's directory, never asks for the trading permission, and a tool needing a permission the
  connection lacks is refused.
- **No orders, no money movement.** No tool places, changes, closes or prepares an order, and none
  deposits, withdraws or transfers funds. Agents started from Claude only watch, report and alert.
- **Broker credentials never leave cubrik.** The AI app receives a cubrik token, not a broker key.
- **Instant revocation.** Disconnecting in cubrik → Settings → AI apps ends the connection at once.

This repository holds only configuration and skills (Markdown): no code that runs on your machine.
