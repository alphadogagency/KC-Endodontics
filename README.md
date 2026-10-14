# Astro Starter Kit: Minimal

## Production deployment

Production is the existing Cloudflare Pages project `kc-endodontics`, which serves
`https://www.kcendodontics.com`. The GitHub repository is
`alphadogagency/KC-Endodontics`.

`.github/workflows/deploy-cloudflare-pages.yml` builds and deploys every push to
`main`. It can also be rerun from GitHub Actions using **Run workflow** on `main`.
The workflow checks Astro/TypeScript, builds with `npm run build:pages`, and uses
Wrangler to upload `dist` to the existing project. It does not depend on the old
Cloudflare Git integration. The normal `npm run build` additionally packages the
separate ChatGPT Sites worker; that packaging is not needed for Cloudflare Pages.

Deployment configuration is stored in GitHub Actions settings:

- Repository secret `CLOUDFLARE_API_TOKEN`: a Cloudflare token with only the
  account's **Cloudflare Pages: Edit** permission. Never commit the token.
- Repository variable `CLOUDFLARE_ACCOUNT_ID`: the agency Cloudflare account ID.

The account token is named **KC Endodontics GitHub Actions** and expires on
October 14, 2027. Replace the GitHub secret with a renewed token before then.

The deployment token is available only to the upload step, after the build and
checks. The workflow runs only on `main`, including manual runs. Disable the old
Cloudflare automatic Git builds when enabling this workflow to avoid duplicate
deployments. After pushing, check the **Deploy Cloudflare Pages** workflow and
verify the affected production URLs before reporting that changes are live.

## Google Ads landing pages

- Root canal: `https://www.kcendodontics.com/ppc/root-canal/`
- Cracked tooth / dental trauma: `https://www.kcendodontics.com/ppc/cracked-tooth/`

Use these exact trailing-slash URLs as the ads' final URLs. Both pages use the
shared `src/components/ppc/LandingPage.astro` template, with campaign copy in
`src/lib/ppc.ts` and the client-supplied reviews and FAQs in
`src/lib/ppc-content.json`. The FAQ structured data uses the same answers as the
page. Optimized client photos are in `src/assets/ppc/`.

The pages retain GTM container `GTM-5QD3ZK78`. Every telephone link pushes
`phone_call_click` with `cta_location` (for example, `hero`, `faq`, or
`sticky_mobile`) and `landing_page` (`root-canal` or `cracked-tooth`). Telephone
navigation remains native, and displayed phone numbers remain live text for
number replacement. The ads manager should verify the corresponding conversion
tags and forwarding-number setup in GTM Preview / Google Ads before launching;
the website event alone does not configure those account settings.

Both pages have `noindex, follow`, are absent from navigation and the XML sitemap,
and remain accessible to crawlers through `robots.txt`.

```sh
npm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
