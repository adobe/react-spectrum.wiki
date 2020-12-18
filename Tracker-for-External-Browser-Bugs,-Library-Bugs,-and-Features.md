## Original issues

This page will track the React Spectrum team's contributions to external non-Adobe libraries, browsers, and specifications.

| Type | Category | Name | URL | Author | Submit Date |
| ---- | -------- | ---- | --- | ------ | ----------- |
| Bug | Browser | Intl.NumberFormat formats ar-AE numbers differently from other browsers | https://bugs.webkit.org/show_bug.cgi?id=218139 | Rob Snow | 2020-10-23 |
| Bug | Browser | Mouse events not guaranteed to fire after pointer events | https://bugzilla.mozilla.org/show_bug.cgi?id=1675846 | Rob Snow | 2020-11-06 |
| Bug | Browser | Click fired on wrong element in responsive mode | https://bugs.chromium.org/p/chromium/issues/detail?id=1150073 | Rob Snow | 2020-11-17 |
| Bug | Browser | PointerDown not fired after PointerUp on disabled form element | https://bugs.webkit.org/show_bug.cgi?id=219188 | Rob Snow | 2020-11-19 |
| Bug | Browser | Safari on iOS fires "pointerenter" with mouse pointerType in addition to touch | https://bugs.webkit.org/show_bug.cgi?id=214609 | Devon Govett | 2020-07-21 |
| Bug | Browser | Safari/VoiceOver BUG: WAI-ARIA Listbox option with aria-labelledby announces as only "text" | https://bugs.webkit.org/show_bug.cgi?id=209279 | Michael Jordan | 2020-03-19 |
| Bug | Browser | aria-modal="true" autofocuses the first focusable child when inside an iframe | https://bugs.webkit.org/show_bug.cgi?id=211934 | Devon Govett | 2020-05-14 |
| Bug | Browser | Accessible Name incorrect when self-reference and use aria-label and value | https://bugs.chromium.org/p/chromium/issues/detail?id=1159567 | James Nurthen | 2020-12-16 |
| Bug | Library | React 17.0.0-rc.1 checkboxes and radio groups sometimes fire onChange incorrectly | https://github.com/facebook/react/issues/19841 | Devon Govett | 2020-09-15 |
| Bug | Library | `autoFocus` not being applied | https://github.com/testing-library/preact-testing-library/issues/27 | Niklas Mischnic | 2020-08-25 |
| Bug | Library | input type=checkbox cannot be a controlled component | https://github.com/preactjs/preact/issues/2714 | Niklas Mischnic | 2020-08-24 |
| Bug | Library | Infinite loop caused by unstable context value | https://github.com/preactjs/preact/issues/2715 | Niklas Mischnic | 2020-08-25 |
| Bug | Library | onKeyDownCapture and onKeyDown overwrite each other | https://github.com/preactjs/preact/issues/2739 | Niklas Mischnic | 2020-09-02 |
| PR | Library | Fix capturing and non-capturing listeners on the same element | https://github.com/preactjs/preact/pull/2740 | Devon Govett | 2020-09-09 |
| PR | Library | Fire mouse events with the correct properties | https://github.com/testing-library/user-event/pull/296 | Devon Govett | 2020-05-22 |
| Feat | Library | Option to use prerender where available? | https://github.com/GoogleChromeLabs/quicklink/issues/191 | Devon Govett | 2020-07-12 |
| Bug | Spec | Update focusin/focusout event order to match implementations? | https://github.com/w3c/uievents/issues/276 | Devon Govett | 2020-08-25 |
| Feat | Spec | Add graphics units to NumberFormat | https://github.com/tc39/ecma402/issues/503 | Devon Govett | 2020-09-15 |
| Feat | Spec | Add locale sensitive substring matching functions to Intl.Collator | https://github.com/tc39/ecma402/issues/506 | Devon Govet| 2020-10-12 |

## Duplicate issues

These are issues that were not originally opened by the React Spectrum team, but that we ran into.

| Type | Category | Name | URL | Author | Comment Date |
| ---- | -------- | ---- | --- | ------ | ------------ |
| Feat | Browser | ImplementWheelEvent.webkitDirectionInvertedFromDevice  | https://bugs.chromium.org/p/chromium/issues/detail?id=156551 | Devon Govett | 2020-10-29 |
| Feat | Spec | Expose 'direction-inversion' in wheel events | https://github.com/w3c/uievents/issues/57 | Devon Govett | 2020-10-29 |
| Bug | Library | Mouseenter event not triggered when cursor moves from disabled button | https://github.com/facebook/react/issues/10109 | Rob Snow | 2020-12-1 |
| Bug | Browser | AX: aria-label and aria-labelledby ignored when for-id association present on form input | https://bugs.webkit.org/show_bug.cgi?id=172464 | Devon Govett | 2020-12-17 |