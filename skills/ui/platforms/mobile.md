# Mobile (Flutter, React Native, Android native)

## Build
- Reuse the project's theme and components. Put style colours and type in the theme (ThemeData, shared tokens, Compose theme or XML resources), not in screens.
- Don't add a UI package without asking.

## Layout
- Respect safe areas, system bars and the keyboard. The focused input and main action stay reachable.
- Put the primary action within thumb reach.
- Check a 360 wide screen and a larger one. Lists scroll; nothing overflows.

## Platform behaviour
- Follow native back gestures and navigation on each platform.
- Touch targets: at least 48dp on Android, 44pt on iOS.
- Use bottom sheets for short choices, full screens for long forms.

## Accessibility
- Text follows the system font size. Check at large size for clipping.
- Label icon-only buttons for screen readers.
- Respect reduced motion.

## Speed
- Build long lists lazily. Size and cache images.
- Every tap gives visible feedback. Show offline and slow-network states.
