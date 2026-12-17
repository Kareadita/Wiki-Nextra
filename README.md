# Kavita Wiki

The source of [wiki.kavitareader.com](https://wiki.kavitareader.com), the user guide for [Kavita](https://github.com/Kareadita/Kavita). It is built with [Nextra](https://nextra.site) and goes live a few minutes after a change lands on `main`.

## Run it locally

You need Node 20 or newer.

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # the full site in out/
```

## Contributing

Fixes, clearer wording, new screenshots and pages for new Kavita features are all welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request: it covers front matter, the sidebar, images and links.

To contribute to Kavita itself, see [How to Contribute](https://wiki.kavitareader.com/contributing/).

## Third-party apps and OPDS clients

The wiki is not a place to advertise apps. Please read this before opening a pull request that adds or promotes one.

### OPDS clients: not accepted

We no longer accept pull requests that add OPDS readers, OPDS devices or OPDS apps to the wiki. Kavita speaks standard OPDS, so any OPDS client works with it, and the [OPDS page](https://wiki.kavitareader.com/guides/features/opds/) explains how to connect one. Pull requests that add a new OPDS client will be closed without review.

### Apps built on the Kavita API: case by case

Apps that talk to Kavita through its API can be considered, as long as all of these are true:

- **It is free.** No paid version, subscription, in-app purchase or paywall in front of any Kavita feature. Paid apps will not be listed.
- **It is maintained.** It has a public repo or store page, a release in the last six months and a way to report bugs.
- **It works today.** It runs against the current Kavita release, and the page says which Kavita version you tested with.
- **You are the developer, or have their permission.**

Open an issue first and describe the app before writing a page. A pull request that adds an app without an agreed issue will be closed.

Kavita is building its own official apps, so the bar for listing outside clients will stay high.
