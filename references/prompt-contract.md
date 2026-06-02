# H5 Promo Prompt Contract

Use this contract when the user's prompt is ambiguous or when they want repeatable results.

## Compact User Input

```text
Theme: premium recharge gift
Hero style: healing cartoon illustration, flat textured illustration, grainy gradient color fills, soft natural transitions, clear color-block edges, semi-transparent gradients, warm healing childlike mood
Fixed IP: use the blue mascot from https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot-turnaround.jpg; keep its appearance unchanged, only change action
Mascot action: choose a new pose/action/prop to match the theme; references lock identity, not pose
Top hero image: fixed blue mascot holds coins, surrounded by flowers, coins, confetti
Title: Chinese campaign title
Subtitle: optional plain subtitle text, no subtitle frame or ribbon
Cards:
1. Main offer / secondary copy / badge / button
2. Main offer / secondary copy / badge / button
3. Main offer / secondary copy / badge / button
Need: generate the top hero first, confirm, then generate cards and buttons
Full page layout: top hero takes about two-fifths of page height; lower three-fifths uses gradient-only content/card area
Card background rule: standalone cards must not contain the fixed IP or any decorative object pattern; use gradient color only
Human reference: for recharge full pages, match https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/human-reference-recharge-page.jpg; mobile activity UI, not full poster illustration
Occlusion reference: lower activity container overlaps the hero and covers the mascot lower body/feet, see https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/container-occlusion-reference.png
Typography reference: match https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png for hierarchy and size proportions; no outlines, shadows, glows, strokes, 3D text effects, oversized titles, or distorted characters
```

## Parsed Brief Format

```text
Theme:
Audience:
Mood:
Fixed IP:
Hero:
Title:
Subtitle:
Palette:
Cards:
- main:
  secondary:
  badge:
  button:
Assets needed:
Approval mode:
```

## Fixed IP Prompt Add-On

Append this block whenever the fixed mascot should appear:

```text
Use the provided reference image https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot.png as the fixed IP.
Use https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot-turnaround.jpg as the primary fixed IP reference for hero/theme images. Use https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot.png as the secondary close-up style reference when helpful.
Keep the mascot appearance identical: rounded blue body, cyan-to-light-blue soft 3D body, small rounded ear-like top points, thick oval side profile, smooth back view, two large dark navy oval eyes with white highlights, small orange/yellow beak, yellow oval wings/arms, yellow feet/body accents, small yellow oval tail/body accent from the back, cute simple friendly proportions.
Only change pose, action, facial energy, gaze, and held accessories.
Do not change species, silhouette, body color, eye style, beak color, wing color, or proportions.
```

## Theme-Driven Mascot Action Add-On

Append this block to every hero/theme image prompt that uses the fixed mascot:

```text
Theme-driven mascot action: the mascot reference locks identity and structure only, not pose.
Create a fresh action that matches the current theme. Choose mascot emotion, body pose, wing/hand action, and held prop based on the campaign.
Do not reuse the same default standing/holding-coin pose every time unless explicitly requested.
Keep the mascot appearance identical while changing only pose, expression, gaze, wing/hand position, and accessories.
Action should remain readable in the top two-fifths hero area and work with foreground container occlusion.
```

## Mascot Action Examples

Use these as prompt ingredients, adapting to the user's theme:

- Recharge: hold a large coin, present a recharge card, carry a gift bag, point toward the offer cards.
- 520/Valentine: hug a heart gift, present a love letter, shyly hold a heart coin, hold paired heart balloons.
- Lottery: shake a lucky draw ball, hold lottery tickets, pop out from a prize box.
- Festival: hold lanterns, fireworks sticks, flowers, or seasonal gifts.
- Membership/VIP: present a membership card, hold a crown badge, lean proudly beside a premium gift.
- Coupon: fan out coupons, point toward a coupon stack, carry a voucher envelope.

## Required Hero Style Add-On

Append this block to every hero/theme image prompt:

