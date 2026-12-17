# Deploy dendriforms.ai

This file explains how the site is published. It is written for a person or an
agent with no other context.

## What this is

- A one-page static site for Dendriforms. All files are in this folder. There
  is no build step.
- The contact form posts to Web3Forms. Its access key is the `access_key` field
  in `index.html`.

## How it is published (since 2026-11-26)

- Pushing to `main` publishes the site. `.github/workflows/deploy.yml` signs in
  to the Dendriforms AWS account (372620611633) with GitHub's OpenID Connect
  token, copies the files to the S3 bucket and clears the CloudFront cache. No
  AWS keys are stored in GitHub.
- The workflow reads three repo variables: `AWS_ROLE_ARN`, `SITE_BUCKET` and
  `DISTRIBUTION_ID`. Their values come from `ql output dendriforms-ai`.
- It skips `.git`, `.github` and Markdown files.
- The hosting itself (bucket, CloudFront, certificate, DNS records, publish
  role) is defined in <https://github.com/Dendriforms/quicklaunch>, in
  `deployments/dendriforms-ai`. Change it there, never in the AWS console.
- `www.dendriforms.ai` redirects to `dendriforms.ai`.

## Domain and DNS

- `dendriforms.ai` is registered at DreamHost. Its name servers point at the
  Route 53 zone in the Dendriforms AWS account.
- Every record lives in Route 53 and is managed by Terraform in the quicklaunch
  repo (`terraform/bootstrap`): Google mail (`MX`), the Google site verification
  (`TXT`), the email-sending records for `noreply@dendriforms.ai`, and the site
  records. Do not add records at DreamHost; DreamHost no longer answers for the
  domain.

## History

- Until 2026-11-21 the old site ran on AWS Amplify with no reachable source.
- 2026-11-21 to 2026-11-26: GitHub Pages served this repo.
- 2026-11-26: moved to the Dendriforms AWS account, and GitHub Pages was turned
  off.

## The access key

If the Web3Forms key is lost, get a new one at <https://web3forms.com>. Enter the
email address that must receive the messages. The key arrives by email. The key
is safe to publish: it can only send mail to that address.

Do not put an email address on the page. The owner does not want one there.

## Test after a change

1. Open <https://dendriforms.ai> and <https://www.dendriforms.ai>. Both must
   show the site.
2. Open the site on a phone.
3. Send one test message through the form. Confirm that it arrives by email.
4. Select "Start a project" at the top. It must jump to the form.

## If spam arrives

The form has a hidden honeypot field (`botcheck`). It stops simple bots only.
Web3Forms recommends hCaptcha for stronger protection. Its documentation shows
how to add it:
<https://docs.web3forms.com/getting-started/customizations/spam-protection/hcaptcha>

hCaptcha adds a visible widget and an outside script. Add it only if spam is a
problem.

## Design notes, for later changes

- The look is a quiet relative of the Alethia design system
  (<https://github.com/billyhunt/design-systems>, `systems/alethia`).
- Colours: paper `#f2f0eb`, ink `#111111`, muted `#5f5c55`, hot `#ff3b00`.
- The logo is a woodcut tree: a textured trunk and branches with leaves, one
  leaf in the hot colour. It comes in two cuts. The full tree, with its grain
  and leaf veins, is `tree.svg`, shown beside the hero headline on screens
  960 px and wider. The solid silhouette, with no grain, sits before the
  wordmark (inline in `index.html`) and is the favicon (`favicon.svg`, on a
  paper square). Below about 48 px use the silhouette; the grain turns to noise.
- Both cuts were traced from the artwork `brand/dendriforms-tree-logo.png`
  with potrace (the Python port, `potracer`). The `brand/` folder is published
  with the site like every other non-Markdown file; that is fine, it is the
  public logo. To change the tree, trace the artwork again with these settings;
  do not edit the paths by hand.
  - Leaf: pixels where red minus green is over 60 and red is over 120.
  - Full tree (`tree.svg`): upscale the artwork 3x (Lanczos); ink is every
    non-leaf pixel with mean RGB under 100; drop specks and holes under 4 px
    (at 3x); coordinates to one decimal.
  - Silhouette (nav mark, `favicon.svg`): artwork at 1x; ink is every non-leaf
    pixel with mean RGB under 137; drop specks and holes under 400 px; curve
    tolerance 0.5; whole-number coordinates.
  - Both: viewBox `32 36 470 470`, ink `#111111`, leaf `#ff3b00`,
    `fill-rule="evenodd"` where the cut has holes.
- The underline on "works." covers the word only, not the full stop.
- The hot colour is kept for: the hot leaf on every copy of the tree, the
  underline on "works.", and the two buttons. Use it nowhere else.
- Type: Archivo 600 for headlines in sentence case, Archivo 400 for text,
  DM Mono capitals for small labels, Archivo Black for the wordmark only.
- Corners are square. Rules are 2 px or 3 px. No shadows, no gradients.
- Fonts are hosted with the site. Do not load fonts from the network.
- The copy presents Dendriforms as a team ("we"). No clients are named.
