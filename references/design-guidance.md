# UX Bible design guidance

This reference distills the user-supplied *UX Bible* manual. Use it as a practical lens, not as an authority that overrides user research, current platform guidance, or the product's established design system.

## Contents

- Product process and fidelity
- Hierarchy, typography, and layout
- Cognitive load and trust
- Mobile ergonomics and navigation
- Conversion patterns
- Figma prototyping and motion
- E-commerce audit checklist

## Product process and fidelity

Use the design-thinking loop—empathize, define, ideate, prototype, test, and hand off—as a flexible model. Frame a specific problem around a user group, context, pain point, and desired outcome. Turn it into a focused “How might we” question where useful.

Match fidelity to the decision:

- Low fidelity tests structure, sequence, and information architecture.
- Mid fidelity introduces realistic controls and content without polishing the visual system.
- High fidelity tests near-final visual hierarchy, interaction, and behavior.

Do not spend high-fidelity effort before the core flow and content hierarchy are credible.

## Hierarchy, typography, and layout

- Emphasize the information users came to find. Metric values, prices, status, and primary actions usually outrank their labels.
- Avoid giving labels and values equal visual weight. Use size, weight, contrast, spacing, and position intentionally.
- Use a deliberate grid. The manual's 1920 px example uses four stretched columns, 200 px side margins, and 30 px gutters; treat those values as an example, not a universal desktop grid.
- Use compact heading line heights, roughly 110–130%, and more generous body line heights, roughly 140–170%. Validate with the actual typeface and content.
- Prefer one coherent type family or a tightly controlled pairing. Build hierarchy through scale and weight before adding more fonts.
- Keep dividers and elevation subtle enough to clarify grouping without fragmenting the page.
- Align repeated elements and maintain consistent icon weight, color logic, and spacing.

## Cognitive load and trust

- Reduce unnecessary choices and consecutive decisions. Offer sensible defaults when evidence or established product logic supports them.
- Make defaults visible and editable. Do not hide consequential choices.
- Use progress indicators to create momentum in multi-step flows, but ensure progress is truthful.
- Prefer recognition over recall: recent recipients, familiar thumbnails, saved choices, and contextual suggestions can reduce memory burden.
- Show consequences before commitment: new balance, total price, fees, dates, renewal timing, and cancellation conditions.
- Use precise input controls. Sliders and wheels suit casual approximate values; direct numeric fields or steppers suit frequent or exact entry.
- Use ownership and personalized previews carefully. Never manufacture scarcity, urgency, social proof, or loss.
- Reduce commitment anxiety with transparent timelines and plain action copy. For trials, disclose reminders, end dates, charges, and cancellation behavior.
- Anchor comparisons only when the comparison is fair and understandable.

## Mobile ergonomics and navigation

- Keep primary actions and frequently used controls within comfortable thumb reach where the layout permits.
- Use at least 44 × 44 px as a practical minimum touch target heuristic, then verify against current platform guidance.
- Reserve safe areas around system gestures and the home indicator; do not hardcode one device's inset for every device.
- Bottom navigation usually works best with three to five top-level destinations. Move secondary destinations elsewhere.
- Use familiar icons and short labels. Labels are especially valuable for broad or mixed-literacy audiences.
- Differentiate active and inactive states with more than color alone—for example fill style plus label weight or an indicator.
- Maintain sufficient contrast for active and inactive states. Reduced opacity must not make inactive controls illegible.
- Separate fixed navigation from scrolling content with restrained background contrast, a subtle divider, or light elevation.
- Use badges only for meaningful, actionable updates. Avoid badge saturation.
- For scrollable regions, clip content deliberately and keep fixed headers or navigation outside the scroll container.

## Conversion patterns

### Paywalls and trials

- Explain how the trial works as a timeline rather than relying only on feature bullets.
- Prefer clear, action-oriented copy and state the number of steps only when accurate.
- Show the product value in context, not only decorative art.

### Pricing and transactions

- Prefer a single exact price when the system can promise it. If uncertainty is real, explain ranges instead of hiding them.
- Pair price with useful context such as arrival time, service level, or included value.
- Preview post-transaction balance, total cost, fees, and irreversible effects.

### Booking

- Use imagery and copy that communicate the actual experience without exaggeration.
- Make dates human-readable and show duration to reduce mental arithmetic.
- Put the true total and cancellation terms near the final action.

## Figma prototyping and motion

Smart Animate depends on matching layer names and hierarchy between states. Preserve structure across frames and change only properties meant to interpolate, such as position, scale, rotation, and opacity.

Specify motion using:

- trigger: click, drag, hover, delay, or scroll-linked behavior;
- origin and destination state;
- affected layers and properties;
- easing and duration;
- interruption and reverse behavior;
- reduced-motion fallback where applicable.

The manual uses 600–1000 ms in decorative showcase examples. Ordinary product interactions often need shorter timings; choose values appropriate to distance, emphasis, and user intent.

For circular carousels, rotate the parent around a shared axis and counter-rotate children when they should stay visually upright. For parallax, use restrained opposing movement between foreground and background. For draggable transformations, provide a visible or appropriately sized interaction region instead of a hidden tiny target.

For custom bottom-navigation morphs, keep the navigation container, cutout shape, indicator, and icon states consistently named across frames. Verify that the decorative shape does not reduce hit targets or obscure safe areas.

For horizontal or vertical scrolling in Figma, use Auto Layout, resize the viewport container, enable Clip Content, and set the correct overflow direction. Keep sticky content outside the scrolling child when necessary.

Useful Figma efficiency techniques from the manual include Select All With matching properties, Smart Selection and tidy grids, custom nudge amounts, reusable image fills, arc controls, multiple fills for image overlays, copy/paste properties, math in numeric fields, and absolute positioning inside Auto Layout. Verify current menu names because Figma changes over time.

## E-commerce audit checklist

Check for these common problems and fix only those actually present:

- icons lose contrast over product imagery;
- imagery lacks a coherent background or crop system;
- repeated content is off-grid;
- saturated interface colors compete with products;
- typography or icon styles are inconsistent;
- uppercase labels and promotional badges feel cramped or noisy;
- product titles overpower more important purchase information;
- body text is too tightly set;
- ratings and reviews are separated from the product title or decision area;
- strong dividers fracture the page;
- spacing is either cramped or so large that related sections disconnect;
- redundant labels repeat obvious information such as “Price” before a currency value;
- quantity or weight is mixed into the product title instead of the buying controls;
- selectors and the primary CTA are detached from each other;
- total cost, cancellation, delivery, stock, or error states are unclear.

Potential systemic improvements include a cohesive scrollable product-details sheet, a sticky purchase area that respects safe zones, and evidence-based quick quantity choices. Validate these patterns against content length, keyboard behavior, accessibility, and actual buyer data.
