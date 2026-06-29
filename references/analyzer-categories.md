# Analyzer Categories — Criteria & Heuristics

Each section defines one analyzer category: what it looks for, what good findings look like, and common false-positives to avoid. Read your assigned section before scanning the codebase.

---

## security

**Scope:** anything that creates a vector for unauthorized access, data exposure, code execution, or privilege escalation.

Look for:
- SQL injection / NoSQL injection — string concatenation in queries, missing parameterized queries
- XSS — unescaped output rendered as HTML (`v-html`, `innerHTML`, `dangerouslySetInnerHTML`, echo without escape)
- CSRF — state-mutating endpoints without token verification
- Secrets in source — API keys, tokens, passwords, connection strings in committed files (not .env)
- Insecure deserialization — `unserialize()` on user input, `eval()`, `exec()`, shell injection
- Broken auth — missing authentication middleware on protected routes, JWT not validated, session fixation
- IDOR — accessing records by user-supplied IDs without ownership checks
- File upload vulnerabilities — no MIME/extension validation, user-controlled paths, public upload directories
- Dependency CVEs — packages with known critical/high vulnerabilities (check against current CVE databases)
- Security headers — missing `Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security` on web projects
- Mass assignment — controller binds all request params without allowlist
- Open redirects — redirect URLs taken from user input without validation
- Timing attacks — naive string comparison for tokens/hashes instead of constant-time comparison

False-positives to avoid:
- Don't flag sanitization libraries already in use as "missing sanitation" — verify before flagging.
- Don't flag test fixtures that look like secrets if they're in `/test` and contain dummy values.
- Don't assume an endpoint is unauthenticated just because the route file doesn't show middleware — the framework may apply it at the controller level.

Severity guide:
- **critical**: direct RCE, auth bypass, secret exposure in committed code
- **high**: SQL injection, XSS, IDOR, CSRF on sensitive actions
- **medium**: missing security headers, weak session config, unvalidated file uploads
- **low**: overly permissive CORS, verbose error messages leaking internals

---

## dead-code

**Scope:** code that executes nowhere and serves no purpose.

