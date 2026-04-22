This page will track the React Spectrum team's contributions to external non-Adobe libraries, browsers, and specifications.

## Original issues

These are issues that were originally found, reported, and worked around by the React Spectrum team.

| Type | Category | Project | Name | Author | Submit Date |
| ---- | -------- | ------- | ---- | ------ | ----------- |
| Bug | Browser   | WebKit  | [Intl.NumberFormat formats ar-AE numbers differently from other browsers](https://bugs.webkit.org/show_bug.cgi?id=218139) | Rob Snow | 2020-10-23 |
| Bug | Browser   | WebKit  | [PointerDown not fired after PointerUp on disabled form element](https://bugs.webkit.org/show_bug.cgi?id=219188) | Rob Snow | 2020-11-19 |
| Bug | Browser   | WebKit  | [Safari on iOS fires "pointerenter" with mouse pointerType in addition to touch](https://bugs.webkit.org/show_bug.cgi?id=214609) | Devon Govett | 2020-07-21 |
| Bug | Browser   | WebKit  | [Safari/VoiceOver BUG: WAI-ARIA Listbox option with aria-labelledby announces as only "text"](https://bugs.webkit.org/show_bug.cgi?id=209279) | Michael Jordan | 2020-03-19 |
| Bug | Browser   | WebKit  | [aria-modal="true" autofocuses the first focusable child when inside an iframe](https://bugs.webkit.org/show_bug.cgi?id=211934) | Devon Govett | 2020-05-14 |
| Bug | Browser   | WebKit  | [CSS hover and "pointer: fine" media queries do not evaluate to true with iOS 13.4 mouse support](https://bugs.webkit.org/show_bug.cgi?id=209292) | Devon Govett | 2020-03-19 |
| Bug | Browser   | WebKit  | [AX: Radiogroup orientation horizontal left and right arrow keys go the wrong way in RTL](https://bugs.webkit.org/show_bug.cgi?id=212560) | Rob Snow | 2020-05-29 |
| Bug | Browser   | WebKit  | [AX: Updating aria-hidden on a role="row" is not reflected in VoiceOver on iOS](https://bugs.webkit.org/show_bug.cgi?id=222623) | Devon Govett | 2021-03-02 |
| Bug | Browser   | WebKit  | [AX: Pointer events are not fired by VoiceOver inside iframe](https://bugs.webkit.org/show_bug.cgi?id=222627) | Devon Govett | 2021-03-02 |
| Bug | Browser   | WebKit  | [pointercancel event not fired on drag start](https://bugs.webkit.org/show_bug.cgi?id=222632) | Devon Govett | 2021-03-02 |
| Bug | Browser   | WebKit  | [Auto scroll on drag should be enabled on macOS](https://bugs.webkit.org/show_bug.cgi?id=222636) | Devon Govett | 2021-03-02 |
| Bug | Browser   | WebKit  | [Intl.DateTimeFormat incorrectly parses patterns with 'h' literal](https://bugs.webkit.org/show_bug.cgi?id=229313) | Devon Govett | 2021-08-19 |
| Bug | Browser   | WebKit  | [dragleave and drop events are not fired if dropEffect is set to link on iOS](https://bugs.webkit.org/show_bug.cgi?id=244701) | 2022-09-01 |
| Bug | Browser   | WebKit  | [AX: Label of aria grid is not announced when contained within a main landmark](https://bugs.webkit.org/show_bug.cgi?id=239920) | Devon Govett | 2022-04-29 |
| Bug | Browser   | WebKit  | [ Intl.DateTimeFormat returns ethiopic-amete-alem rather than ethioaa for calendar in resolvedOptions](https://bugs.webkit.org/show_bug.cgi?id=241564) | Devon Govett | 2022-06-13 |
| Bug | Browser   | WebKit  | [Regression in Safari 18: all: revert-layer breaks due to style changes on parent elements](https://bugs.webkit.org/show_bug.cgi?id=280307) | Devon Govett | 2024-09-24 |
| Bug | Browser   | WebKit  | [bdo element uses bidi-override instead of isolate-override](https://bugs.webkit.org/show_bug.cgi?id=283765) | Devon Govett | 2024-11-27 |
| Bug | Browser   | WebKit  | [Safari 18 regression: all: revert-layer is broken when CSS properties are inherited](https://bugs.webkit.org/show_bug.cgi?id=283942) | Devon Govett | 2024-12-02 |
| Bug | Browser   | WebKit  | [all: revert-layer breaks em-based sizing units in SVGs](https://codepen.io/devongovett/pen/PwYWMrV) | Devon Govett | 2024-12-17 |
| Bug | Browser   | WebKit  | [Incorrect date formatting in Gregorian-derived calendars before 1582](https://bugs.webkit.org/show_bug.cgi?id=293431) | Devon Govett | 2025-05-22 |
| Bug | Browser   | Firefox | [Mouse events not guaranteed to fire after pointer events](https://bugzilla.mozilla.org/show_bug.cgi?id=1675846) | Rob Snow | 2020-11-06 |
| Bug  | Browser | Firefox | [[Bug] Talkback doesn't explicitly announce aria-disabled `li` element](https://bugzilla.mozilla.org/show_bug.cgi?id=1689718) | Daniel Lu| 2021-01-29 |
| Bug  | Browser | Firefox | [selectstart event does not fire for Select All command](https://bugzilla.mozilla.org/show_bug.cgi?id=1742153) | Devon Govett | 2021-11-19 |
| Bug | Browser   | Chrome  | [Accessible Name incorrect when self-reference and use aria-label and value](https://bugs.chromium.org/p/chromium/issues/detail?id=1159567) | James Nurthen | 2020-12-16 |
| Bug | Browser   | Chrome  | [VisualViewport resize event never fires inside an iframe](https://bugs.chromium.org/p/chromium/issues/detail?id=1217424) | Devon Govett | 2021-06-07 |
| Bug | Browser   | Chrome  | [Intl.DateTimeFormat formatting time that matches timezone offset produces 24:00:00](https://bugs.chromium.org/p/chromium/issues/detail?id=1045791#c7) | Devon Govett | 2021-08-19 |
| Bug | Browser   | Chrome  | [Intl.DisplayNames returns original string for non-country regions](https://bugs.chromium.org/p/chromium/issues/detail?id=1265993) | Devon Govett | 2021-11-02 |
| Bug | Browser | Chrome  | [ondragstart still fires when pointerdown and mousedown events are defaultPrevented](https://bugs.chromium.org/p/chromium/issues/detail?id=1304488) | Daniel Lu | 2022-03-08 |
| Bug | Browser | Chrome  | [Touch-drag: dragend's dataTransfer's dropEffect is always "none", even when set in dragover](https://bugs.chromium.org/p/chromium/issues/detail?id=1353951) | Daniel Lu | 2022-08-17 |
| Bug | Browser   | Chrome  | [dataTransfer.effectAllowed is always "copyMove" on Android](https://bugs.chromium.org/p/chromium/issues/detail?id=1359182) | Devon Govett | 2022-09-01 |
| Bug | Browser   | Chrome  | [Extraneous blur events fired by VoiceOver with relatedTarget null](https://bugs.chromium.org/p/chromium/issues/detail?id=1473752) | Devon Govett | 2023-08-17 |
| Bug | Browser   | Chrome  | [Incorrect date formatting in Gregorian-derived calendars before 1582](https://issues.chromium.org/issues/419464498) | Devon Govett | 2025-05-22 |
| Bug | AT   | Talkback  | [Talkback does not act correctly for input type=range which have different max and min](https://issuetracker.google.com/issues/175959402) | James Nurthen | 2020-12-18 |
| Bug | AT   | Talkback  | [Talkback acts strangely when step used with input type=range](https://issuetracker.google.com/issues/175917356) | James Nurthen | 2020-12-18 |
| Bug | AT   | Talkback  | [Talkback cannot reduce a slider with negative range](https://issuetracker.google.com/issues/175930703) | James Nurthen | 2020-12-18 |
| Bug | AT   | Talkback  | [Talkback not reading aria-valuetext on an input type=range](https://issuetracker.google.com/issues/175917355) | James Nurthen | 2020-12-18 |
| Bug  | AT       | WebKit | [AX: VoiceOver for iOS does not announce required state for an input with both aria-required="true" and aria-roledescription](https://bugs.webkit.org/show_bug.cgi?id=221065) | Michael Jordan | 2021-01-27 |
| Bug  | AT       | WebKit | [AX: [iOS] [VoiceOver] [Safari] Element with role="spinbutton" announces with value as a percent, even when no aria-valuemin or aria-valuemax is defined](https://bugs.webkit.org/show_bug.cgi?id=221102) | Michael Jordan | 2021-01-28 |
| Bug  | AT       | WebKit | [AX: [iOS] [VoiceOver] [Safari] VoiceOver miscalculates hit target of elements within a Storybook iframe, resulting in unexpected input with the wrong item selected](https://bugs.webkit.org/show_bug.cgi?id=223202) | Michael Jordan | 2021-03-15 |
| Bug | Library   | React   | [React 17.0.0-rc.1 checkboxes and radio groups sometimes fire onChange incorrectly](https://github.com/facebook/react/issues/19841) | Devon Govett | 2020-09-15 |
| Bug | Library   | Preact  | [`autoFocus` not being applied](https://github.com/testing-library/preact-testing-library/issues/27) | Niklas Mischkulnig | 2020-08-25 |
| Bug | Library   | Preact  | [input type=checkbox cannot be a controlled component](https://github.com/preactjs/preact/issues/2714) | Niklas Mischkulnig | 2020-08-24 |
| Bug | Library   | Preact  | [Infinite loop caused by unstable context value](https://github.com/preactjs/preact/issues/2715) | Niklas Mischkulnig | 2020-08-25 |
| Bug | Library   | Preact  | [onKeyDownCapture and onKeyDown overwrite each other](https://github.com/preactjs/preact/issues/2739) | Niklas Mischkulnig | 2020-09-02 |
| PR | Library    | Preact  | [Fix capturing and non-capturing listeners on the same element](https://github.com/preactjs/preact/pull/2740) | Devon Govett | 2020-09-09 |
| PR | Library    | Testing library | [Fire mouse events with the correct properties](https://github.com/testing-library/user-event/pull/296) | Devon Govett | 2020-05-22 |
| Feat | Library  | Quicklink | [Option to use prerender where available?](https://github.com/GoogleChromeLabs/quicklink/issues/191) | Devon Govett | 2020-07-12 |
| Bug | Spec      | UI Events | [Update focusin/focusout event order to match implementations?](https://github.com/w3c/uievents/issues/276) | Devon Govett | 2020-08-25 |
| Feat | Spec     | ECMA 402 | [Add graphics units to NumberFormat](https://github.com/tc39/ecma402/issues/503) | Devon Govett | 2020-09-15 |
| Feat | Spec     | ECMA 402 | [Add locale sensitive substring matching functions to Intl.Collator](https://github.com/tc39/ecma402/issues/506) | Devon Govett | 2020-10-12 |
| Feat | Spec     | ECMA 402 | [Accessing the sequence of eras of a calendar](https://github.com/tc39/ecma402/issues/598) | Devon Govett | 2021-08-19 |
| Feat | Spec     | HTML | [Support multiple items of the same type in DataTransfer API for drag and drop](https://github.com/whatwg/html/issues/6136) | Devon Govett | 2020-11-08 |
| Feat | Spec     | UI Events | [A way to determine what the value of an input will be if `beforeinput` is not prevented](https://github.com/w3c/uievents/issues/289) | Devon Govett | 2021-01-22 |
| Bug | Spec     | UI Events | [visibilitychange fired in different order when arriving vs departing](https://bugzilla.mozilla.org/show_bug.cgi?id=1708864) | Rob Snow | 2021-04-30 |
| Bug | Spec     | UI Events | [visibilitychange fires in a bad order](https://bugs.webkit.org/show_bug.cgi?id=225265) | Rob Snow | 2021-04-30 |
| Bug | Spec     | ECMA 402  | [Default hour-cycle computation can resolve to non-preferred hour format](https://github.com/tc39/ecma402/issues/402) | Devon Govett | 2021-08-19 |
| Bug | Spec     | ECMA 402  | [Gregorian cutover date](https://github.com/tc39/ecma402/issues/1003) | Devon Govett | 2025-05-21 |
| Bug | Spec     | Temporal  | [Should PlainYearMonth throw when adding days?](https://github.com/tc39/proposal-temporal/issues/1731) | Devon Govett | 2021-08-19 |
| Bug | Spec     | Typescript | [ResolvedNumberFormatOptions is missing currencySign option](https://github.com/microsoft/TypeScript/issues/43958) | Rob Snow | 2021-05-4 |
| Bug | Node     | NumberFormat | [Intl.NumberFormat resolvedOptions style is wrong](https://github.com/nodejs/node/issues/39050) | Rob Snow | 2021-06-15 |
| Bug | AT   | Talkback  | [Click event from TalkBack double tap doesn't have the correct default PointerEvent attributes](https://bugs.chromium.org/p/chromium/issues/detail?id=1271444) | Daniel Lu | 2021-11-12 |

## Duplicate issues

These are issues that were not originally opened by the React Spectrum team, but that we ran into and worked around.

| Type | Category  | Project | Name | Author | Comment Date |
| ---- | --------- | ------- | ---- | ------ | ------------ |
| Bug  | Browser   | WebKit  | [AX: aria-label and aria-labelledby ignored when for-id association present on form input](https://bugs.webkit.org/show_bug.cgi?id=172464) | Devon Govett | 2020-12-17 |
| Bug  | Browser   | WebKit  | [Clicking on a non-text input element does not give it focus](https://bugs.webkit.org/show_bug.cgi?id=22261) |
| Bug  | Browser   | WebKit  | [releasePointerCapture() not working for implicit capture; can't opt-in to pointerenter/leave for touches](https://bugs.webkit.org/show_bug.cgi?id=199803) |
| Bug  | Browser   | WebKit  | [AX: activedescendant on combobox not honored correctly in VoiceOver](https://bugs.webkit.org/show_bug.cgi?id=167671) |
| Bug  | Browser   | WebKit  | [aria-selected options in listboxes not properly announced](https://bugs.webkit.org/show_bug.cgi?id=209076) | James Nurthen | 2020-10-07 |
| Bug  | Browser   | WebKit  | [AX: combobox aria-activedescendant is not read in VoiceOver unless the listbox has `display: none` until input has focus](https://bugs.webkit.org/show_bug.cgi?id=209975) |
| Feat | Browser   | WebKit  | [Enable ability to prevent scrolling in Element.focus()](https://bugs.webkit.org/show_bug.cgi?id=178583) |
| Bug  | Browser   | WebKit  | [PointerEvent has 0 as pressure when the input device is not pressure-sensitive](https://bugs.webkit.org/show_bug.cgi?id=206216) | Daniel Lu | 2021-11-10 |
| Bug  | Browser   | WebKit  | [Interop issue with position: sticky within contain: paint](https://bugs.webkit.org/show_bug.cgi?id=238016)
| Bug  | Browser | WebKit | [dataTransfer.effectAllowed returns "all" when it's set to "copy" or "move" during dragstart](https://bugs.webkit.org/show_bug.cgi?id=178058) | Devon Govett | 2022-09-01 |
| Bug  | Browser | WebKit | [modifier key state flags do not function on drag events](https://bugs.webkit.org/show_bug.cgi?id=77465) | Devon Govett | 2022-09-01 |
| Bug  | Browser | WebKit | [MouseEvent altKey property only changes on dragStart](https://bugs.webkit.org/show_bug.cgi?id=202418) | Devon Govett | 2022-09-01 |
| Bug  | Browser   | Chrome  | [Meter element, and new ARIA meter role, should be exposed via IA2_ROLE_LEVEL_BAR; not ROLE_SYSTEM_PROGRESSBAR](https://bugs.chromium.org/p/chromium/issues/detail?id=944542) |
| Bug  | Browser   | Chrome  | [compositions should end with "insertFromComposition" input events](https://bugs.chromium.org/p/chromium/issues/detail?id=1022204) | Devon Govett | 2021-01-28 |
| Bug  | Browser   | Chrome  | [Intl.DateTimeFormat formatting time that matches timezone offset produces 24:00:00](https://bugs.chromium.org/p/chromium/issues/detail?id=1045791) | Devon Govett | 2021-07-14 |
| Bug  | Browser   | Firefox | [The left and right keyboard navigation of radio buttons is backwards.](https://bugzilla.mozilla.org/show_bug.cgi?id=1603156) |
| Bug  | Browser   | Firefox | [calling this.blur() in onfocus handler or this.focus() in an onblur handler do not work](https://bugzilla.mozilla.org/show_bug.cgi?id=53579) |
| Bug  | Browser   | Firefox | [[css-grid][flex]Intrinsic size on grid-subflex / subbitem keeps the image width whilst image is resized.](https://bugzilla.mozilla.org/show_bug.cgi?id=1436180) | Rob Snow | 2021-8-20 |
| Bug  | Browser | Firefox | [Intl.DateTimeFormat: wrong era "A" instead of "AD" for Gregorian calendar using `era: 'short'` option](https://bugzilla.mozilla.org/show_bug.cgi?id=1752253) | Devon Govett | 2022-05-19 |
| Bug  | Browser | Firefox | [Keypress not recognised as user event for popup blocker](https://bugzilla.mozilla.org/show_bug.cgi?id=257870) | Devon Govett | |
| Bug  | Library   | React   | [Mouseenter event not triggered when cursor moves from disabled button](https://github.com/facebook/react/issues/10109) | Rob Snow | 2020-12-1 |
| Feat | Browser   | Chrome  | [ImplementWheelEvent.webkitDirectionInvertedFromDevice ](https://bugs.chromium.org/p/chromium/issues/detail?id=156551) | Devon Govett | 2020-10-29 |
| Feat | Browser   | Firefox | [HTML `<meter>` not spoken by screen readers](https://bugzilla.mozilla.org/show_bug.cgi?id=1460378)
| Feat | Spec      | UI Events | [Expose 'direction-inversion' in wheel events](https://github.com/w3c/uievents/issues/57) | Devon Govett | 2020-10-29 |
| Bug  | Spec      | ARIA    | [Combobox shouldn't need aria-controls until the popup is rendered](https://github.com/w3c/aria/issues/1334) | James Nurthen | 2020-10-07 |
| Bug  | AT  | aXe | [Bug: does not correctly handle the option to have elements with role="group" in a listbox context ARIA 1.2](https://github.com/dequelabs/axe-core/issues/3152) |   | 2021-9-7 |
| BUG  | Browser  | Firefox | [overflow:auto causes DIV to get tab focus even if it has no scrollbars](https://bugzilla.mozilla.org/show_bug.cgi?id=616594) |   |   |

## Original issues we haven't tried to fix yet

These are issues that were originally opened by the React Spectrum team and we haven't determined a fix for.

| Type | Category | Project | Name | Author | Submit Date |
| ---- | -------- | ------- | ---- | ------ | ----------- |
| Bug | Browser   | Firefox | [Click fired on wrong element in touch compared to mouse](https://bugzilla.mozilla.org/show_bug.cgi?id=1692033) | Rob Snow | 2021-02-10 |
| Bug | Browser   | Chrome  | [Click fired on wrong element in responsive mode](https://bugs.chromium.org/p/chromium/issues/detail?id=1150073) | Rob Snow | 2020-11-17 |
| Bug | Browser   | WebKit  | [AX: Safari/VoiceOver: Table headers aria-describedby isn't announced by VoiceOver](https://bugs.webkit.org/show_bug.cgi?id=228573) | Daniel Lu | 2021-07-28 |
| Bug | AT   | VoiceOver  | [AX: [macOS][Accessibility][VoiceOver] VoiceOver fails to announce selected state for rows within WAI-ARIA data grid](https://bugs.webkit.org/show_bug.cgi?id=235068) | Michael Jordan | 2021-01-05 |
| Bug | AT   | VoiceOver  | [AX: VoiceOver does not announce row/column header and index information when navigating focusable rows or cells within WAI-ARIA data grid](https://bugs.webkit.org/show_bug.cgi?id=236790) | Michael Jordan | 2021-02-17 |
| Bug | AT   | VoiceOver  | [AX: VoiceOver table navigation breaks when a virtualized data grid scrolls](https://bugs.webkit.org/show_bug.cgi?id=236865) | Michael Jordan | 2021-02-18 |
| Bug | AT   | VoiceOver  | [Talkback doesn't fire a click on a visually hidden element with specific devices](https://issuetracker.google.com/issues/229646660) | Daniel Lu | 2022-04-19 |
| Bug | Browser   | WebKit  | [Text within dragged element is dimmed on iPad](https://bugs.webkit.org/show_bug.cgi?id=223595) | Devon Govett | 2021-03-22  |
| Bug | Browser   | Firefox  | [Incorrect height measured when "overflow" style is changed in textarea](https://bugzilla.mozilla.org/show_bug.cgi?id=1787062) | Daniel Lu | 2022-08-24  |
| Bug | Browser   | Firefox  | [Scroll position of textarea is lost if "overflow" style is modified](https://bugzilla.mozilla.org/show_bug.cgi?id=1787969) | Daniel Lu | 2022-08-29  |
| Bug | Browser   | Firefox  | [Click count (event.detail) is different compared to Chrome/Safari when clicking a label element](https://bugzilla.mozilla.org/show_bug.cgi?id=1796300) | Rob Snow | 2022-10-19  |
| Bug | AT   | Talkback  | [Element with role=link is not available when swiping through page](https://issuetracker.google.com/issues/267670776?pli=1) | James Nurthen| 2023-2-2  |
| Bug | AT   | Talkback  | [Talkback is unable to access combobox dropdown options via swiping left/right](https://issuetracker.google.com/issues/274660397) | Daniel Lu| 2023-3-21  |
| Bug | Browser   | Firefox  | [Indeterminate progress bar gets set a value of 50](https://bugzilla.mozilla.org/show_bug.cgi?id=1859925) | Yihui Liao | 2023-10-18  |
| Bug | Browser   | Chrome  | [Calling scrollIntoView on container with scrollPadding causes the contents to erroneously scroll](https://issues.chromium.org/issues/365913982) | Daniel Lu | 2024-9-11  |
| Bug | AT   | Talkback  | [Moving the Talkback cursor in a listbox/gridlist causes the whole list to scroll excessively](https://issuetracker.google.com/issues/483423891) | Daniel Lu | 2026-2-10  |
| Bug | Browser   | Chrome  | [Scrolling the page with trackpad while dragging a item is very choppy in MacOS Tahoe](https://issues.chromium.org/issues/505313370) | Daniel Lu | 2026-4-22  |


## Duplicate issues we're trying to fix

These are issues that were not originally opened by the React Spectrum team, but that we ran into and are submitting fixes for.

| Type | Category  | Project | Name | Author | Comment Date |
| ---- | --------- | ------- | ---- | ------ | ------------ |
| Bug  | CSS Preprocesser   | reduce-css-calc  | ~[Fix Parse error on custom property fallback](https://github.com/MoOx/reduce-css-calc/pull/68)~ Fix in postcss-calc once spectrum-css upgrades | Rob Snow | 2020-12-18 |
| Bug  | Browser   | Webkit  | ~[pointerdown events are not fired for clicks that follow a drag&drop](https://bugs.webkit.org/show_bug.cgi?id=202287)~ | - | 2019-09-26 |

## Issues that we've encountered and haven't tried to fix/workaround yet

| Type | Category  | Project | Name | Author | Comment Date |
| ---- | --------- | ------- | ---- | ------ | ------------ |
| Bug  | Browser | Chrome | [Issue 1293803: Drag event handlers stop working when using custom MIME type with setData on dragstart](https://bugs.chromium.org/p/chromium/issues/detail?id=1293803)
| Bug  | AT | Webkit | [Bug 190437 - AX: VoiceOver does not perceive changes to text node content in HTML headings and ARIA headings](https://bugs.webkit.org/show_bug.cgi?id=190437) Seems to be fixed in iOS 15 | - | - |
| Bug  | Browser | Chrome | [Issue 229301: Touch initiated drag and drop doesn't work on Windows with touch screen](https://bugs.chromium.org/p/chromium/issues/detail?id=229301&q=dragstart%20touch&can=2) | - | - |
| Bug  | Browser | Chrome | [sticky + scroll padding + scrollIntoView = bug](https://issues.chromium.org/issues/40067778) | - | - |
| Bug  | Browser | Safari | [scroll-padding causes unwanted scroll on sticky elements](https://bugs.webkit.org/show_bug.cgi?id=272799) | - | - |
| Bug  | Browser | Safari | [VoiceOver focus issue in Safari 26 modal dialogs](https://bugs.webkit.org/show_bug.cgi?id=311125) | - | - |