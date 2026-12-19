# oauth-site

Static sign-in callback pages, served by GitHub Pages at
<https://auth.ericmeyer.net>.

## united-mfb-sync

`https://auth.ericmeyer.net/united-mfb-sync/callback` is the redirect URI
registered for united-mfb-sync's MyFlightBook OAuth client. It passes the
query on unchanged:

- to `http://127.0.0.1:<port>/callback`, the CLI's listener, when the `state`
  is `cli.<port>.` followed by random characters (`auth -callback-via`);
- otherwise to `unitedmfbsync://oauth/callback`, the iOS app.

The pages keep nothing and send nothing anywhere else. An authorization code
is useless without its PKCE verifier, which never leaves the CLI or the phone.

