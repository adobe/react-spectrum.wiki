## Why can't I put a Tooltip around any element?

Tooltips need to be accessible to keyboard and screen reader users, so we want to ensure that they are only placed on focusable and hoverable elements. For example, plain text on a page isn't focusable, so keyboard and screen reader users would be unable to access the information in that tooltip.

If you need to display some additional context, consider using [ContextualHelp](https://react-spectrum.adobe.com/react-spectrum/ContextualHelp.html).

## Why don't my tooltips appear on Mobile?

Tooltips are displayed on hover and on keyboard focus. These do not exist in touch interactions common to mobile devices. Tooltips should not be used for critical information; instead, consider using [ContextualHelp](https://react-spectrum.adobe.com/react-spectrum/ContextualHelp.html).

## Why don't Buttons use a pointer cursor?

This matches Spectrum's cursor guidelines, which specify that most clickable elements (with the exception of links), should use an arrow cursor for all states, including hover and down.

The intent is to better match native browser `<button>` behavior, the [CSS spec](https://www.w3.org/TR/CSS2/ui.html), [Microsoft interface guidelines](https://docs.microsoft.com/en-us/windows/apps/design/input/mouse-interactions#cursors) and [Apple interface guidelines](https://developer.apple.com/design/human-interface-guidelines/inputs/pointing-devices/).
 