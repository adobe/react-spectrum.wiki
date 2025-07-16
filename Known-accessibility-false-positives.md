This page tracks the known accessibility false positives that occur within React Spectrum.


***

### ListBox

**Error Message:**

    Ensures elements with an ARIA role that require child roles contain them

    Ensures elements with an ARIA role that require parent roles are contained by them

**Root Cause:**

WAI-ARIA 1.1 does not support groups with listbox, but [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/#listbox) adds support for groups of options within listbox.

**Related Links:**

Issue raised with axe-core: https://github.com/dequelabs/axe-core/issues/3152
PR merged: https://github.com/dequelabs/axe-core/pull/3195

**Resolution**

Still broken, awaiting release of the  merged [fix](https://github.com/dequelabs/axe-core/pull/3195).


***


### RadioGroup

**Error Message:**

    ARIA attribute is not allowed: aria-orientation="vertical"

**Root Cause:**

axe-core version 3.5.1 doesn't allows aria-orientation="vertical" on radiogroups but the [WAI-ARIA 1.2 spec](https://www.w3.org/TR/wai-aria-1.2/#radiogroup) lists it as a supported property.

**Related Links**

Issue raised with axe-core: https://github.com/dequelabs/axe-core/issues/2145

**Resolution:**

Fixed

***

### Picker

**Error Message:**

    Ensures aria-hidden elements do not contain focusable elements

**Root Cause:**

There is a HiddenSelect (a div with "aria-hidden") in our Picker used to facilitate browser form autocomplete. The hidden element will automatically shift focus to the Picker on focus but aXe has no way of knowing this and thus throws the error.

**Related Links**

HiddenSelect: https://github.com/adobe/react-spectrum/blob/main/packages/@react-aria/select/src/HiddenSelect.tsx

**Resolution:**

No workaround as of yet. The problematic element is automatically labeled with the following data attribute referencing the equivalent AXE rule: `data-a11y-ignore="aria-hidden-focus"`. Please use this data attribute to exclude the element from your automated accessibility testing tools.

***

### Menus and Overlays

**Error Message:**

    Ensures aria-hidden elements do not contain focusable elements

**Root Cause:**

When an overlay is open, we apply "aria-hidden" to elements outside of the overlay (including the Provider div) to hide them from assistive technology. This triggers an aXe error since those elements may contain focusable elements  

**Related Links**

https://github.com/adobe/react-spectrum/blob/main/packages/@react-aria/overlays/src/ariaHideOutside.ts

**Resolution:**

No workaround as of yet.

***

### TableView

**Error Message:**

    Certain ARIA roles must contain particular children.

**Root Cause:**

The TableView body div has a `tabIndex={-1}` applied to it to prevent it from being tabbable in FireFox. This however causes the axe dev tools plugin to list that node as an issue, presumably since a (programatically) focusable + presentational element is exposed with [implicit native semantics](https://www.digitala11y.com/presentation-role/) and thus said body div is expected to have one of the grid supported child roles (row/rowgroup). 

**Related Links**

https://github.com/adobe/react-spectrum/pull/3520

**Resolution:**

No workaround as of yet.


**Error Message:**

    Scrollable region must have keyboard access.

**Root Cause:**

The scrollable region of TableView is inside the table. When a TableView first renders, the outer most element is focusable so that we can move focus where it needs to go inside the TableView depending on if the TableView is full, empty, or empty with a focusable element in the empty message. Once a user keyboard navigates to the TableView, focus will move inside appropriately and a focusable element will be inside the scrolling region, fulfilling this requirement.

**Related Links**

**Resolution:**

No way to mute message at this time.

***

### Meter

**Error Message:**

    Elements must only use supported ARIA attributes

**Root Cause:**

This is a bug in AXE.

**Related Links**

https://github.com/dequelabs/axe-core/issues/3768

**Resolution:**

No workaround as of yet.