```text
Required hero style: healing cartoon illustration, flat textured illustration, grainy gradient color fills, soft and natural color transitions, clear color-block edges, semi-transparent gradients that create a light airy feeling, warm healing childlike mood.
Avoid glossy 3D toy rendering, harsh contrast, heavy shadows, photorealistic textures, and overly commercial hard-sell visual effects.
```

## Hero Subtitle Rule Add-On

Append this block to every hero/theme image prompt:

```text
Hero subtitle rule: subtitle/slogan text is allowed, but it must be plain text directly on the background.
Do not create any subtitle frame, ribbon, banner, capsule, pill, plaque, label, badge, or background strip behind the subtitle.
Do not attach star icons or decorative end caps to the subtitle line unless explicitly requested.
Use https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/subtitle-no-frame-reference.png as a negative reference: avoid that framed/ribbon subtitle treatment.
```

## Typography Reference Add-On

Append this block to full-page and card prompts:

```text
Use https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png as the typography reference.
Use it for relative size, weight, slant, alignment, hierarchy, and title/card text proportions. Do not copy outline/shadow/3D effects.
Main title: oversized bold italic Chinese display lettering, tight spacing, purple-magenta solid or simple gradient fill. Do not use plain system font for the title, but keep the text clean and flat.
Main title size rule: match the reference proportion. The title should be large but not too large; it must not crowd the status bar, page edges, subtitle, or mascot.
Main title consistency rule: all characters in the same title must have the same apparent size, same font style, same slant angle, same baseline, and consistent stroke weight. Do not resize one character differently from the rest.
Countdown: medium-weight sans-serif label, bold dark-purple digits inside small white rounded rectangles.
Card badge: compact white bold text on a small red/pink/purple rounded tab at top-left.
Card offer: large bold italic promotional Chinese/numeric text; bonus number is much larger, italic, solid-color or simple-gradient filled, and visually dominant.
Tier colors: first card purple/violet bonus, second card hot pink/magenta bonus, third card red/orange bonus.
Secondary reward line: smaller bold sans-serif, same hue family as the main offer, left aligned.
CTA: bold white Chinese text centered in a pill button with gradient fill and soft highlight.
Price/note: small light gray sans-serif text below CTA.
Bottom note/agreement: small regular sans-serif muted purple/gray; link text can be cyan/blue.
Keep all three cards typographically consistent.
Global typography effect rule: no text outline, no text stroke, no drop shadow, no glow, no bevel, no 3D extrusion, no embossed effect, no sticker lettering.
Typography integrity rule: no malformed Chinese characters, no stretched/squeezed/warped/perspective-skewed/melted letters, no random mixed font styles, no inconsistent character sizes within a single title or phrase.
```

## Card Mascot Exclusion Add-On

Append this block to every standalone card prompt unless the user explicitly overrides it:

```text
Do not include the fixed mascot/IP on this card.
No bird, no owl, no blue character, no animal character, no mascot cameo.
No decorative object pattern or illustration on the card background.
No gift boxes, coins, coupons, stars, ribbons, sparkles, confetti, icons, mascots, animals, or character cameos inside the card background.
Use gradient color only for the card background, with clean color blocks, subtle texture, and readable UI layout.
```

## Full Page Layout Add-On

Append this block to every complete page mockup prompt:

```text
Full page layout rule: the top hero/subject image occupies about two-fifths of the full page height. The lower three-fifths is the card/content area.
Foreground container occlusion rule: the lower activity/card container must move upward and overlap the hero area, covering part of the mascot's lower body/feet or held object bottom edge. The mascot should appear behind the container, with only upper body/head clearly above the container edge. No visible gap between mascot and container.
Lower page rule: use only soft gradients or clean color blocks in the lower area.
Card background rule: card backgrounds use only gradients or solid/near-solid color fills; no decorative object pattern, no coins, no gifts, no coupons, no stars, no ribbons, no sparkles, no confetti, no mascot, no animal, no character cameo.
Keep visual richness in the top hero area; keep the lower card area clean and readable.
```

## Foreground Container Occlusion Add-On

Append this block to complete page prompts when a mascot appears:

