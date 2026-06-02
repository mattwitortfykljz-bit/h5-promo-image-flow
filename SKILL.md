---
name: h5-promo-image-flow
description: Create step-by-step OpenAI Image generation prompts for mobile H5 promotional pages, including the top hero/theme image, matching section cards, button assets, and a fixed mascot/IP reference whose appearance must stay unchanged while actions can change. Use when the user wants to generate a Chinese H5 activity page visual system from prompts, especially recharge, coupon, lottery, gift, membership, marketing campaign, or gamified landing-page screenshots, and wants optional approval between each image-generation step.
version: 1.0.0
metadata:
  openclaw:
    tags:
      - image-generation
      - h5
      - marketing
      - chinese
      - prompts
---

# H5 Promo Image Flow

## Goal

Turn a user's H5 campaign concept into a controlled image-generation workflow:

1. Generate the top hero/theme image first.
2. Wait for user approval or revision when step-by-step control is requested.
3. Use the approved hero image style to generate lower page cards and button assets.
4. Keep all assets visually consistent enough for a mobile H5 composition.
5. Preserve the fixed mascot/IP appearance whenever the campaign uses a mascot.
6. Keep the fixed mascot/IP out of standalone card assets unless the user explicitly overrides this rule.
7. For full-page mockups, keep the top hero/subject image to about two-fifths of the page height and use clean gradient-only lower sections and card backgrounds.
8. For recharge-page full mockups, target the human-designed operational H5 page style in `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/human-reference-recharge-page.jpg`, not a full poster illustration.
9. For hero/theme images, subtitles are allowed as plain text, but do not generate subtitle frames, ribbons, banners, capsules, or background strips.
10. In full-page mockups, the lower activity/card container must overlap the hero and occlude the mascot's lower body/feet to create a foreground UI layer.
11. Follow the typography hierarchy and size proportions in `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png` for all generated full pages and card prompts, but keep all text clean with no outline, shadow, extrusion, glow, or stroke effects.
12. Vary the fixed mascot's action by campaign theme while preserving the mascot's identity and proportions.

Use the available OpenAI image-generation tool. When model choice is available, prefer `gpt-image-2`.

## Fixed Mascot/IP

Use `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot-turnaround.jpg` as the primary fixed mascot reference for every hero/theme image that includes the recurring IP, mascot, character, bird, owl, or the visual style shown in the provided sample. Use `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot.png` as the secondary close-up style reference.

Preserve these identity traits:

- Rounded blue body with a cyan-to-light-blue soft illustrated look.
- Front/side/back structure from the turnaround sheet: rounded body, small rounded ear-like points on top, thick oval side profile, smooth back view.
- Two large dark navy oval eyes with white highlights.
- Small orange/yellow beak.
- Yellow oval wings/arms and yellow feet/body accents.
- Back view has a small yellow oval tail/body accent.
- Cute, simple, friendly proportions; no realistic feathers or complex anatomy.
- Soft healing cartoon illustration style that matches warm childlike H5 pages.

Allowed changes:

- Pose, action, expression intensity, gaze direction, hand/wing position.
- Held objects such as gift bags, coins, coupons, balloons, flowers, or phones.
- Scene decorations, lighting, and surrounding campaign elements.

Do not change:

- Species or silhouette into another animal/person/object.
- Body color, eye style, beak color, wing color, or overall proportions.
- The character into a realistic, furry, feathered, anime-human, or branded third-party character.

When generating with image editing or image-reference support, attach or use `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot-turnaround.jpg` for hero/theme images. If multiple references are supported, also attach `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot.png` as a close-up style reference. When only text prompting is available, explicitly include the fixed identity traits and the instruction: "keep the mascot appearance identical to the turnaround reference; only change pose/action/accessories."

## Theme-Driven Mascot Action

The fixed mascot references define identity and structure only; they must not freeze the pose. For each hero/theme image, create a fresh action that expresses the campaign theme.

