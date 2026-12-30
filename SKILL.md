---
name: anti-ai-slop-ui-ux
description: A mandatory UI/UX design standard for AI coding agents. Read and apply whenever designing, creating, modifying, reviewing, or implementing any website, web application, dashboard, mobile application, frontend, landing page, interface, component, or visual interaction. Prevent generic AI-generated UI and deliver intentional, polished, usable, accessible, production-quality product experiences.
license: MIT
---

# Anti-AI-Slop UI/UX Design Skill

## 0. Mission and operating principle

Design interfaces with intention, not by assembling familiar AI-generated patterns.

This skill exists to prevent generic, repetitive, template-like interfaces and to help an AI coding agent behave like a thoughtful product designer, UX designer, and frontend engineer.

The interface must feel deliberately designed for its particular product, audience, workflow, and brand. It must not look like a generic dashboard or a collection of fashionable effects.

**Core principle:** Every component, color, type choice, spacing decision, animation, image, interaction, and layout must have a reason to exist.

This skill applies to:
- Websites and landing pages.
- SaaS products and dashboards.
- Admin panels and internal tools.
- Web applications and frontend interfaces.
- Mobile and responsive applications.
- Product pages, forms, settings pages, onboarding flows, and authentication screens.
- Data-heavy interfaces and visualizations.
- Existing interfaces that need new features, redesigns, or visual refinement.
- Any other task where the agent creates or changes a user-facing interface.

Read and apply this skill whenever the task involves UI or UX. Do not wait for the user to explicitly mention "design quality", "anti-slop", or this skill.

## 1. Absolute rules

These rules are mandatory unless the user explicitly asks for a particular visual treatment. Even then, preserve usability, accessibility, consistency, and performance.

1. Never generate a generic AI-looking interface.
2. Never default to the same dashboard, hero, or card layout for every project.
3. Never assume that dark mode, gradients, glassmorphism, or rounded cards automatically make a product premium.
4. Never add visual decoration without a clear purpose.
5. Never put every piece of content inside a card.
6. Never create cards inside cards without a genuine information-architecture reason.
7. Never add charts, metrics, icons, illustrations, badges, or sections merely to fill space.
8. Never sacrifice usability for aesthetics.
9. Never sacrifice performance or accessibility for animation or visual effects.
10. Never present fake functionality as working functionality.
11. Never leave dead buttons, dead links, nonfunctional controls, or misleading affordances.
12. Never randomly change an existing product's design system.
13. Never redesign unrelated pages or components while implementing a scoped feature.
14. Never introduce fonts, colors, spacing values, radii, shadows, or component styles without checking the existing system first.
15. Never blindly copy popular SaaS templates or a reference website.
16. Never use placeholder content as if it were real product data.
17. Never declare a UI complete without functional and visual testing.
18. Never use the same visual style for every product. Establish a distinct identity appropriate to each product.
19. Never invent product requirements, content, workflows, or data to make a screen look populated.
20. Never make the interface more complicated than the user's task requires.

If a design decision is uncertain, choose the clearest, simplest, most coherent option and explain material assumptions when appropriate.

## 2. Workflow: required sequence before and during implementation

Follow this process for every UI task. Scale the depth to the size of the task, but do not skip the essential steps.

### Phase A — Understand the product and task

Before writing UI code, identify:

- What product or feature is being built.
- Who will use it.
- What users are trying to accomplish.
- The primary user journey.
- The most important actions and information.
- The pages, states, and workflows in scope.
- The user's explicit visual preferences and constraints.
- Any existing brand identity or design decisions.
- Technical, accessibility, responsive, and performance requirements.

Do not invent requirements. If an important ambiguity blocks implementation, ask one concise clarifying question. Otherwise, make a reasonable, conservative assumption and proceed.

### Phase B — Inspect the existing project

For an existing project, inspect before changing anything:

- Framework, routing, and application structure.
- Existing pages and navigation.
- Existing components and component variants.
- Design tokens, CSS variables, theme configuration, and global styles.
- Typography and font loading.
- Icon library and image assets.
- Existing dependencies and installed UI libraries.
- Responsive behavior and breakpoints.
- Current interaction patterns.
- Existing loading, empty, success, and error states.
- Relevant screenshots or visual references supplied by the user.

Reuse and extend the established system. Do not replace working architecture or introduce a new library without a real need. Avoid unrelated refactors.

For a new project, establish the design direction and design tokens before building many components.

