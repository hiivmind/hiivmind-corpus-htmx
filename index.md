# htmx Documentation Index

> htmx - high power tools for HTML. Access modern browser features directly from HTML, rather than using JavaScript.

**Source**: [bigskysoftware/htmx](https://github.com/bigskysoftware/htmx) @ `749d5f2`
**Indexed**: 2026-01-10
**Files**: 180 markdown files

---

## Core Documentation

| Topic | File | Description |
|-------|------|-------------|
| Main Documentation | `docs.md` | Complete htmx guide: introduction, installing, AJAX, triggers, swapping, inheritance, boosting, WebSockets, SSE, history, validation, animations, extensions, events, security, configuration |
| Quick Reference | `reference.md` | Attribute tables, CSS classes, request/response headers, events, configuration options |
| JavaScript API | `api.md` | Helper methods for extension development: `htmx.ajax()`, `htmx.addClass()`, `htmx.process()`, `htmx.trigger()`, event handling |
| Events Reference | `events.md` | All htmx events: lifecycle events, request events, history events, SSE/WebSocket events |
| QUIRKS | `QUIRKS.md` | Library quirks and edge cases to be aware of |
| Server Examples | `server-examples.md` | Backend integration examples for various languages/frameworks |

---

## Attributes

### Core Attributes (Most Common)

| Attribute | File | Description |
|-----------|------|-------------|
| `hx-get` | `attributes/hx-get.md` | Issues a GET request to the specified URL |
| `hx-post` | `attributes/hx-post.md` | Issues a POST request to the specified URL |
| `hx-put` | `attributes/hx-put.md` | Issues a PUT request to the specified URL |
| `hx-patch` | `attributes/hx-patch.md` | Issues a PATCH request to the specified URL |
| `hx-delete` | `attributes/hx-delete.md` | Issues a DELETE request to the specified URL |
| `hx-trigger` | `attributes/hx-trigger.md` | Specifies the event that triggers the request (click, change, submit, keyup, etc.) |
| `hx-target` | `attributes/hx-target.md` | Specifies the target element to be swapped |
| `hx-swap` | `attributes/hx-swap.md` | Controls how content will swap in (innerHTML, outerHTML, beforeend, afterend, delete, none) |
| `hx-select` | `attributes/hx-select.md` | Select content to swap in from a response |
| `hx-vals` | `attributes/hx-vals.md` | Add values to submit with the request (JSON format) |
| `hx-on*` | `attributes/hx-on.md` | Handle events with inline scripts on elements |
| `hx-push-url` | `attributes/hx-push-url.md` | Push a URL into the browser location bar to create history |

### Additional Attributes

| Attribute | File | Description |
|-----------|------|-------------|
| `hx-boost` | `attributes/hx-boost.md` | Progressive enhancement for links and forms |
| `hx-confirm` | `attributes/hx-confirm.md` | Shows a confirm() dialog before issuing a request |
| `hx-prompt` | `attributes/hx-prompt.md` | Shows a prompt() before submitting a request |
| `hx-indicator` | `attributes/hx-indicator.md` | Element to put the htmx-request class on during the request |
| `hx-disabled-elt` | `attributes/hx-disabled-elt.md` | Adds disabled attribute to specified elements while request is in flight |
| `hx-include` | `attributes/hx-include.md` | Include additional data in requests |
| `hx-params` | `attributes/hx-params.md` | Filters the parameters that will be submitted with a request |
| `hx-headers` | `attributes/hx-headers.md` | Adds to the headers that will be submitted with the request |
| `hx-sync` | `attributes/hx-sync.md` | Control how requests made by different elements are synchronized |
| `hx-validate` | `attributes/hx-validate.md` | Force elements to validate themselves before a request |
| `hx-encoding` | `attributes/hx-encoding.md` | Changes the request encoding type |
| `hx-request` | `attributes/hx-request.md` | Configures various aspects of the request |
| `hx-select-oob` | `attributes/hx-select-oob.md` | Select content for out of band swap from a response |
| `hx-swap-oob` | `attributes/hx-swap-oob.md` | Mark element to swap in from a response (out of band) |
| `hx-replace-url` | `attributes/hx-replace-url.md` | Replace the URL in the browser location bar |
| `hx-history` | `attributes/hx-history.md` | Prevent sensitive data being saved to the history cache |
| `hx-history-elt` | `attributes/hx-history-elt.md` | Element to snapshot and restore during history navigation |
| `hx-preserve` | `attributes/hx-preserve.md` | Specifies elements to keep unchanged between requests |
| `hx-ext` | `attributes/hx-ext.md` | Extensions to use for this element |
| `hx-disable` | `attributes/hx-disable.md` | Disables htmx processing for the given node and children |
| `hx-inherit` | `attributes/hx-inherit.md` | Control automatic attribute inheritance for child nodes |
| `hx-disinherit` | `attributes/hx-disinherit.md` | Disable automatic attribute inheritance for child nodes |
| `hx-vars` | `attributes/hx-vars.md` | (Deprecated) Adds values dynamically to parameters - use hx-vals instead |

---

## HTTP Headers

### Request Headers (Sent by htmx)

| Header | Description |
|--------|-------------|
| `HX-Boosted` | Indicates request is via hx-boost |
| `HX-Current-URL` | Current URL of the browser |
| `HX-History-Restore-Request` | "true" if request is for history restoration |
| `HX-Prompt` | User response to hx-prompt |
| `HX-Request` | Always "true" for htmx requests |
| `HX-Target` | ID of the target element |
| `HX-Trigger` | ID of the triggered element |
| `HX-Trigger-Name` | Name of the triggered element |

### Response Headers (Server to htmx)

| Header | File | Description |
|--------|------|-------------|
| `HX-Location` | `headers/hx-location.md` | Client-side redirect without full page reload |
| `HX-Push-Url` | `headers/hx-push-url.md` | Push new URL into history stack |
| `HX-Redirect` | `headers/hx-redirect.md` | Client-side redirect to new location |
| `HX-Refresh` | - | Set to "true" for full page refresh |
| `HX-Replace-Url` | `headers/hx-replace-url.md` | Replace current URL in location bar |
| `HX-Reswap` | - | Override how response will be swapped |
| `HX-Retarget` | - | CSS selector to update content target |
| `HX-Reselect` | - | CSS selector to choose response part for swap |
| `HX-Trigger` | `headers/hx-trigger.md` | Trigger client-side events |
| `HX-Trigger-After-Settle` | `headers/hx-trigger.md` | Trigger events after settle step |
| `HX-Trigger-After-Swap` | `headers/hx-trigger.md` | Trigger events after swap step |

---

## Extensions

| Extension | File | Description |
|-----------|------|-------------|
| SSE (Server-Sent Events) | `extensions/sse.md` | Connect to SSE endpoints for real-time updates |
| WebSockets | `extensions/ws.md` | WebSocket connections for bidirectional communication |
| Idiomorph | `extensions/idiomorph.md` | Morphing/diffing algorithm for smarter DOM updates |
| Preload | `extensions/preload.md` | Preload content on hover/focus for faster interactions |
| Response Targets | `extensions/response-targets.md` | Specify different targets based on response status codes |
| Head Support | `extensions/head-support.md` | Support for merging `<head>` elements |
| htmx 1.x Compatibility | `extensions/htmx-1-compat.md` | Compatibility layer for htmx 1.x behavior |
| Building Extensions | `extensions/building.md` | Guide to creating custom htmx extensions |

---

## Examples

### AJAX Patterns

| Example | File | Description |
|---------|------|-------------|
| Click to Edit | `examples/click-to-edit.md` | Inline editing pattern |
| Click to Load | `examples/click-to-load.md` | Load more content on click |
| Delete Row | `examples/delete-row.md` | Delete table rows with confirmation |
| Edit Row | `examples/edit-row.md` | Inline row editing in tables |
| Lazy Load | `examples/lazy-load.md` | Lazy loading content on scroll/visibility |
| Infinite Scroll | `examples/infinite-scroll.md` | Endless scrolling pagination |
| Active Search | `examples/active-search.md` | Live search as you type |
| Inline Validation | `examples/inline-validation.md` | Real-time form field validation |
| Bulk Update | `examples/bulk-update.md` | Update multiple items at once |
| Update Other Content | `examples/update-other-content.md` | Out-of-band swaps to update related content |

### UI Patterns

| Example | File | Description |
|---------|------|-------------|
| Progress Bar | `examples/progress-bar.md` | Progress indicators for long operations |
| Dialogs | `examples/dialogs.md` | Modal dialog patterns |
| Modal (Bootstrap) | `examples/modal-bootstrap.md` | Bootstrap modal integration |
| Modal (UIkit) | `examples/modal-uikit.md` | UIkit modal integration |
| Modal (Custom) | `examples/modal-custom.md` | Custom modal implementation |
| Tabs (HATEOAS) | `examples/tabs-hateoas.md` | Tab navigation with hypermedia |
| Tabs (JavaScript) | `examples/tabs-javascript.md` | Tab navigation with JavaScript |
| Sortable | `examples/sortable.md` | Drag and drop sorting |
| Animations | `examples/animations.md` | CSS transitions and animations |
| Confirm | `examples/confirm.md` | Confirmation dialogs |

### Advanced Patterns

| Example | File | Description |
|---------|------|-------------|
| File Upload | `examples/file-upload.md` | File upload with progress |
| File Upload Input | `examples/file-upload-input.md` | Styled file input |
| Async Auth | `examples/async-auth.md` | Asynchronous authentication patterns |
| Keyboard Shortcuts | `examples/keyboard-shortcuts.md` | Keyboard navigation |
| Value Select | `examples/value-select.md` | Cascading select boxes |
| Web Components | `examples/web-components.md` | Integration with web components |
| Reset User Input | `examples/reset-user-input.md` | Resetting form state |

---

## Essays & Concepts

### Hypermedia & Architecture

| Essay | File | Description |
|-------|------|-------------|
| Hypermedia-Driven Applications | `essays/hypermedia-driven-applications.md` | Core philosophy of HDA |
| HATEOAS | `essays/hateoas.md` | Hypertext As The Engine Of Application State |
| Hypermedia APIs vs Data APIs | `essays/hypermedia-apis-vs-data-apis.md` | When to use each approach |
| Does Hypermedia Scale? | `essays/does-hypermedia-scale.md` | Scalability considerations |
| When to Use Hypermedia | `essays/when-to-use-hypermedia.md` | Decision framework |
| Hypermedia Clients | `essays/hypermedia-clients.md` | Building hypermedia-aware clients |
| Splitting Your APIs | `essays/splitting-your-apis.md` | API design strategies |

### REST & Web Architecture

| Essay | File | Description |
|-------|------|-------------|
| REST Explained | `essays/rest-explained.md` | What REST actually means |
| How Did REST Come to Mean the Opposite of REST? | `essays/how-did-rest-come-to-mean-the-opposite-of-rest.md` | Historical perspective |
| REST Copypasta | `essays/rest-copypasta.md` | Common REST misconceptions |
| MVC | `essays/mvc.md` | Model-View-Controller in hypermedia |

### Development Philosophy

| Essay | File | Description |
|-------|------|-------------|
| Locality of Behaviour | `essays/locality-of-behaviour.md` | LoB principle - behavior near the element |
| Complexity Budget | `essays/complexity-budget.md` | Managing application complexity |
| SPA Alternative | `essays/spa-alternative.md` | htmx as SPA alternative |
| Is htmx Another JavaScript Framework? | `essays/is-htmx-another-javascript-framework.md` | Positioning and philosophy |
| No Build Step | `essays/no-build-step.md` | Benefits of build-free development |
| Hypermedia-Friendly Scripting | `essays/hypermedia-friendly-scripting.md` | JavaScript that works with hypermedia |
| Two Approaches to Decoupling | `essays/two-approaches-to-decoupling.md` | Architectural patterns |

### Comparisons & Migrations

| Essay | File | Description |
|-------|------|-------------|
| A Real-World React to htmx Port | `essays/a-real-world-react-to-htmx-port.md` | Case study |
| Another Real-World React to htmx Port | `essays/another-real-world-react-to-htmx-port.md` | Second case study |
| A Real-World Next.js to htmx Port | `essays/a-real-world-nextjs-to-htmx-port.md` | Next.js migration |
| A Real-World WASM to htmx Port | `essays/a-real-world-wasm-to-htmx-port.md` | WebAssembly migration |
| Why Gumroad Didn't Choose htmx | `essays/why-gumroad-didnt-choose-htmx.md` | When htmx isn't the right choice |
| Alternatives | `essays/alternatives.md` | Other hypermedia libraries |
| htmx Sucks | `essays/htmx-sucks.md` | Honest critique and limitations |

### Best Practices

| Essay | File | Description |
|-------|------|-------------|
| 10 Tips for SSR/HDA Apps | `essays/10-tips-for-SSR-HDA-apps.md` | Server-side rendering tips |
| Web Security Basics with htmx | `essays/web-security-basics-with-htmx.md` | Security considerations |
| Template Fragments | `essays/template-fragments.md` | Server-side templating patterns |
| View Transitions | `essays/view-transitions.md` | CSS View Transitions API |
| Web Components Work Great | `essays/webcomponents-work-great.md` | Web component integration |
| Vendoring | `essays/vendoring.md` | Dependency management |

---

## Migration Guides

| Guide | File | Description |
|-------|------|-------------|
| htmx 1.x to 2.x | `migration-guide-htmx-1.md` | Upgrading from htmx 1.x |
| Intercooler.js | `migration-guide-intercooler.md` | Migrating from Intercooler.js (htmx predecessor) |
| Hotwire Turbo | `migration-guide-hotwire-turbo.md` | Migrating from Hotwire Turbo |

---

## CSS Classes

| Class | Description |
|-------|-------------|
| `htmx-added` | Applied to new content before swap, removed after settle |
| `htmx-indicator` | Toggles visible (opacity:1) when htmx-request is present |
| `htmx-request` | Applied during ongoing request |
| `htmx-settling` | Applied after swap, removed after settle |
| `htmx-swapping` | Applied before swap, removed after swap |

---

## Configuration Options

Configuration via `htmx.config` object or `meta` tag:

| Option | Default | Description |
|--------|---------|-------------|
| `historyEnabled` | `true` | Enable history support |
| `historyCacheSize` | `10` | Number of pages to cache |
| `refreshOnHistoryMiss` | `false` | Full refresh on history cache miss |
| `defaultSwapStyle` | `innerHTML` | Default swap strategy |
| `defaultSwapDelay` | `0` | Default delay before swap |
| `defaultSettleDelay` | `20` | Default delay before settle |
| `includeIndicatorStyles` | `true` | Include default indicator styles |
| `indicatorClass` | `htmx-indicator` | Class for indicators |
| `requestClass` | `htmx-request` | Class during requests |
| `addedClass` | `htmx-added` | Class for added content |
| `settlingClass` | `htmx-settling` | Class during settling |
| `swappingClass` | `htmx-swapping` | Class during swapping |
| `allowEval` | `true` | Allow eval for hx-on and hx-vals |
| `allowScriptTags` | `true` | Allow script tags in swapped content |
| `inlineScriptNonce` | `''` | Nonce for inline scripts |
| `useTemplateFragments` | `false` | Use template fragments for swap |
| `wsReconnectDelay` | `full-jitter` | WebSocket reconnection strategy |
| `disableSelector` | `[hx-disable], [data-hx-disable]` | Selector for disabled elements |
| `scrollBehavior` | `instant` | Scroll behavior (instant, smooth, auto) |
| `defaultFocusScroll` | `false` | Scroll to focused element |
| `getCacheBusterParam` | `false` | Add cache buster to GET requests |
| `globalViewTransitions` | `false` | Use View Transitions API globally |
| `methodsThatUseUrlParams` | `["get", "delete"]` | Methods that encode params in URL |
| `selfRequestsOnly` | `true` | Only allow same-origin requests |
| `ignoreTitle` | `false` | Ignore title tags in responses |
| `scrollIntoViewOnBoost` | `true` | Scroll into view on boost |
| `triggerSpecsCache` | `null` | Cache for trigger specs |
| `responseHandling` | `[...]` | Response status handling config |
| `allowNestedOobSwaps` | `true` | Allow nested OOB swaps |

---

## File Structure

```
www/content/
├── docs.md                 # Main documentation (93KB)
├── api.md                  # JavaScript API
├── events.md               # Events reference
├── reference.md            # Quick reference
├── QUIRKS.md               # Library quirks
├── server-examples.md      # Backend examples
├── migration-guide-*.md    # Migration guides
├── attributes/             # 35 attribute docs
│   ├── hx-get.md
│   ├── hx-post.md
│   ├── hx-trigger.md
│   └── ...
├── headers/                # 7 header docs
│   ├── hx-location.md
│   ├── hx-trigger.md
│   └── ...
├── extensions/             # 9 extension docs
│   ├── sse.md
│   ├── ws.md
│   ├── idiomorph.md
│   └── ...
├── examples/               # 30+ examples
│   ├── active-search.md
│   ├── infinite-scroll.md
│   └── ...
├── essays/                 # 40+ essays
│   ├── hypermedia-driven-applications.md
│   ├── locality-of-behaviour.md
│   └── ...
└── posts/                  # Release notes
```

---

*Index built from bigskysoftware/htmx @ 749d5f2f4ca34acb36a16a40a3565c5e2eb3e6b5*