Before drafting a hero prompt, choose:

- Mascot emotion: happy, excited, shy, proud, surprised, celebratory, cozy.
- Body pose: jumping, leaning out from behind the container, waving, hugging, presenting, pointing, peeking, dancing, holding up an item.
- Wing/hand action: hold, wave, point, hug, present, carry, throw confetti, clutch a gift.
- Theme prop: coin, gift bag, heart, coupon, ticket, lantern, flower, phone, lucky draw ball, membership card.

Examples:

- Recharge theme: hold a large coin, present a recharge card, carry a gift bag, or point toward the lower card container.
- 520/Valentine theme: hug a heart gift, hand out a love letter, shyly present a heart coin, or hold paired heart balloons.
- Lottery theme: shake a lucky draw ball, hold lottery tickets, or pop out from a prize box.
- Festival theme: hold lanterns, fireworks sticks, flowers, or seasonal gifts.
- Membership/VIP theme: present a membership card, hold a crown badge, or lean proudly beside a premium gift.
- Coupon theme: fan out coupons or point toward a coupon stack.

Keep the action readable in the top two-fifths hero area and compatible with the foreground container occlusion. Do not use the same default "standing and holding coin" pose every time unless the user specifically asks for it.

## Card Mascot Exclusion

Standalone card assets must not contain the fixed mascot/IP by default. Cards should inherit the hero style through color, gradients, border treatment, typography, and button styling, not by repeating the mascot or adding decorative illustrations.

For card prompts, explicitly say:

- No mascot, no bird, no owl, no blue character, no animal character on the card.
- Do not include the fixed IP or any small character cameo.
- No decorative patterns or object illustrations on the card background.
- Use gradient color only for the card background and lower page area.

Only include the fixed mascot on a card if the user explicitly asks for it after being aware of this default rule.

## Full Page Layout Rules

When generating a complete H5 page mockup:

- The top hero/subject image area should occupy about two-fifths of the full page height.
- The lower three-fifths should be the card/content area.
- The lower page background should use only soft gradients or clean color blocks.
- Card backgrounds should use only gradients or solid/near-solid color fills.
- Do not place any decorative object pattern inside card backgrounds: no coins, gifts, coupons, stars, ribbons, sparkles, confetti, mascots, animals, or character cameos.
- Keep visual richness in the top hero area; keep card areas clean, readable, and UI-like.

## Foreground Container Occlusion

Use `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/container-occlusion-reference.png` as the reference for the hero-to-card layering effect in complete page mockups.

The lower activity/card container should behave like a foreground UI panel:

- Move the container upward so its rounded top edge overlaps the bottom of the hero area.
- The container must cover part of the mascot's lower body, feet, or held object bottom edge.
- The mascot should appear behind the container, as if standing behind or emerging from the top of the purple activity panel.
- The container top should sit in front of the mascot with a clear occlusion edge, translucent highlight rim, and soft shadow/glow.
- Keep the countdown row inside the top portion of this foreground container.
- Do not leave a visible gap between the mascot and container.
- Do not place the mascot fully on top of the card area; only the upper body/head may remain visible above the container edge.

## Hero Subtitle Rule

Hero/theme images may contain the main campaign title and one subtitle/slogan line when the user provides or expects it. The subtitle must be plain text only.

Use `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/subtitle-no-frame-reference.png` as a negative reference: do not create the framed/ribbon subtitle treatment shown there.

For hero prompts, explicitly say:

- Main title plus optional plain subtitle.
- Subtitle must be directly typeset on the background.
- No subtitle frame.
- No ribbon behind subtitle.
- No banner, capsule, pill, plaque, label, badge, or background strip behind subtitle.
- No star icons attached to the subtitle line unless the user explicitly asks.

## Typography Reference

Use `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png` as the typography hierarchy and size-ratio reference for all recharge H5 full pages, hero prompts, cards, and buttons. Use it for relative size, weight, slant, alignment, and hierarchy only; do not copy outline/shadow/3D effects.