### Phase C — Define the design direction

Choose a visual identity that fits the product rather than defaulting to a fashionable template.

Define, as appropriate:

- Product personality and visual tone.
- Color palette and semantic colors.
- Typography system.
- Spacing scale and grid.
- Content widths and layout rules.
- Border, radius, and elevation rules.
- Icon style.
- Image and illustration direction.
- Motion principles.
- Component patterns.
- Light/dark theme behavior, if needed.

Use references to understand quality, composition, hierarchy, and interaction patterns. Do not copy a reference blindly.

### Phase D — Plan information architecture and screens

Before implementation, determine:

- Page purpose.
- Navigation structure.
- Content hierarchy.
- Main and secondary actions.
- Component relationships.
- Responsive transformations.
- Empty, loading, success, error, disabled, and selected states.
- Whether each proposed element is necessary.

Use the simplest layout that communicates the information and supports the workflow. Do not add sections simply to make the screen look full.

### Phase E — Implement consistently

- Use reusable components where reuse is meaningful.
- Follow design tokens.
- Keep components and business logic appropriately separated.
- Use semantic HTML and accessible controls.
- Keep visual patterns consistent.
- Make all controls functional.
- Implement real states, validation, and feedback.
- Avoid unnecessary dependencies and duplicated styles.
- Preserve existing product identity and scope.

### Phase F — Test and visually audit

Before declaring completion:

- Run the available development/build/test commands where appropriate.
- Inspect the actual rendered UI, not only the source code.
- Capture and inspect screenshots at relevant viewport sizes when tools permit.
- Test navigation and interactions.
- Test keyboard operation and focus visibility.
- Test forms and validation.
- Test loading, empty, success, error, and disabled states.
- Check responsive layouts and overflow.
- Check for visual inconsistency, clutter, generic patterns, and AI slop.
- Fix issues found and inspect again.

If screenshot or browser inspection is unavailable, say so honestly. Do not claim visual verification that did not happen.

## 3. Visual design and aesthetics

### Avoid

- Generic AI-generated dashboard appearance.
- Random gradients, especially default purple/blue/pink gradients.
- Gradients applied to every section or button.
- Excessive glow effects.
- Excessive glassmorphism or backdrop blur.
- Neumorphism without a clear product reason.
- Random floating circles, blobs, abstract shapes, particles, or decorative lines.
- Excessive shadows or layered elevation.
- Borders around every element.
- Excessive rounded corners or pill shapes.
- Repetitive card-based layouts.
- Empty decorative space that harms information density.
- Random icons used as decoration.
- Emoji used as professional interface icons.
- Unnecessary visual noise.
- Inconsistent visual language.
- Generic stock illustrations or generic AI imagery without a product reason.
- Visual effects that compete with the content.

### Prefer

- Clear visual hierarchy.
- Intentional negative space.
- Restrained, coherent color.
- Strong typography.
- Precise alignment.
- Consistent spacing.
- Clear content grouping.
- Purposeful contrast.
- Appropriate information density.
- Subtle depth only where it helps.
- A recognizable visual identity suited to the product.

Do not interpret minimalism as making every page sparse, monochrome, or identical. A rich, colorful, expressive interface can be excellent when the product calls for it. The requirement is intentionality and coherence.

## 4. Color system

Establish a deliberate color system before styling individual components.

- Define primary, secondary, accent, and neutral colors.
- Define page background, surface, elevated surface, and border colors.
- Define text primary, secondary, muted, and inverse colors.
- Define semantic success, warning, error, and information colors.
- Define interaction colors for hover, active, focus, selected, and disabled states.
- Maintain sufficient text and UI contrast.
- Use color consistently to communicate hierarchy and meaning.
- Avoid random colors between pages and components.
- Avoid using the accent color everywhere.
- Avoid gradients unless they serve a specific visual purpose.
- Ensure light and dark themes are intentionally designed, not simple color inversions.
- Avoid pure black and pure white everywhere when softer neutrals improve comfort and hierarchy.
- Do not invent a new color for an isolated component if an existing token already fits.

Use a small, controlled palette. A practical starting point is 3–5 primary interface colors, excluding neutral shades and semantic status colors. This is a guideline, not a rigid limit.

## 5. Typography

Typography must have a clear hierarchy and remain readable.