Look for:
- Exported functions, classes, types, constants never imported anywhere
- Private/internal functions never called within their module
- Commented-out code blocks (not explanatory comments — blocks of actual commented code)
- Unreachable branches (`if (false)`, code after `return`/`throw`/`exit` with no path to it)
- Orphaned test files testing code that no longer exists
- Unused CSS class definitions (when classes aren't generated dynamically)
- Unused imports / `use` statements
- Variables assigned but never read
- Feature flags that are always-on or always-off (confirm by checking config, not just code)

False-positives to avoid:
- Dynamic dispatch patterns: PHP magic methods (`__call`, `__get`), JS Proxy, event emitters, `require`/`import` with computed strings — don't flag these as dead.
- Framework conventions: `boot()`, `register()`, lifecycle hooks that are called by the framework, not by application code.
- Public API exports in a library — these are dead from the internal perspective but alive from the consumer perspective.
- Translation keys — don't flag translation strings as dead just because the key isn't used in PHP/JS; templates may reference them.

Severity guide:
- **high**: entire unused modules/files (maintenance cost, confusion risk)
- **medium**: unused exported functions, commented-out logic blocks
- **low**: unused local variables, orphaned imports

---

## outdated-deps

**Scope:** dependencies that are behind their stable release or using deprecated APIs.

Look for:
- Major version lag (package is at v2, ecosystem is at v5)
- EOL runtimes or frameworks (PHP 7.x, Node 16, etc.)
- Deprecated APIs actively used (confirm from the package's changelog or migration guide)
- Packages with known CVEs at the installed version
- Packages no longer maintained (archived repos, >2 years no release for an actively-used package)
- Duplicated dependencies (two versions of the same package in the lockfile)
- Dev dependencies accidentally in production `dependencies` (not `devDependencies`)

False-positives to avoid:
- Don't flag a package as outdated if the project explicitly pins an older version with a comment explaining why.
- Don't flag a minor or patch version lag as high severity — those are routine maintenance, not urgent.
- Don't flag internal monorepo packages as outdated.

Severity guide:
- **critical**: package with active CVE at installed version
- **high**: EOL runtime, major version lag on a central dependency
- **medium**: major version lag on a peripheral dependency
- **low**: minor/patch lag, dev dep in wrong section

---

## code-cleanliness

**Scope:** code that works but is harder to read, test, or change than it needs to be.

Look for:
- Functions/methods exceeding ~50 lines (especially with multiple levels of nesting)
- Nesting deeper than 3–4 levels (early-return / guard-clause patterns help)
- Magic numbers and magic strings (literal values with no named constant)
- Duplicated logic (same calculation or transformation appearing in multiple places)
- Inconsistent error handling (some paths return errors, others throw, others silently return null)
- God objects / god functions doing too many things
- Boolean parameter traps (`doThing(true, false, true)` — what does each mean?)
- Dead else after return (unnecessary else branch after an early return)
- Complex ternaries / nested ternaries
- Long argument lists (> 4–5 params, especially when several are optional)

False-positives to avoid:
- Don't flag long functions that are actually simple switch/dispatch tables — length is the wrong metric there.
- Don't flag intentional verbosity in configuration files or migration scripts where explicit beats terse.

Severity guide:
- **high**: functions > 100 lines with multiple responsibilities, >4 levels of nesting throughout
- **medium**: duplicated logic, magic values, boolean traps, inconsistent error handling
- **low**: minor readability issues, slight nesting reduction opportunities

---

## logic-errors

**Scope:** code that runs but produces wrong results in at least some cases.

Look for:
- Off-by-one errors (array indices, range boundaries, pagination, date ranges)
- Race conditions (shared mutable state accessed from concurrent code without synchronization)
- Wrong defaults (default values that don't match the documented or expected behavior)
- Swallowed exceptions (`catch (e) {}` or `catch (e) { log(e) }` with no recovery)
- Incorrect null/undefined handling (assuming a value exists without checking, or checking the wrong way)
- Operator precedence mistakes (`a + b * c` when addition should happen first)
- Type coercion bugs (JS loose equality, PHP string-to-number comparisons)
- Incorrect conditional logic (wrong boolean operator, inverted condition, missing negation)
- Float comparison without epsilon
- Timezone bugs (dates in user's timezone stored as UTC without conversion, or vice versa)
- Regex patterns that match more or less than intended

False-positives to avoid:
- Don't flag "looks wrong" without understanding the domain. Read surrounding context.
- Don't flag intentional try-catch blocks that intentionally swallow low-severity errors (look for comments or clear intent).

Severity guide:
- **critical**: data corruption, security bypass through logic flaw, financial calculation error
- **high**: incorrect business logic that affects user-visible outcomes
- **medium**: edge cases that are plausibly reachable in production
- **low**: edge cases that are theoretically possible but unlikely in practice

---

## naming-consistency

**Scope:** identifiers that mislead, violate convention, or make the codebase harder to navigate.

Look for:
- Functions named with verbs that don't describe what they do (`processData()` does nothing but transform a string)
- Variables/params with single-letter names outside loops (`n`, `x`, `d` in application code)
- Boolean variables without is/has/can/should prefix pattern (if the project uses it)
- Files named inconsistently with their content (a file named `UserController` that contains a repository)
- Inconsistent casing (camelCase in some places, snake_case in others for the same concept)
- Abbreviations used inconsistently (`usr` here, `user` there)
- Class/interface/type names that don't follow the project's convention
- Test file naming that doesn't match the source file convention
- Plural vs singular inconsistency for collections

Important: First establish what the project's actual convention is before flagging violations. You're flagging inconsistency with the project, not inconsistency with your personal preferences.

Severity guide:
- **high**: seriously misleading names (function says it fetches, actually deletes)
- **medium**: inconsistent casing/convention across equivalent identifiers
- **low**: single-char vars, minor abbreviation inconsistencies

---

## ui-consistency

**Scope:** visual and interaction inconsistencies visible to users.

Look for:
- Buttons with different styles for the same semantic purpose (primary action button styled 3 different ways)
- Inconsistent spacing in similar layouts (padding/margin varying across similar components)
- Inconsistent typography (same text type at different sizes/weights across pages)
- Inconsistent icon usage (same action represented by different icons)
- Inconsistent copy/labels (same feature called by different names in different parts of the UI)
- Inconsistent modal behavior (some confirm, some don't; some close on Escape, some don't)
- Broken responsive states (elements that overflow or collapse on specific breakpoints)
- Inconsistent form validation (some show errors inline, others in a toast, others not at all)
- Loading states missing in some places but present in others for equivalent operations

False-positives to avoid:
- Don't flag intentional design variations (a destructive button being styled differently from a normal button is intentional).
- Don't flag components that are structurally similar but serve different purposes.

Severity guide:
- **high**: same element styled completely differently across the same feature flow (user sees contradiction)
- **medium**: inconsistent spacing, inconsistent copy for the same concept
- **low**: minor visual polish gaps that don't break the user mental model

---

## css-architecture

**Scope:** structural problems in the CSS/styling layer.

Look for:
- `!important` used to override specificity wars (symptom of selector structure problems)
- Specificity arms races (`.page .sidebar .widget .item a` vs just `.item-link`)
- Magic values not using design tokens/variables when the project has a token file
- Duplicate CSS declarations (same property set to same value in multiple selectors)
- Dead CSS (class selectors with no matching usage in templates)
- Naming convention violations (BEM with inconsistent element/modifier naming, utility classes mixed with component styles)
- Media query inconsistencies (breakpoints defined multiple ways, some in tokens, some hardcoded)
- Global style leaks (styles intended for a component polluting global scope)
- Unused CSS variables (defined in `:root` or tokens, never consumed)
- CSS property ordering inconsistencies (if the project follows one)

False-positives to avoid:
- Don't flag dynamically generated class names as dead if the project uses any template-side dynamic class generation.
- Don't flag CSS custom property fallback values as magic — fallbacks are intentional.

Severity guide:
- **high**: `!important` chains that make styles impossible to predict, global leaks causing visual regressions
- **medium**: magic values where tokens exist, dead CSS, duplicate declarations
- **low**: naming convention inconsistencies, property ordering

---

## code-inconsistency

**Scope:** the same problem solved in multiple different ways across the codebase.

Look for:
- Same data transformation done differently in N places (date formatting, currency, string truncation)
- Same API call pattern structured differently (some use async/await, some `.then()`, some callbacks)
- Mixed quote styles (single vs double, not covered by formatter)
- Mixed import styles (`require` vs `import`)
- Inconsistent export styles (named vs default exports used interchangeably for similar modules)
- Error handling patterns mixed (some throw, some return null, some return `{error, data}`)
- State management inconsistencies (some components use a store, equivalent ones don't)
- Mixed coding paradigms within the same layer (OOP and functional mixed without clear boundaries)
- Tabs vs spaces (not caught by formatter)

False-positives to avoid:
- Don't flag intentional coexistence (e.g., a project migrating from callbacks to async — the old code isn't inconsistent, it's in-progress).
- Don't flag different patterns in clearly different contexts (server vs client code, legacy vs new modules).

Severity guide:
- **high**: same concept solved 3+ different ways with no apparent reason
- **medium**: 2 patterns coexisting for the same thing
- **low**: style-only inconsistencies (quotes, spacing)

---

## complexity

**Scope:** code that is harder to understand or change than the problem requires.

Look for:
- Premature abstractions (an abstraction layer that only has one caller and adds indirection without benefit)
- God objects with > 10–15 methods/properties spanning multiple concerns
- Deep inheritance hierarchies (> 3 levels without clear need)
- Feature flags that have compounded into spaghetti (3+ flags combined in conditions)
- Circular dependencies between modules
- Clever one-liners that sacrifice clarity for brevity
- Unnecessary design patterns (Singleton for a simple utility, Factory for an object with one concrete type)
- Overengineered generics / type gymnastics that obscure what the code does
- Functions that are "smart" in ways that make testing hard (hidden state, time-dependent behavior, random behavior not injectable)

False-positives to avoid:
- Don't flag appropriate complexity. A well-structured state machine can be long but not complex. Understand the domain before flagging.
- Don't flag abstractions just because you'd have written it differently.

Severity guide:
- **high**: circular deps, god objects spanning 3+ concerns, feature-flag spaghetti with 3+ flags combined
- **medium**: premature abstractions, unnecessary patterns, overly clever code
- **low**: minor verbosity/simplification opportunities

---

## strategic-modernization

**Scope:** large-scale architectural or technology shifts that would meaningfully improve the project's trajectory but are too big for a normal rework run. Your output feeds the "Strategic Follow-ups" section of the final report — these are plans, not implementations.

Look for:
- Runtime upgrades (Node 16 → 22, PHP 7 → 8.3, Python 3.8 → 3.12)
- Framework major version migrations (Vue 2 → 3, React class components → hooks/RSC, Laravel 8 → 11)
- Build tool migrations (Webpack → Vite, Babel → esbuild/SWC, Grunt → modern tooling)
- ORM/database layer modernization (raw queries → typed ORM, or vice versa for performance)
- API surface modernization (REST → tRPC, REST → GraphQL if justified, version consolidation)
- Test infrastructure gaps (no tests at all → introduce testing, E2E only → add unit layer)
- Design system consolidation (multiple component libraries → one, custom CSS → Tailwind or tokens)
- Authentication modernization (session cookies → JWT, custom auth → OAuth)
- Monolith → service extraction (only when justified by scale/team structure)
- TypeScript introduction / strictness improvement (JS → TS, `strict: false` → `strict: true`)

For each strategic opportunity, produce a brief with:
- What the end state looks like
- Why the timing is right (or why to wait)
- A rough migration path (ordered phases)
- Prerequisites
- Estimated effort (person-weeks, order of magnitude)
- Risk if deferred
- Confidence level

Calibration: be honest about confidence. "We should migrate to X" is only useful if X actually fits this project. Check whether the project already has partial adoption of the target, whether the team size justifies the investment, and whether the gain is concrete.

Severity: all strategic-modernization findings are Tier 3 by definition — they feed the Strategic Follow-ups section, not the implementation pipeline.

---

## frontend-design

**Scope:** visual hierarchy, information architecture, motion design, and polish — things that affect how professional and usable the UI feels.

Look for:
- Weak visual hierarchy (everything looks equally important — no clear primary/secondary/tertiary differentiation)
- Unclear information architecture (users can't tell what section they're in, nav doesn't communicate structure)
- Missing empty states (no content = blank space instead of a helpful message)
- Missing loading states (async operations with no feedback)
- Missing error states (failed fetches with no UI feedback)
- Motion that harms usability (animations that delay interaction, no `prefers-reduced-motion` support)
- Typography that hurts readability (line-length > 75 chars, insufficient contrast, font size < 14px for body)
- Color contrast failures (WCAG AA: 4.5:1 for normal text, 3:1 for large text)
- Inconsistent interactive affordances (some links look like links, others don't; some buttons look clickable, others don't)
- Crowded layouts with no visual breathing room

False-positives to avoid:
- Minimal design is not bad design. Don't flag intentional whitespace or simplicity as "missing elements".
- Don't flag brand-specific design choices as inconsistency unless they actually confuse users.

Severity guide:
- **high**: color contrast failures (legal/accessibility risk), completely missing error states for critical flows
- **medium**: missing loading states, weak visual hierarchy in primary flows
- **low**: polish gaps, animation tweaks

---

## accessibility

**Scope:** anything that prevents users with disabilities from using the application effectively.

Look for:
- Missing `alt` text on `<img>` elements (decorative images need `alt=""`, informative ones need descriptions)
- Interactive elements without keyboard access (custom click handlers with no keyboard event, `tabIndex=-1` on focusable elements)
- Missing focus indicators (`:focus` styles removed globally, interactive elements invisible when focused)
- Missing ARIA labels on icon-only buttons
- Incorrect ARIA roles (using `role="button"` on a non-interactive element, or using `<div>` for a button when `<button>` is available)
- Form inputs without associated `<label>` elements
- Color as the only way to convey information (error states shown only in red)
- Missing skip navigation links on content-heavy pages
- Insufficient color contrast (WCAG AA: 4.5:1 normal text, 3:1 large text / UI components)
- Dynamic content changes not announced to screen readers (content updated without `aria-live` or focus management)
- Images of text (use real text instead)
- Inaccessible modals (focus not trapped, Escape doesn't close, focus doesn't return to trigger)

Severity guide:
- **critical**: no keyboard access to primary flows, contrast < 3:1 on interactive elements
- **high**: missing labels on all forms, no skip nav on dense pages, inaccessible modals
- **medium**: missing alt text on informative images, missing focus indicators
- **low**: enhancement opportunities (live regions, improved reading order)

---

## performance

**Scope:** code that creates measurable slowness for users or servers.

Look for:
- N+1 queries (loop that executes a query per iteration — use eager loading / JOIN instead)
- Missing database indexes on columns used in WHERE / ORDER BY / JOIN conditions
- Unoptimized images (no compression, no lazy loading, no responsive srcset)
- Blocking renders (sync scripts in `<head>`, render-blocking CSS that can be deferred)
- Bundle size issues (unneeded large dependencies imported entirely when only a small subset is used)
- Missing query result caching for expensive, rarely-changing data
- Unnecessary re-renders (React/Vue components re-rendering on every parent state change)
- Missing pagination / virtualization for large lists
- Synchronous file I/O in hot paths
- Missing CDN for static assets

False-positives to avoid:
- Don't flag micro-optimizations that have no measurable impact.
- Don't flag missing caching for data that legitimately needs to be fresh every time.
- Don't flag database indexes as missing if you can't verify the column is actually used in queries.

Severity guide:
- **high**: N+1 queries in high-traffic paths, missing indexes on foreign keys or frequently filtered columns
- **medium**: unoptimized images, bundle bloat, missing lazy loading
- **low**: micro-optimization opportunities, speculative caching

---

## architecture

**Scope:** structural problems in how the system's layers, modules, and boundaries are organized.

Look for:
- Layering violations (UI components calling database directly, controllers containing business logic)
- Tight coupling (module A imports 10 things from module B; changing B always breaks A)
- Leaky abstractions (an interface that forces consumers to know about the implementation)
- Missing abstraction (business logic copy-pasted across controllers because no service layer exists)
- Boundary violations (domain logic in infrastructure code, infrastructure concerns in domain code)
- Circular dependencies between modules
- Fat controllers / thin services (all logic in the HTTP handler, nothing testable without HTTP)
- Inconsistent architectural patterns (some features use Repository pattern, equivalent ones use raw DB calls)
- Over-engineered for current scale (microservice for a 2-person project with no team boundaries)
- Under-engineered for current scale (monolithic blob with 50 developers, no module boundaries)

False-positives to avoid:
- Don't flag pragmatic shortcuts in small projects as architectural violations. The cure can be worse than the disease.
- Understand the project's intentional patterns before flagging something as a violation.

Severity guide:
- **high**: circular dependencies, layering violations that prevent unit testing, missing abstraction causing widespread duplication
- **medium**: tight coupling, leaky abstractions, inconsistent patterns across equivalent features
- **low**: over/under-engineering for current scale, minor boundary imprecision

---

## type-safety

**Scope:** missing or incorrect types that allow runtime errors a type system could have caught.

Look for:
- `any` in TypeScript (especially in function signatures and return types)
- Type assertions (`as SomeType`) without runtime validation
- Missing return types on public functions
- Non-null assertion (`!`) on values that could realistically be null
- Untyped third-party package usage (no `@types/` package, just `any`)
- PHPStan / Psalm violations (especially level 5+ if the project targets it)
- Mixed return types (sometimes returns `User`, sometimes `null`, sometimes `false` — without a discriminated union)
- Implicit `any` from loose tsconfig (missing `strict: true`, `noImplicitAny: false`)
- Overly broad types (`Record<string, any>` instead of a specific interface)
- Types that lie (a `User` type with all fields required but most are actually optional in practice)

False-positives to avoid:
- Don't flag `any` in generated code, config files for typing infrastructure, or deliberate escape hatches with a comment explaining why.
- Don't flag type assertions in legitimate narrowing scenarios where the assertion is validated by surrounding code.

Severity guide:
- **high**: untyped function signatures in core business logic, PHPStan/TS strict mode errors in critical paths
- **medium**: `any` usage in application code, missing return types in public APIs
- **low**: overly broad types, implicit `any` in non-critical utilities

---

## error-handling

**Scope:** code that fails silently, crashes ungracefully, or gives users/operators no useful feedback.

Look for:
- `catch (e) {}` — exception caught and discarded with no logging, no recovery, no user feedback
- Async operations without error handling (`await` without try/catch or `.catch()`)
- User-facing operations that can fail with no error state in the UI
- Database operations that return null on failure instead of throwing (caller doesn't check)
- Generic error messages ("Something went wrong") with no logging of the actual error
- Missing error boundaries in React component trees
- API responses that can be errors but are not checked by the caller
- Sentry / error tracking not wired up for caught exceptions that should be tracked
- Process crashes on unhandled promise rejections (no global handler)

False-positives to avoid:
- Don't flag intentional fire-and-forget patterns (analytics events, non-critical side effects where failure is acceptable).
- Don't flag benign `catch (e) { /* already handled above */ }` when the surrounding context makes it clear.

Severity guide:
- **high**: unhandled async errors in critical paths, silent failures in financial or data-mutation operations
- **medium**: no user feedback on failures in main flows, swallowed exceptions with no logging
- **low**: missing error boundaries in low-risk UI areas, generic error messages without specifics

---

## i18n

**Scope:** hardcoded strings and locale-unsafe code that would break or produce wrong output in non-default locales.

Look for:
- User-visible strings hardcoded in templates/components instead of using the i18n system
- Date/time formatting without locale context (`new Date().toLocaleDateString()` without locale param)
- Number formatting without locale (decimal separator, thousands separator)
- Currency formatting without locale
- Sort operations on strings without locale-aware collation (`array.sort()` on user-facing strings)
- Plural forms handled with simple `if (count === 1)` instead of the i18n library's plural rules
- String concatenation to build sentences (breaks in languages with different word order)
- Hardcoded language direction (no RTL support when the project targets RTL locales)
- Missing translation keys for new user-visible strings
- Translation files that are out of sync (source language has keys not in target languages)

False-positives to avoid:
- Don't flag developer-facing strings (console logs, error messages that only appear in dev tools, debug labels).
- Don't flag format calls that correctly pass a locale.

Severity guide:
- **high**: entire screens with hardcoded strings in a multi-locale project
- **medium**: locale-unsafe date/number formatting, missing plural handling
- **low**: minor string construction issues, missing keys in secondary languages

---

## testing-coverage

**Scope:** gaps in test coverage that leave critical behavior unverified.

Look for:
- Critical business logic with no tests at all
- Happy-path-only tests with no edge case or error case coverage
- Tests that only test the framework, not the application logic (trivial CRUD with no business rules)
- Missing E2E tests for primary user flows (if the project has an E2E suite)
- Brittle tests (tests that fail for reasons unrelated to the behavior they test — timing, global state, random data)
- Slow tests without clear reason (tests that hit real network/DB when a stub would work, or tests doing unnecessary full-app bootstraps)
- Tests that test implementation details rather than behavior (testing that a private method was called, not that the outcome was right)
- Missing test for a previously reported bug (regressions waiting to happen)
- Test files with no assertions (`expect(true).toBe(true)`, empty `it()` bodies)

False-positives to avoid:
- Don't demand 100% coverage. Coverage is a proxy; meaningful behavior verification is the goal.
- Don't flag that a simple utility function has no test if the function is trivially correct and exercised by higher-level tests.

Severity guide:
- **high**: zero tests for business-critical logic (payment processing, auth, data mutations)
- **medium**: happy-path-only on important flows, brittle tests that hide real issues
- **low**: coverage gaps in less-critical areas, slow tests

---

## documentation

**Scope:** missing, wrong, or misleading documentation that makes the project harder to onboard, use, or maintain.

Look for:
- README that doesn't explain how to run the project locally
- README commands that don't work (outdated install steps, wrong package manager, missing env vars)
- Missing description of environment variables (what they do, which are required)
- Public API with no usage documentation (library or REST API with no examples)
- Comments that describe WHAT the code does instead of WHY (code is already the what)
- Outdated architecture diagrams or descriptions
- Internal functions with undocumented non-obvious behavior (clever optimizations, workarounds, invariants)
- Stale TODOs/FIXMEs pointing to work that was done (or will never be done)
- OpenAPI/Swagger specs out of sync with actual endpoints

False-positives to avoid:
- Don't require documentation on every function — just the ones where behavior is genuinely non-obvious.
- Don't flag simple, well-named functions for missing JSDoc.

Severity guide:
- **high**: README that can't get a new developer running the project
- **medium**: missing environment variable docs, outdated API specs, misleading comments
- **low**: cleanup of stale TODOs, minor README gaps
