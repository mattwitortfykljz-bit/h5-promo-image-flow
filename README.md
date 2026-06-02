# H5 Promo Image Flow

OpenClaw/Codex skill for creating controlled image-generation prompt workflows for Chinese mobile H5 promotional pages.

It is designed for recharge gifts, coupon campaigns, lottery pages, membership campaigns, and other mobile marketing activities. The skill guides generation in stages:

- top hero/theme image
- consistent lower offer cards
- CTA button assets
- complete mobile H5 page mockups

## Important Publishing Note

ClawHub skill publishing currently uploads text files from a skill folder. This skill also depends on image references under `assets/`, so the `SKILL.md` and `references/prompt-contract.md` files point to GitHub raw URLs:

```text
https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/...
```

Keep this repository public, or change those URLs to another stable public asset host before publishing to ClawHub.

## Repository Layout

```text
.
├── SKILL.md
├── .clawhubignore
├── agents/
│   └── openai.yaml
├── assets/
│   ├── container-occlusion-reference.png
│   ├── fixed-ip-mascot-turnaround.jpg
│   ├── fixed-ip-mascot.png
│   ├── human-reference-recharge-page.jpg
│   ├── subtitle-no-frame-reference.png
│   └── typography-reference-page.png
└── references/
    └── prompt-contract.md
```

## Publish To GitHub

```bash
cd /path/to/h5-promo-image-flow
git init
git add .
git commit -m "Initial release"
git branch -M main
git remote add origin git@github.com:mattwitortfykljz-bit/h5-promo-image-flow.git
git push -u origin main
```

If the repository name or owner changes, update the raw URLs in `SKILL.md` and `references/prompt-contract.md` before publishing to ClawHub.

## Publish To ClawHub

After the GitHub repository is public and the raw asset URLs work:

```bash
clawhub skill publish /path/to/h5-promo-image-flow \
  --version 1.0.0 \
  --changelog "Initial release" \
  --tags latest \
  --clawscan-note "Prompt-only image generation workflow skill. Contains SKILL.md instructions plus public reference image asset URLs; does not execute code or access external credentials."
```
