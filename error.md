# QA Assessment Practice Report
**Candidate:** [Your Name]
**Date:** [Today's Date]
**Repository:** mdn/beginner-html-site-styled
**Branch:** qa-assessment-practice

## Summary
Performed manual testing on the local build of the site. Focused on responsiveness and accessibility compliance.

## Findings

### 1. [Accessibility] Missing Alt Text on Images
- **Severity:** Medium
- **Location:** `index.html` line 20 (approx)
- **Steps to Reproduce:**
  1. Open `index.html` in code editor.
  2. Locate the `<img>` tag.
- **Expected:** All images should have descriptive `alt` attributes for screen readers.
- **Actual:** The image tag lacks an `alt` attribute.
- **Recommendation:** Add `alt="Description of image"` to the tag.

### 2. [Responsiveness] Text Overflow on Mobile Width
- **Severity:** Low
- **Location:** Home Page
- **Steps to Reproduce:**
  1. Open site in Chrome.
  2. Resize window to 320px width (iPhone SE size).
- **Expected:** Text should wrap cleanly within the container.
- **Actual:** Some text touches the edge of the screen without padding.
- **Evidence:** [Attach screenshot if you want]

## Test Cases Passed
- [x] All navigation links redirect correctly.
- [x] CSS stylesheet loads successfully.
- [x] No console errors in Chrome DevTools.