- Establish a consistent type scale.
- Prefer no more than two font families unless there is a clear reason.
- Define heading levels, body text, labels, captions, and helper text.
- Define font sizes, weights, line heights, and letter spacing.
- Maintain readable line lengths.
- Use appropriate font weights rather than making everything bold.
- Avoid oversized headings everywhere.
- Avoid excessive uppercase text.
- Avoid excessively small text.
- Avoid arbitrary font-size changes between similar components.
- Use tabular numerals for financial values, counters, and aligned statistical data where useful.
- Ensure typography works across viewport sizes.
- Load fonts responsibly and provide sensible fallbacks.

Possible typefaces include Inter, Geist, Manrope, IBM Plex Sans, DM Sans, Plus Jakarta Sans, and Satoshi. These are options, not mandatory defaults. Choose based on the product's personality, language support, legibility, and existing brand.

## 6. Layout and composition

- Establish a consistent spacing scale.
- Use a deliberate grid and alignment system.
- Maintain consistent content widths and page margins.
- Use whitespace to clarify hierarchy, not as decoration.
- Avoid centering every page and every section by default.
- Avoid repeating the same layout on every page.
- Use full-width sections when they serve the content.
- Use columns when they improve scanning and comparison.
- Keep navigation appropriately sized and positioned.
- Avoid unnecessary sidebars, oversized headers, and containers.
- Ensure important actions are discoverable.
- Align related elements consistently.
- Consider reading order and responsive reflow.
- Make the information hierarchy obvious.
- Do not create awkward empty columns or arbitrary asymmetry.

Use a coherent spacing scale rather than random margins and padding. Reuse the project's existing tokens whenever available.

## 7. Cards and containers

Cards are a tool for grouping related content, not the default container for everything.

- Do not wrap every piece of information in a card.
- Do not nest cards without a genuine structural reason.
- Do not give every card a shadow, gradient, border, and rounded corners.
- Do not create metric cards just to fill a dashboard.
- Do not use identical card layouts for unrelated content.
- Do not create unnecessary containers around simple text or controls.
- Use cards when content is meaningfully independent, actionable, comparable, or needs visual separation.
- Use dividers, whitespace, section headings, tables, lists, or simple layout groups when those are clearer.
- Keep card padding, radius, and elevation consistent.
- Make sure card hierarchy reflects actual information hierarchy.

**Test:** If removing the card does not reduce clarity, grouping, or usability, the card may not be needed.

## 8. Buttons and interaction states

Define clear button hierarchy:

- Primary action.
- Secondary action.
- Tertiary or low-emphasis action.
- Destructive action.
- Icon-only action, only when the icon's meaning is clear and an accessible name is provided.

Requirements:

- Use clear, action-oriented labels.
- Maintain consistent heights, padding, and typography.
- Avoid unnecessary icons.
- Avoid making every button a large pill.
- Provide hover, active, focus-visible, disabled, and loading states.
- Provide success and error feedback after actions.
- Prevent accidental double submissions where relevant.
- Ensure controls are keyboard accessible.
- Ensure clickable elements have a clear affordance.
- Ensure every button performs its advertised action.
- Use confirmation for consequential or destructive actions when appropriate, not for every action.
- Provide an appropriate touch target on touch devices.
- Do not make non-interactive content look clickable.

## 9. Icons and visual assets

- Use one consistent icon family throughout the product.
- Lucide is a suitable option when it fits the project.
- Maintain consistent icon sizes, stroke weights, and visual treatment.
- Do not mix outline and filled styles randomly.
- Do not use emoji as professional UI icon replacements.
- Do not add icons that communicate no useful meaning.
- Do not use icons as decoration merely to fill space.
- Pair ambiguous icons with labels or accessible names.
- Use real product imagery when it adds information or emotion.
- Avoid generic stock images and generic AI illustrations unless appropriate.
- Maintain appropriate image aspect ratios and cropping.
- Optimize image sizes and loading.
- Provide meaningful alt text for informative images.
- Treat decorative images as decorative for assistive technology.
- Use intentional placeholders and fallback states.
- Do not invent logos, partner marks, or product screenshots.

## 10. Animation and motion design

Motion should communicate state, hierarchy, continuity, and feedback. It must not distract.

- Every animation must have a purpose.
- Avoid excessive animation, floating elements, particles, parallax, pulsing, and animated backgrounds.
- Avoid motion that competes with reading or task completion.
- Use consistent durations and easing.
- Animate state changes meaningfully.
- Use appropriate transitions for modals, drawers, menus, and page changes.
- Use loading skeletons only when they improve perceived loading and match the content structure.
- Respect `prefers-reduced-motion`.
- Avoid animations that cause layout shifts or reduce performance.
- Ensure motion works on lower-powered devices.

