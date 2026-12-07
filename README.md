# Aesir Slack OAuth callback

This public GitHub Pages site hosts only the static PKCE callback page used by Aesir desktop. It contains no Slack app secret or user token. The page validates the one-time OAuth state and returns the response to Aesir on the same computer through loopback.

The maintained copy lives in the Aesir repository at `scripts/slack-callback-site/slack/callback/index.html`.
