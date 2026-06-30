# Contributing to XSS Cheatsheet

Thank you for helping make this the best XSS reference on GitHub. Every contribution — from fixing a typo to adding a new bypass technique — is valued.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [What We're Looking For](#what-were-looking-for)
- [What We're NOT Looking For](#what-were-not-looking-for)
- [How to Contribute](#how-to-contribute)
- [Payload Format Requirements](#payload-format-requirements)
- [File Structure](#file-structure)
- [Testing Requirements](#testing-requirements)
- [Pull Request Process](#pull-request-process)
- [Reporting Errors](#reporting-errors)

---

## Code of Conduct

This repository exists for **defensive security research and education**. All contributors must:

- Submit content for educational and defensive purposes only
- Never include payloads targeting specific production systems or real victims
- Keep content factual and accurate — no speculation or unverified claims
- Be respectful in PR comments and issues

Contributions that appear designed to facilitate targeted attacks against specific individuals or organizations will be rejected.

---

## What We're Looking For

### High-value contributions

- **New bypass techniques** — WAF bypasses, filter bypasses, CSP bypasses that work in 2025-2026 and aren't already documented
- **New context-specific payloads** — payloads for injection contexts not currently covered
- **New event handlers** — especially obscure or browser-specific handlers in `payloads/event-handlers.md`
- **Real-world CVEs** — XSS CVEs from the last 2 years with CVE number, affected software, payload, and impact
- **Corrections** — payloads that no longer work, outdated information, browser support changes
- **New polyglots** — original polyglot payloads covering contexts not already handled
- **Better explanations** — clearer explanations of how and why payloads work

### Always welcome

- Fixing typos and grammar
- Improving code block formatting
- Adding missing browser support information
- Fixing broken links
- Adding missing entries to tables

---

## What We're NOT Looking For

- **Duplicate payloads** — check existing content before submitting. `<script>alert(1)</script>` is already here.
- **Unverified payloads** — every payload must be tested and confirmed working in at least one browser
- **Target-specific payloads** — anything designed for a specific live website
- **Payloads with real malicious intent** — no payloads that steal credentials from named services without clear educational context
- **Non-XSS content** — this repo is XSS-focused; SQLi, SSRF, etc. belong elsewhere
- **AI-generated filler** — content must be accurate and tested, not padded

---

## How to Contribute

### Option 1: GitHub Issues (for simple additions or corrections)

Open an issue with:
- **Title:** `[payload]`, `[correction]`, `[CVE]`, or `[new section]`
- **Content:** The payload/correction + context where it works + browser tested on

### Option 2: Pull Requests (for substantial contributions)

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/YOUR_USERNAME/xss-cheatsheet.git`
3. **Create a branch**: `git checkout -b add-svg-animate-bypass`
4. **Make your changes** following the format requirements below
5. **Commit**: `git commit -m "Add SVG animate onbegin bypass for Cloudflare"`
6. **Push**: `git push origin add-svg-animate-bypass`
7. **Open a PR** against `main` — fill out the PR template

---

## Payload Format Requirements

### Every payload must include:

**1. The payload itself in a fenced code block with the correct language tag:**

````markdown
```html
<svg><animate onbegin=alert(1) attributeName=x dur=1s>
```
````

**2. A note on what context it works in:**

```
Works in: HTML body context
Requires: No user interaction
Browsers: Chrome ✅, Firefox ✅, Safari ✅
```

**3. A brief explanation of WHY it works** (for non-obvious payloads):

```
The SVG `animate` element fires `onbegin` when the animation starts,
which happens immediately on page load. Cloudflare's signature database
focuses on `onload` and `onerror` — `onbegin` is less commonly inspected.
```

**4. For WAF bypasses — which WAF and version/date tested:**

```
Tested against: Cloudflare (tested 2025-Q4)
Note: Signatures update frequently — verify before use in assessments
```

### Markdown Formatting Rules

- Use `##` for major sections, `###` for subsections — don't add new top-level sections without discussion
- All code examples in fenced code blocks with language tag (`html`, `javascript`, `bash`, `python`)
- Tables must be aligned and render correctly in GitHub Markdown Preview
- No trailing whitespace
- Lines under 120 characters where possible (URLs excepted)
- Add two blank lines before each `##` section, one blank line before `###`

### Payload Examples — Good vs. Bad

**Good:**
```markdown
### onbegin (SVG Animation)

Fires when an SVG animation begins — immediately on page load. 
Often missed by WAFs that focus on `onload`/`onerror`.

- **Elements:** `<animate>`, `<set>`, `<animateMotion>` inside `<svg>`
- **Interaction:** 🚀 None required
- **Browser support:** Chrome ✅ Firefox ✅ Safari ✅

```html
<svg><animate onbegin=alert(1) attributeName=x dur=1s>
<svg><set onbegin=alert(1) attributeName=x dur=1s>
```

Bypasses: Cloudflare (2025), AWS WAF XSS rule group
```

**Bad:**
```markdown
### another payload

<svg onbegin=alert(1)>  
```
(No context, no explanation, incorrect — `<svg>` doesn't have `onbegin`, only animate elements do.)

---

## File Structure

Please add payloads to the correct file:

| File | Content |
|------|---------|
| `README.md` | Main cheatsheet — all core XSS concepts, types, defense |
| `payloads/polyglots.md` | Multi-context polyglot payloads with full breakdowns |
| `payloads/event-handlers.md` | Comprehensive event handler reference |
| `payloads/waf-bypass.md` | WAF-specific and generic evasion techniques |

**Adding a new file:** Discuss in an issue first. New files should cover a substantial topic not covered by existing files (e.g., `payloads/dom-xss.md` for an expanded DOM XSS section).

---

## Testing Requirements

### Minimum testing bar

Before submitting a payload:

1. **Test in at least one modern browser** (Chrome, Firefox, or Safari — latest stable version)
2. **Confirm the payload actually executes** (don't submit payloads you found online without testing)
3. **Note if it requires specific conditions** (specific browser, specific context, user interaction, etc.)

### Testing setup

For safe local testing, use a simple local HTML file:

```html
<!DOCTYPE html>
<html>
<body>
<!-- Paste your payload here and open in browser -->
PASTE_PAYLOAD_HERE
</body>
</html>
```

Save as `test.html`, open with `file:///path/to/test.html`. If `alert(1)` fires, the payload works.

For context-specific testing (attribute context, JS context):

```html
<!-- Attribute context test -->
<input value="PAYLOAD_HERE">

<!-- JavaScript string context test -->
<script>var x = "PAYLOAD_HERE";</script>

<!-- URL context test -->
<a href="PAYLOAD_HERE">click</a>
```

### WAF bypass testing

Only test against WAFs you have explicit authorization to test:
- Your own infrastructure
- Bug bounty programs within scope
- CTF/training environments

**Never test WAF bypasses against production systems without written authorization.**

---

## Pull Request Process

### PR title format

```
[type]: Short description

Types: add, fix, update, remove

Examples:
add: SVG animate onbegin bypass for Cloudflare WAF
fix: Correct browser support for onbeforematch handler  
update: Add 2025 CVEs to real-world examples section
remove: Delete outdated IE-only payloads
```

### PR checklist

Before submitting, confirm:

- [ ] Payload tested and confirmed working
- [ ] Content added to the correct file
- [ ] Markdown renders correctly (check GitHub Preview)
- [ ] No duplicate content (searched existing files)
- [ ] Browser support noted
- [ ] Context requirements noted
- [ ] No real target systems named
- [ ] Follows formatting guidelines above

### Review process

PRs are reviewed by maintainers within 7 days. Expect feedback on:
- Accuracy of technical claims
- Format compliance
- Duplicates with existing content
- Scope (is this XSS-relevant?)

---

## Reporting Errors

Found a payload that doesn't work? Information that's outdated or wrong?

Open an issue with:
- **Label:** `bug` or `outdated`
- **The incorrect content** (quote the specific payload/claim)
- **What's actually true** (the correct behavior, with evidence if possible)
- **Browser/version where behavior differs**

---

## Attribution

Contributors are credited in the git history. If you want additional attribution for a significant contribution, add yourself to an `AUTHORS` file in your PR.

---

*Questions? Open a [GitHub Discussion](https://github.com/ardakocadoruu/xss-cheatsheet/discussions) before starting work on large changes.*