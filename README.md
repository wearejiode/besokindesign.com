# Bee So Kind

**Current website:** [beesokinddesign.com](https://beesokinddesign.com/)  
**Source:** [wearejiode/besokindesign.com](https://github.com/wearejiode/besokindesign.com)

Bee So Kind is Jacob Fahrnbach’s independent website-design venture. This repository contains an early static landing page for the venture’s own website.

## Included here

- A typographic HTML/CSS landing page.
- Bee artwork and a favicon.
- Email contact links.
- Cloudflare static-asset deployment configuration.

The files in this repository are a small landing-page implementation. The current public website may include later work maintained separately.

## Preview locally

Serve the `public/` directory with a local HTTP server, for example:

```bash
python3 -m http.server 8080 --directory public
```

Open `http://localhost:8080/`. Google Fonts are loaded from their external stylesheet.

## Deployment

`wrangler.jsonc` contains the Cloudflare hosting configuration. The existing `npm run deploy` script invokes `wrangler deploy`; it does not run a site-generation step.

## Related work and contact

[Jiode](https://jiode.one/) · [Projects](https://jiode.one/projects/) · [Jiode Journal](https://blog.jiode.one/)  
[Jacob Fahrnbach](https://jiode.one/jacob/) · [love@jiode.one](mailto:love@jiode.one)
