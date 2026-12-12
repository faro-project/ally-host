# ally-host

What `ally.faro-project.org` serves. It is not a website.

Faro Ally's Android app shows its pages under the address `https://ally.faro-project.org` (see `docs/ALLY-APP.md` in the `faro` repository, "The address the pages have"). The app answers for that address itself and fetches nothing from here. This host exists for one file, which lets Android and password managers confirm that the address belongs to the app:

- `/.well-known/assetlinks.json`: the Digital Asset Links statement for the app.
- Every other path answers 404 with an empty body (`docs/404.html` is empty on purpose). Keep it that way: a WebSocket or a redirected request from the app to this host reaches this server, so it must do nothing.

GitHub Pages serves the `docs/` folder of `main`. This README is outside it, so it is not served.

## The statement is empty until there is a release key

`assetlinks.json` is `[]` today: it claims nothing, because the app's release signing certificate does not exist yet. When it does, replace the file with:

```json
[
  {
    "relation": [
      "delegate_permission/common.handle_all_urls",
      "delegate_permission/common.get_login_creds"
    ],
    "target": {
      "namespace": "android_app",
      "package_name": "org.faro_project.ally",
      "sha256_cert_fingerprints": ["<SHA-256 of the release signing certificate, as AA:BB:…>"]
    }
  }
]
```

Get the fingerprint with `keytool -list -v -keystore <release keystore>` or `apksigner verify --print-certs <the release apk>`. List only certificates the project holds: whoever holds a listed key can make an app that password managers treat as Faro Ally.

Check the result with Google's tester:
`https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://ally.faro-project.org&relation=delegate_permission/common.get_login_creds`

## DNS

`ally.faro-project.org` needs a `CNAME` record pointing to `faro-project.github.io`. `docs/CNAME` names the domain for GitHub Pages.
