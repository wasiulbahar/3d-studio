# Web Quality, Accessibility & Performance

## Functional quality
Test navigation, internal routes, external links, forms, menus, buttons, modal dialogs, media controls, and responsive interactions. Remove dead controls and placeholder links before delivery.

## Accessibility essentials
- Use semantic landmarks and a logical heading hierarchy.
- Associate form controls with labels and provide clear error messages.
- Ensure all functionality is keyboard accessible.
- Show visible focus indicators.
- Maintain readable contrast and scalable text.
- Provide meaningful alt text; use empty alt text for decorative images.
- Respect prefers-reduced-motion and avoid flashing content.
- Do not communicate state through colour alone.

## Responsive checks
Test at least one narrow mobile width, one tablet/intermediate width, and one desktop width. Look for overflow, clipped text, inaccessible navigation, tiny tap targets, layout shifts, and media that overwhelms content.

## Performance checks
Optimise images, fonts, scripts, and video. Use responsive image sizes and lazy loading where appropriate. Avoid unnecessary client-side JavaScript. For 3D, cap pixel ratio, manage shadows and post-processing, and offer a fallback.

## Validation
Run available lint, type checks, tests, and production build. Use browser automation or manual browser inspection when available. Report what was actually tested. Do not claim WCAG compliance from a superficial check; describe checks performed and remaining limitations.