Apply these text rules:

- Page title: oversized bold italic Chinese display lettering, tightly spaced, purple-to-magenta solid or simple gradient fill. The title should feel like custom promotional lettering, not plain system text, but it must stay clean and flat.
- Page title size: match the reference proportion. It should be large but not oversized; it must not crowd the status bar, page edges, subtitle, or mascot. Keep it within the same relative height and width ratio as the reference title.
- Page title consistency: all characters in the same title must use the same font style, same apparent size, same slant angle, same baseline, and consistent stroke weight. Do not make one character larger/smaller than the others unless the user explicitly asks.
- Hero subtitle rule: subtitle is allowed, but it must be plain text without any frame/ribbon/banner/capsule background.
- Countdown label: medium-weight sans-serif Chinese, white or very light lavender, horizontally aligned with compact number boxes.
- Countdown numbers: bold dark purple digits inside small white rounded rectangles, consistent size and spacing.
- Card badge: compact white bold text on a small red/pink/purple rounded tab, usually at the top-left corner of the card border.
- Card main offer: large bold italic promotional Chinese/numeric text. The base recharge amount is bold and slanted; the bonus number is much larger, italic, solid-color or simple-gradient filled, and visually dominant.
- Card offer consistency: within each offer phrase, matching text groups should keep consistent font size and baseline. Use intentional hierarchy only between base amount and bonus amount; avoid random character-by-character size changes.
- Card amount colors by tier: first card purple/violet bonus, second card hot pink/magenta bonus, third card red/orange bonus.
- Card secondary reward line: smaller bold sans-serif, same hue family as the main offer, left aligned under the main offer.
- CTA button text: bold white Chinese text, centered, high contrast, slightly rounded display sans-serif; use a pill button with gradient fill and soft highlight.
- Price/note below CTA: small light gray sans-serif text, centered under the button.
- Bottom note and agreement: small regular sans-serif text, muted purple/gray; agreement link can be cyan/blue.

Avoid these typography errors:

- Plain default system font for the main title or offer numbers.
- Thin title strokes or weak hierarchy.
- Random font styles between cards.
- Excessive extra text in the hero area.
- Text squeezed against card edges; keep generous padding.
- Main title too large compared with the reference.
- Distorted or malformed Chinese characters.
- Stretched, squeezed, warped, perspective-skewed, melted, or uneven characters.
- Inconsistent character sizes inside the same title.
- Mixed font styles inside the same title.
- Any text outline/stroke.
- Any text shadow, drop shadow, glow, 3D extrusion, bevel, embossed effect, or sticker effect.
- White outer strokes around title or offer numbers.

## Human Reference Recharge Page Style

Use `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/human-reference-recharge-page.jpg` as the target style reference for recharge full-page mockups and recharge hero/card prompt sets.

Match these qualities:

- It should read as a real mobile H5 activity page, not a standalone poster.
- Include app screenshot framing cues when making a full page: status bar area, back arrow, optional small rules tab, and bottom safe-area indicator if appropriate.
- Keep the top area calm and structured: large title, optional plain subtitle, fixed mascot, limited decorative confetti, and a smooth light gradient background. Do not put the subtitle inside a ribbon, banner, capsule, or framed label.
- Place the mascot below the title, partially tucked behind or visually connected to the lower activity container.
- Make the lower activity container overlap and cover the mascot's lower body/feet, matching `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/container-occlusion-reference.png`.
- Use a large purple/lavender gradient activity container for the lower area, with a rounded top and subtle dot/texture only in the container itself.
- Put a countdown row near the top of the lower container before the offer cards.
- Stack three offer cards with consistent height, spacing, thick colored border, warm white interior, and strong left-to-right information hierarchy.
- Keep card content mostly typographic: large offer numbers on the left, secondary reward line below, badge at top-left, CTA/status pill on the right, small price/note below the button.
- Use restrained decorative elements in cards: at most a small coin icon near the offer text if needed; no large gift/coupon illustrations and no repeating background pattern.
- Use stronger graphic typography for the title and offer numbers, but keep the overall page dense, readable, clean, flat, and production-like.
- Follow the font hierarchy and size proportions in `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png`: bold italic display title, italic offer numbers, medium sans-serif countdown/body, bold white CTA text, small gray price notes. Keep all text effects flat: no outlines, shadows, glows, strokes, bevels, or extrusions. Keep characters in the same title uniform in size, baseline, slant, and style.