```text
Use https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/container-occlusion-reference.png for the hero-to-container layering effect.
The purple/lavender activity container is a foreground panel. Its rounded top edge overlaps the hero and covers the mascot's feet/lower body, creating a clear occlusion edge.
The mascot stands behind or emerges from behind the activity container; only the upper body/head and upper held objects remain visible above the container edge.
The countdown row sits inside the top portion of the foreground container.
Do not leave the mascot floating separately above the container; do not place the full mascot on top of the card area.
```

## Human Reference Recharge Page Add-On

Append this block to recharge full-page prompts:

```text
Use https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/human-reference-recharge-page.jpg as the target production style reference.
Use https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png as the target typography reference.
The page should look like a real mobile H5 recharge activity screen, not a full illustration poster.
Include app-like framing cues: status bar, back arrow, optional rules tab, bottom safe-area indicator when appropriate.
Top two-fifths: large Chinese campaign title, optional plain subtitle text under it, fixed mascot below title/subtitle, limited decorations, soft gradient background. Do not place the subtitle inside a ribbon/banner/capsule/frame.
Lower three-fifths: large purple/lavender rounded activity container overlapping the mascot lower body/feet, countdown row near the top, three stacked offer cards.
Offer cards: consistent height and spacing, thick colored border, warm white interior, strong typographic hierarchy, large offer number on the left, secondary reward line below, badge at top-left, CTA/status pill on the right, small price/note below CTA.
Avoid poster-style clutter: no oversized gifts/tickets/clouds/coins in the card area, no full-page confetti, no illustrated mini-scenes inside cards.
```

## Gap Diagnosis From AI vs Human Reference

When comparing generated results to the human reference, check:

- Generated pages often over-decorate. Reduce floating items and keep most visual richness above the cards.
- Generated cards often become mini posters. Make cards UI components with typography first.
- Generated hero areas often occupy too much height. Keep hero around two-fifths of full page.
- Generated style often becomes glossy 3D. For this skill, keep flat textured healing illustration unless the user overrides it.
- Human reference has clearer product hierarchy: title, subtitle, mascot, countdown, cards, notes, agreement.
- For this skill, keep subtitle as plain text only; avoid framed/ribbon subtitle treatments.
- Human reference has denser usable UI: status/back/rules, countdown strip, card button states, bottom agreement.
- Typography must match the reference hierarchy and size proportions: custom display title, italic offer numbers, medium countdown text, bold CTA, small muted notes. It must not use outlines, strokes, shadows, glows, bevels, extrusions, oversized titles, distorted characters, or inconsistent character sizes inside one title.

## Style Consistency Checklist

- Keep one dominant mascot/object system in the hero.
- If the fixed IP is used in the hero, reuse the exact mascot appearance from `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot-turnaround.jpg`.
- If the fixed IP is used in the hero, vary the mascot's action according to the theme while preserving identity.
- Every hero/theme image must use the required healing flat-textured cartoon style.
- Every hero/theme image may contain a subtitle, but it must be plain text without any frame/ribbon/banner/capsule background.
- Do not place the fixed IP on standalone card assets unless the user explicitly asks for mascot cards.
- In full-page mockups, keep the top hero around two-fifths of the page and keep all lower card backgrounds gradient-only.
- In full-page mockups with a mascot, the lower activity container must visibly occlude the mascot lower body/feet as a foreground panel.
- For recharge full pages, compare against `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/human-reference-recharge-page.jpg` and favor production UI hierarchy over poster illustration.
- Reuse the same border radius, gradient direction, highlight color, and shadow softness.
- Reuse the typography hierarchy and size proportions from `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png` across title, countdown, cards, buttons, notes, and agreement, but keep all text clean and flat with no outline/shadow/stroke effects.
- Keep every title internally consistent: same character size, same baseline, same style, no deformation.
- Keep card hierarchy consistent: badge left top, offer text left, button right, price or note under button if needed.
- Generate small legal copy and agreement text as real UI text, not as image text.
- Avoid asking the image model for exact typography-heavy full-page screenshots unless concept mockup quality is enough.
