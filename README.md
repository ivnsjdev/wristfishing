# wristfishing

The public support and privacy site for **WristFishing**, served by GitHub Pages from
`docs/` on `main`.

```
https://ivnsjdev.github.io/wristfishing/            landing page
https://ivnsjdev.github.io/wristfishing/privacy/    privacy policy — App Store Connect, App Information
https://ivnsjdev.github.io/wristfishing/support/    support and FAQ — App Store Connect, version page
```

Every URL ends in a trailing slash, because `privacy/index.md` is served at `/privacy/`
and a request without the slash may 404. Both URLs are also compiled into the app, in
`WristFishing/App/SupportContact.swift` of the app repo (`wristfishing`), where Guideline
5.1.1(i) requires the policy to be reachable from inside it — so once a build ships
carrying one, it must never 404 again.

This repo holds the site only; the app's source lives elsewhere and is not tracked here.
This is the only copy of the pages.

The pages are written from the app's own source: every sentence is a claim about the
binary. Re-verify them whenever WristFishing gains an SDK, a permission, a stored key,
networking, or an in-app purchase — see the `ivan-app-store-pages` skill.