Avoid these AI-poster traits:

- Full-page confetti or floating objects everywhere.
- Oversized gifts, tickets, clouds, flowers, or coins inside the card area.
- Cards that look like mini posters instead of UI components.
- Hero taking more than about two-fifths of the page.
- Overly glossy 3D toy rendering when the requested style is flat textured healing illustration.

## Interaction Mode

Default to a checkpoint-based workflow unless the user explicitly asks for one-shot generation.

Use these checkpoints:

1. Brief confirmation: restate the theme, audience, dimensions, card list, and button names. Ask only for missing essentials.
2. Hero prompt approval: draft the hero-image prompt and ask the user to confirm before generating.
3. Hero image revision: if the user requests changes, revise the prompt and regenerate before continuing.
4. Card/button prompt approval: parse the user's card list and button names, then draft asset prompts that inherit the hero's style.
5. Generation and handoff: generate or provide final prompts/assets, naming each output clearly.

If the user says to generate directly, skip approval checkpoints and proceed.

## Required Inputs

Collect or infer:

- H5 theme/title, such as a recharge gift or membership campaign.
- Business type and mood, such as recharge, discount, game reward, soft cute, premium, cyber, or festive.
- Hero copy and key visual subject, such as mascot, coins, flowers, gift box, phone, or coupon.
- Card list. Each card should include the main offer/copy and optional badge text.
- Button names for each card, such as "buy now", "claim now", or "recharge".
- Output target: hero image only, card/button assets only, or full visual prompt set.

When the user gives only a rough prompt, propose a compact structure and ask for confirmation:

```text
Theme:
Top hero image:
Cards:
1. Main copy / secondary copy / badge / button
2. Main copy / secondary copy / badge / button
3. Main copy / secondary copy / badge / button
```

For Chinese examples and the reusable intake contract, read `references/prompt-contract.md`.

## Visual Direction

For H5 promotional pages like recharge or gift activities, bias toward:

- Vertical mobile-first composition, usually 750x1334, 9:16, or app screenshot proportion.
- Clear top hierarchy: title, subtitle, mascot/product visual, promotional tokens or decorative effects.
- For hero/theme images, use a healing cartoon illustration style: flat textured illustration, grainy gradient color fills, soft and natural color transitions, clear color-block edges, semi-transparent gradients for a light airy feeling, warm healing childlike mood.
- Use warm, soft, friendly colors with gentle contrast: purple, pink, yellow, cyan, orange, white highlights.
- Rounded UI shapes, soft shadows, flat texture, subtle grain, confetti, soft glow.
- Large Chinese display typography with bold, energetic strokes.
- Follow `https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png` typography hierarchy and size proportions for title, countdown, card offers, badges, buttons, notes, and agreement text, but render text cleanly without outline/shadow/stroke effects.
- Safe text zones so important copy is not cropped and can be rebuilt in UI if needed.
- For recharge full pages, follow the human reference style: mobile activity UI, purple lower container, countdown row, dense typographic cards, restrained decoration.

Do not ask the image model to render long tiny legal text. Recommend placing small terms and protocol text in HTML/CSS instead.

## Hero Prompt Pattern

Use this pattern for the hero/theme image:

