# Interaction and accessibility

Determine the accessibility target from project requirements. In its absence, propose an explicit target and disclose it before claiming conformance. Consult the target's authoritative criteria for measurements and exceptions. Useful starting references are [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and native platform guidance for native interfaces.

Check relevant idle, hover, focus, selected, disabled, pending, success, error, and empty states. Test keyboard navigation, accessible names, focus order and restoration, screen-reader semantics, input recovery, zoom, reflow, and pointer operation as applicable. Native semantics reduce the amount of custom behavior that must be implemented and verified.

Measure contrast from resolved foreground and adjacent background values. Transparent layers and imagery require rendered sampling. Record criterion, state, ratio, threshold, and evidence. A screenshot can support visual contrast inspection but cannot establish accessible names or keyboard operation.

Motion should communicate state or spatial relationships and respect reduced-motion settings. Check interruption and repeated triggering for animated interactions. Select duration and easing for the actual interaction and platform. Motion identity remains product-specific.

Use applicable project or external accessibility requirements as requirement sources in validation records. This foundation intentionally avoids duplicating a full accessibility standard as Harmonia policies.
