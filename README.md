# Fieldnote Local — website source

The source pages are `index.html`, `privacy.html`, and `terms.html`. They form a static offer site for the $99 Quote-Ready Page Sprint. The offer copy states that checkout is not active.

## Deployment status (Dec 30, 2026)

The GitHub Actions Pages workflow attempts deployment but currently fails at **Configure GitHub Pages** with `Resource not accessible by integration`; the GitHub Pages API reports that Pages is not enabled. No GitHub Pages URL is live yet. The public repository source is reachable at the GitHub file URLs, but these are not a website deployment.

To publish at no charge, an authorized repository owner needs to enable GitHub Pages for this repository in its Settings (Deploy from a branch or GitHub Actions) and allow the workflow to create/deploy Pages. Once configured, push to `main` triggers the workflow. Then verify the workflow success and open the resulting URL before calling the site live.

## Customer-readiness gates

- Confirm the public business contact mailbox is controlled by the operator before promotion; the email displayed in the page must remain verified and monitored.
- Stripe is currently a sandbox with charges and payouts disabled; do not accept payment until a real payment route is configured and verified.
- Do not claim results, testimonials, availability, or delivery commitments beyond verified capacity.

No customer contact, order, payment, or business commitment is created by this repository.