```text
Create a mobile H5 promotional hero image, vertical 750x900 top section, [theme].
Main Chinese title: "[title]".
Optional subtitle/slogan as plain text only: "[subtitle]".
Do not place the subtitle in any frame, ribbon, banner, capsule, pill, plaque, label, badge, or background strip.
Visual subject: [mascot/product/objects].
If using the fixed mascot/IP, preserve the mascot from https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/fixed-ip-mascot-turnaround.jpg exactly: rounded cyan-blue body, small rounded ear-like top points, thick oval side profile, smooth back structure, large dark navy oval eyes with white highlights, small orange/yellow beak, yellow oval wings/arms, yellow feet/body accents, small yellow oval tail/body accent visible from the back; only change pose/action/accessories.
Theme action: choose a pose, expression, wing/hand action, and held prop that match [theme]; keep mascot identity fixed but do not reuse the same default pose every time.
Required hero style: healing cartoon illustration, flat textured illustration, grainy gradient color fills, soft natural color transitions, clear color-block edges, semi-transparent gradients that create a light airy feeling, warm healing childlike atmosphere, clean UI-safe layout.
Composition: title centered in upper third, subject centered below title, decorative coins/confetti/gift elements around, leave lower edge visually blendable into card area.
Color palette: [palette].
Typography integrity: title characters must be the same apparent size and style within the title, aligned on one baseline, not stretched, not warped, not melted, not perspective-skewed, and not individually resized.
Avoid: main title too large compared with reference proportions, inconsistent character sizes in one title, distorted Chinese characters, text outlines, text strokes, text shadows, text glow, 3D text extrusion, sticker lettering, subtitle frames, ribbons behind subtitle, banner captions, capsules behind subtitle, glossy 3D toy look, photorealistic humans, clutter, tiny unreadable text, watermarks, logos, malformed Chinese text.
```

If exact Chinese text fidelity matters, tell the user that the safer workflow is to generate the hero background/illustration without final text, then typeset text in HTML/Figma. For quick concept images, include the text in the prompt but expect possible text cleanup.

## Card And Button Prompt Pattern

After a hero image is approved, create one prompt group per card:

```text
Create a matching H5 promotional offer card asset based on the approved hero style.
Card content: main offer "[main]", secondary copy "[secondary]", badge "[badge]", button "[button]".
Style inheritance: same palette, soft gradients, rounded rectangle, soft shadow, clean healing cartoon H5 UI.
Card background rule: no decorative pattern and no object illustration on the card background; use only gradient color, solid/near-solid color fills, subtle texture, and clean color blocks.
Mascot and decoration exclusion rule: do not include the fixed mascot/IP on this standalone card; no bird, no owl, no blue character, no animal character, no small character cameo; no coins, gifts, coupons, stars, ribbons, sparkles, confetti, icons, or decorative object patterns inside the card background.
Layout: horizontal offer card, 650x180, thick colored border, white or warm light interior, button on right, main offer on left.
Typography: follow https://raw.githubusercontent.com/mattwitortfykljz-bit/h5-promo-image-flow/main/assets/typography-reference-page.png hierarchy only; large bold italic offer text on the left, oversized italic bonus number, smaller bold secondary line, compact badge text, bold white CTA text, small light gray price/note under CTA. Keep text flat and clean: no outlines, shadows, glows, strokes, bevels, or 3D extrusion.
Avoid: any mascot or character, any decorative object pattern, text outlines, text shadows, text strokes, extra unrelated text, unreadable small copy, watermarks, inconsistent palette.
```

For buttons alone:

```text
Create a standalone glossy H5 CTA button asset, text "[button]", pill shape, [palette] gradient, small icon space on left, high contrast white Chinese text, consistent with the approved hero style.
```

## Output Structure

When presenting prompts before generation, use:

```text
Step 1 - Hero image prompt
[prompt]

Please confirm: generate / revise / change style.
```

For cards:

```text
Step 2 - Card assets
Card 1: [name]
Button: [button]
Prompt: [prompt]
```

When generating multiple assets, produce them in a sensible order: hero first, then cards top-to-bottom, then standalone buttons if requested.