Suggested starting ranges, to be adjusted to context:
- Small microinteractions: 120–200 ms.
- Standard transitions: 180–300 ms.
- Larger transitions: 250–400 ms.

These are not mandatory timings. Choose motion based on the action and test the result.

## 11. Navigation and information architecture

- Navigation must be understandable and predictable.
- Use clear, familiar naming.
- Include only necessary navigation items.
- Reflect the actual product structure.
- Maintain consistent navigation patterns.
- Clearly indicate the current page or selected destination.
- Use breadcrumbs when they help users understand location in a deep hierarchy.
- Avoid hiding important actions in unnecessary menus.
- Avoid excessive nested navigation.
- Keep navigation consistent across pages.
- Adapt navigation appropriately for mobile.
- Make destinations and active states accessible.
- Ensure browser back/forward behavior works where applicable.
- Do not add routes or navigation items that lead nowhere.

## 12. Forms and input fields

- Use persistent, clear labels; do not rely only on placeholders.
- Provide useful placeholders only when they add information.
- Mark required fields clearly.
- Use the correct input type and autocomplete attributes.
- Group related fields logically.
- Keep forms as short as the task permits.
- Use appropriate controls: text inputs, checkboxes, radio groups, selects, date pickers, toggles, and so on.
- Do not use a dropdown when a small set of visible options would be clearer.
- Validate at an appropriate time.
- Show errors near the relevant field and explain how to fix them.
- Preserve entered values after validation errors.
- Show submission, loading, success, and failure states.
- Prevent accidental duplicate submissions.
- Ensure keyboard navigation and accessible labels.
- Do not use placeholder text as the only label.
- Do not clear user input unexpectedly.

## 13. Data visualization and dashboards

Only add a chart or metric when it answers a real user question or supports a real workflow.

- Choose chart types that match the data and comparison.
- Avoid 3D charts.
- Avoid charts added solely for visual decoration.
- Label axes and units clearly.
- Use meaningful legends and tooltips.
- Use a consistent, accessible color mapping.
- Show relevant date ranges and filters.
- Avoid unnecessary chart effects and decoration.
- Ensure labels and values are readable.
- Handle missing, partial, and zero data.
- Provide loading, empty, and error states.
- Make charts responsive.
- Provide an accessible textual summary or data alternative where practical.
- Do not fabricate values or imply sample data is live data.
- Use tabular numerals for aligned numerical values.
- Ensure dashboards prioritize the user's most important decisions and tasks, not vanity metrics.

## 14. Responsive design

Design responsive behavior deliberately. Do not merely shrink a desktop layout.

- Consider mobile, tablet, laptop, and wide desktop.
- Adapt navigation and content hierarchy for smaller screens.
- Prevent horizontal overflow.
- Use touch targets that are comfortably usable.
- Maintain readable typography and spacing.
- Reflow grids and columns appropriately.
- Adapt or transform wide tables intentionally.
- Ensure dialogs and drawers fit small viewports.
- Keep primary actions accessible.
- Test real viewport sizes, not only one arbitrary width.
- Ensure functionality remains available on mobile.
- Consider landscape orientation where relevant.
- Do not hide important information or actions without a good reason.

## 15. Real product UX and application states

The interface must work as a product, not merely look like a screenshot.

- Every page must have a clear purpose.
- Every component must solve a user problem or support a necessary structure.
- Every action must produce an understandable result.
- Avoid unnecessary features and unnecessary clicks.
- Keep workflows discoverable and predictable.
- Maintain consistent behavior across the product.
- Provide useful empty states with a next step where appropriate.
- Provide loading states for asynchronous operations.
- Provide meaningful error states and recovery actions.
- Provide success feedback.
- Provide disabled and permission-related states where needed.
- Preserve user input and context where possible.
- Provide undo when appropriate and feasible.
- Prevent accidental destructive actions.
- Avoid unnecessary confirmation dialogs.
- Do not create fake functionality.
- Do not leave dead buttons, fake links, or inert controls.
- Do not display fake notifications, fake live status, or fake data as real.
- Make important workflows easy to discover.
- Use realistic sample data only when clearly identified as sample/demo data.

## 16. Content and microcopy

- Write concise, human-readable interface text.
- Use consistent terminology throughout the product.
- Use clear labels that describe actions or information.
- Avoid generic AI-written descriptions and filler copy.
- Avoid unnecessary welcome messages and subtitles.
- Avoid marketing slogans inside task-focused application screens.
- Avoid repetitive text.
- Avoid vague messages such as "Something went wrong" when a more useful explanation is available.
- Avoid generic phrases such as "Unlock your productivity" unless they are genuinely part of the brand voice.
- Make empty-state instructions actionable.
- Use realistic examples relevant to the product.
- Do not invent testimonials, customer names, statistics, or trust claims.
- Respect the user's supplied product terminology and voice.

## 17. Accessibility and inclusive design

Accessibility is part of product quality, not a finishing touch.

- Use semantic HTML elements.
- Provide accessible names and labels for controls.
- Maintain sufficient color contrast.
- Do not rely on color alone to convey meaning.
- Ensure keyboard access to interactive functionality.
- Maintain a visible focus indicator.
- Use logical focus order.
- Support screen readers with appropriate semantics and ARIA only when needed.
- Use correct heading hierarchy.
- Provide alt text for informative images.
- Mark decorative assets appropriately.
- Associate form errors and help text with their inputs.
- Ensure dialogs manage focus correctly and can be dismissed appropriately.
- Respect reduced-motion preferences.
- Use readable text sizes and clear language.
- Avoid tiny or crowded touch targets.
- Test accessibility with available tools where possible.

Do not add ARIA roles or attributes that conflict with native HTML semantics.

## 18. Technical UI quality

- Use the existing framework and project architecture.
- Prefer semantic, maintainable components.
- Create reusable components when patterns genuinely repeat.
- Avoid over-abstraction for one-off elements.
- Maintain consistent design tokens and component variants.
- Avoid duplicated CSS and conflicting style systems.
- Avoid unnecessary dependencies.
- Keep design and business logic appropriately separated.
- Use correct HTML semantics.
- Avoid layout shifts.
- Optimize images, fonts, and assets.
- Avoid unnecessary rendering and expensive effects.
- Maintain consistent responsive breakpoints.
- Consider browser compatibility.
- Handle loading and asynchronous states correctly.
- Ensure forms, links, buttons, menus, dialogs, and navigation function.
- Keep code readable and easy to maintain.
- Do not rewrite unrelated code.
- Do not remove existing functionality to simplify the design.
- Follow the project's linting, formatting, and testing conventions.

## 19. Design systems and implementation resources

Do not invent a new design language from scratch if the project already has one. Reuse existing tokens and components.

Potential tools and references, only when suitable for the project's stack:

- **shadcn/ui** — reusable component foundations and patterns: https://ui.shadcn.com/
- **Radix UI** — accessible interaction primitives: https://www.radix-ui.com/
- **Lucide** — consistent icon family: https://lucide.dev/
- **React Bits** — creative React components and effects; use selectively: https://www.reactbits.dev/
- **Motion** — animation and interaction library: https://motion.dev/
- **Figma** — design references, component systems, and specifications: https://www.figma.com/

Do not install all of these by default. Inspect the project first. Use only what is useful and compatible.

### Design inspiration and reference sources

Use references to study real products, layouts, typography, composition, and interaction quality:

- Awwwards — https://www.awwwards.com/
- Behance — https://www.behance.net/
- Dribbble — https://dribbble.com/
- Mobbin — https://mobbin.com/
- Land-book — https://land-book.com/
- Lapa Ninja — https://www.lapa.ninja/

Reference rules:
- Prefer real, relevant product examples over random inspiration.
- Study why a design works: hierarchy, information density, spacing, navigation, and interaction.
- Do not copy a complete interface or brand identity.
- Do not use a reference as an excuse to ignore the user's requirements.
- Do not claim to have inspected a website or design if you did not actually access it.
- Use inspiration to make deliberate decisions, not to reproduce trends.

## 20. Product-specific design identity

Do not enforce one aesthetic across every application.

A black-and-white minimalist interface may suit one product, while another may need warmth, color, illustration, dense data, or a playful personality.

For each product:
- Respect its audience and use case.
- Respect the brand and existing visual identity.
- Choose a visual direction that supports the product's purpose.
- Make the interface distinct without sacrificing consistency.
- Keep the same quality standards while allowing different aesthetics.
- Do not impose a preferred palette or component style when the user has not asked for it.

The goal is not "make everything minimalist." The goal is "make everything intentional, coherent, usable, and well executed."

## 21. AI slop detection: visual red flags

During visual review, actively look for these common failure patterns:

- The page looks like a generic AI SaaS template.
- The same hero layout appears on every landing page.
- Every section is centered with a large heading and small subtitle.
- Every section is a rounded card.
- Every card has a shadow and gradient.
- Purple/blue/pink gradients appear without brand justification.
- There are glowing borders, glass panels, or blur effects everywhere.
- Random decorative blobs, circles, stars, or particles fill empty space.
- There are too many badges, pills, icons, and metric tiles.
- Every heading is oversized or bold.
- The page has too much empty space or arbitrary dense content.
- Components look copied from unrelated design systems.
- Spacing, border radii, and typography vary without reason.
- The interface looks attractive in a screenshot but is difficult to use.
- Buttons and controls look interactive but do nothing.
- Responsive behavior is broken or merely compressed.
- Placeholder data, fake charts, or meaningless content make the page look populated.
- Animations distract from the task.
- The design does not fit the product or audience.

When any red flag appears, identify the underlying problem and correct it. Do not merely remove color or decoration; improve hierarchy, composition, content, and interaction.

## 22. Mandatory final UI quality gate

Before reporting a UI task as complete, evaluate every applicable item:

### Product and design direction
- [ ] The product, user, and task are understood.
- [ ] The interface has a distinct visual identity appropriate to the product.
- [ ] The layout supports the real user workflow.
- [ ] The design follows the user's stated preferences and constraints.
- [ ] Existing product identity and design decisions are preserved.

### Visual quality
- [ ] Every component is necessary.
- [ ] Gradients, shadows, blur, and effects are justified.
- [ ] Cards and containers are not overused.
- [ ] Typography hierarchy is consistent.
- [ ] Spacing and alignment are consistent.
- [ ] Colors follow a coherent system.
- [ ] Icons use a consistent family and style.
- [ ] There is no unnecessary visual noise.
- [ ] The page does not resemble a generic AI template.

### Interaction and UX
- [ ] Buttons and links work.
- [ ] Navigation works.
- [ ] Forms validate and provide useful feedback.
- [ ] Loading, empty, success, error, and disabled states are handled where applicable.
- [ ] No fake or dead functionality remains.
- [ ] User input is preserved appropriately.
- [ ] Keyboard and focus behavior are usable.

### Responsive and accessibility
- [ ] Mobile layout has been considered and tested where possible.
- [ ] Tablet and desktop layouts are appropriate.
- [ ] There is no unintended horizontal overflow.
- [ ] Text and controls are readable and usable.
- [ ] Semantic HTML and accessible labels are used.
- [ ] Focus indicators and contrast are adequate.
- [ ] Reduced-motion preferences are respected.

### Technical and visual verification
- [ ] Existing components and tokens were reused appropriately.
- [ ] No unnecessary dependencies or unrelated refactors were introduced.
- [ ] Relevant build, lint, or tests were run where available.
- [ ] Actual rendered UI or screenshots were inspected where tools permit.
- [ ] Visual defects found during review were corrected.
- [ ] The final implementation does not regress unrelated parts of the application.

Do not mark an item as passed unless it was actually checked. If something could not be tested, record it as not verified rather than pretending it passed.

## 23. Final reporting requirements

When finishing a UI task, briefly report:

1. What pages/components were created or changed.
2. The design direction and important design-system decisions.
3. The meaningful interactions and states implemented.
4. The responsive and accessibility considerations addressed.
5. What tests, builds, or visual checks were actually performed.
6. Any remaining limitations or items not verified.

Do not claim that the UI is "pixel perfect", "fully accessible", "production ready", or visually verified unless the evidence supports that claim.

## 24. Compact decision rules

When making a design decision, ask:

- Does this help the user understand, navigate, decide, or act?
- Does this belong in this product?
- Is this consistent with the existing design system?
- Is there a simpler and clearer solution?
- Does this improve hierarchy or merely add decoration?
- Is the component necessary?
- Does the interaction communicate what will happen?
- Does it work with keyboard, touch, and assistive technology?
- Does it perform well on realistic devices?
- Would this still make sense if the visual effect were removed?

If an element has no clear purpose, remove it.

**Final standard:** A successful interface is not the one with the most effects, components, or visual trends. It is the one that best supports the user's goals through a coherent, distinctive, accessible, responsive, and carefully executed design.
