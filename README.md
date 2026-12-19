# base-ui-toc

An unstyled, copy-and-paste Table of Contents for in-page navigation in React 19 projects. Made to be used alongside [Base UI](https://base-ui.com).

Paste this into your agent:

```text
Read https://raw.githubusercontent.com/gilsmt/base-ui-toc/master/skills/toc/SKILL.md and follow it. Add this unstyled Table of Contents to this project: copy the component file it points to, wire it into the page I name (or the most obvious article/docs page), and adapt it to this codebase's standards, patterns, and styling system reasonably and safely, without changing its behavior unasked.
```

[Try it in the playground](https://base-ui-toc-playground.vercel.app)

## 1. Dependencies

```bash
npm install @base-ui/react @base-ui/utils
```

```bash
pnpm add @base-ui/react @base-ui/utils
```

```bash
bun add @base-ui/react @base-ui/utils
```

### 2. Copy the file into your project

[src/table-of-contents.tsx](./src/table-of-contents.tsx). Copy it into your repository, read it, and change it to match your team's standards and goals.

## Anatomy

Import the parts, and assemble them together:

```tsx
import {
    TocRoot,
    TocTitle,
    TocIndicator,
    TocList,
    TocItem,
    TocLink,
    TocValue,
    useTocHeadings,
    discoverHeadings,
    groupHeadings,
} from "@/components/table-of-contents";

const headings = useTocHeadings(article);

const TOC_TITLE_ID = "page-toc-title";

return (
    <TocRoot
        headings={headings}
        aria-labelledby={TOC_TITLE_ID}
        className="toc-root"
    >
        <TocTitle id={TOC_TITLE_ID}>On this page</TocTitle>
        <TocIndicator className="toc-indicator" />
        <TocList>
            {(entry) => (
                <TocItem style={{ paddingInlineStart: (entry.level - 2) * 12 }}>
                    <TocLink targetId={entry.id}>{entry.title}</TocLink>
                </TocItem>
            )}
        </TocList>
    </TocRoot>
);
```

Use the render prop to compose a part with your own React components.

```tsx
<TocRoot headings={headings}>
    <TocList>
        {(entry) => (
            <TocItem style={{ paddingInlineStart: (entry.level - 2) * 12 }}>
                <TocLink
                    targetId={entry.id}
                    render={(props, state) => (
                        <a
                            {...props}
                            className={state.current ? "current" : undefined}
                        />
                    )}
                >
                    {entry.title}
                </TocLink>
            </TocItem>
        )}
    </TocList>
</TocRoot>
```

The id-only `targetIds` lane stays for manual consumers: you own discovery, grouping, and the nesting yourself, and render the nesting from your own grouped headings:

```tsx
const headings = discoverHeadings(article);
const tree = groupHeadings(headings);
const targetIds = headings.map((heading) => heading.id);

<TocRoot targetIds={targetIds}>
    <TocList>
        {tree.map((group) => (
            <TocItem key={group.id}>
                <TocLink targetId={group.id}>{group.title}</TocLink>
                {group.children.length > 0 && (
                    <TocList>{/* deeper levels, same shape */}</TocList>
                )}
            </TocItem>
        ))}
    </TocList>
</TocRoot>;
```

Keep the collection stable across renders: hoist it, or memoize it. The tracker reconfigures whenever the collection prop changes.

Default rendering:

| Part           | Element  | Default semantics                                                                  |
| :------------- | :------- | :--------------------------------------------------------------------------------- |
| `TocRoot`      | `<nav>`  | `aria-label="Table of contents"` (override with `aria-label` or `aria-labelledby`) |
| `TocTitle`     | `<h2>`   | visible heading; use its `id` with root `aria-labelledby` to name the landmark     |
| `TocIndicator` | `<span>` | decorative and always hidden from assistive technology                             |
| `TocList`      | `<ol>`   | —                                                                                  |
| `TocItem`      | `<li>`   | —                                                                                  |
| `TocLink`      | `<a>`    | `aria-current="location"` when current                                             |
| `TocValue`     | none     | the active item's value as text                                                    |

`TocIndicator` is positioned against `TocRoot`. Give the root a non-static position in your stylesheet; this keeps sticky and fixed positioning classes in control. The indicator follows the first current link's nearest list item (or the link when it is not inside a list item). Style the root and indicator with CSS:

```css
.toc-root {
    position: relative;
}

.toc-indicator {
    background: currentColor;
    border-radius: 9999px;
    transition:
        top 160ms ease,
        left 160ms ease,
        width 160ms ease,
        height 160ms ease;
}

.toc-root a {
    position: relative;
    z-index: 1;
}
```

## Heading utilities

Two synchronous helpers and one hook come with the parts, and all three are dispatched from the same file:

- `discoverHeadings` reads a flat heading snapshot from the DOM.
- `groupHeadings` groups headings into a tree.
- `useTocHeadings` discovers the headings of a scope in one client-side snapshot.

The helpers do not mutate their inputs or the document, and they return fresh values. They do not measure layout, so headings hidden by CSS alone are included. A heading inside an element with `hidden` or `aria-hidden="true"` is excluded. No helper reads the DOM while rendering: `discoverHeadings` runs in a layout effect, and `groupHeadings` is value-only, so it may run during a render.

### `discoverHeadings`

`discoverHeadings(scope, options?)` accepts an `Element` or `null`. It returns `{ id, title, level }` entries, in document order, for native heading elements `h1`–`h6` among the descendants of `scope`; a `null` scope returns an empty array. The `scope` element itself is never included, whatever its tag. Headings `h2`–`h6` are selected by default; pass `levels` to select any subset of `1`–`6`. An empty list selects nothing:

```tsx
const headings = discoverHeadings(article);
const headings2To3 = discoverHeadings(article, { levels: [2, 3] });
```

Titles come from the heading text, with nested `hidden` and `aria-hidden="true"` subtrees, `script`, and `style` removed, then trimmed with whitespace runs collapsed to single spaces. The heading itself and its ancestors are also checked for `hidden` and `aria-hidden="true"`. Mark permalink icons and other decorations with one of those attributes yourself; the utility does not guess.

Discovery is a snapshot with no layout reads: content changes require another call. Headings inside hidden subtrees are excluded without a warning. A heading that cannot be represented is left out — no valid ID, an ID that an earlier heading already owns, or no text — and the skip is reported in development. Document content is not consumer code, so one unusable heading must not take the whole navigation down. The consumer-supplied boundaries still throw: `groupHeadings` rejects a malformed entry, and `parseTargetCollection` rejects a malformed collection.

### `groupHeadings`

`groupHeadings(headings)` groups headings into a tree: a heading at level L collects the deeper headings that follow it, until a heading at level L or shallower appears. Skipped levels create no synthetic nodes — an `h4` after an `h2` nests directly under the `h2`. A later heading shallower than the current branch starts a new top-level group:

```tsx
groupHeadings([
    { id: "intro", title: "Intro", level: 2 },
    { id: "detail", title: "Detail", level: 4 },
]);
// [
//   {
//     id: "intro", title: "Intro", level: 2,
//     children: [{ id: "detail", title: "Detail", level: 4, children: [] }],
//   },
// ]
```

Every node is a `HeadingNode` — a heading plus its `children` — and carries `id`, `title`, `level`, and an always-present `children` array, so rendering needs no emptiness branching. `groupHeadings` is the input boundary for consumer-supplied data: it throws for an invalid ID, a level outside `1`–`6`, an empty title, or a duplicate ID.

### `useTocHeadings`

`useTocHeadings(scope)` discovers the headings of `scope` in a layout effect — one client-side snapshot per scope identity — and returns them:

```tsx
const [article, setArticle] = useState<HTMLElement | null>(null);
const headings = useTocHeadings(article);
```

A `null` or unmounted scope yields no headings. Scope is the only input, so a scope identity change is the only re-discovery trigger; the hook does not watch the DOM, so content that mutates under the same element needs an explicit `discoverHeadings` call (like the dynamic-targets playground variant). On the server, every render yields an empty heading list, because layout effects never run there and no `document` read escapes the effect callbacks.

The root parses the headings you pass into entries: `TocList` maps those entries in document order, and `TocValue` reads the current entry's title. Build a nested tree yourself with `groupHeadings` when you want one.

The layout effect — not a render-time read — is deliberate: renders rerun under StrictMode and concurrency and must depend only on props and state; the scanned article usually renders in a sibling subtree that does not exist during the navigation's own render; and the server holds no `document`. The hook is that after-commit-before-paint slot, packaged.

## API reference

### Target IDs

A valid target ID is a non-empty string that holds no ASCII whitespace (tab through carriage return, plus space) and no unpaired surrogate. IDs are case-sensitive and raw: the component never trims, decodes, case-folds, or rewrites them. A link encodes the destination itself: `href = "#" + encodeURIComponent(id)`.

The component does not check that an ID is unique across the document. A target with no matching element, or with no box (for example inside `display: none`), is unavailable: it cannot be current, but it is not an error, and its link still renders and navigates as a normal anchor.

### `TocRoot`

The tracked navigation landmark. Renders a `<nav>` element.

| Prop                           | Type                                  | Default     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| :----------------------------- | :------------------------------------ | :---------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `targetIds`                    | `readonly string[]`                   | —           | Ordered destination IDs — the `targetIds` lane. Each ID must identify one element in the tracked document. This collection alone is the source of truth for membership and order: mounted links never add, remove, reorder, or hide a target. Treat it as an immutable snapshot and keep it stable: hoist it or memoize it. The tracker reconfigures whenever the collection prop changes, so a collection rebuilt on every render re-registers the scroll listener and re-renders the links. An empty collection is valid: trackers run, `currentId` is `null`, and the empty landmark is your decision. Mutually exclusive with `headings`: pass exactly one lane, or the render throws. |
| `headings`                     | `readonly Heading[]`                  | —           | Flat heading entries — the `headings` lane. Each ID must identify one element in the tracked document. `TocRoot` derives the tracked collection from the entry ids (same stability rule as `targetIds`) and parses the entries through the validation `groupHeadings` applies; a `TocList` function child then maps them (see `TocList`). Immutable snapshot; keep it stable, like `targetIds`. Mutually exclusive with `targetIds`.                                                                                                                                                                                                                                                       |
| `scrollElement`                | `Element \| null`                     | `undefined` | The tracked scrolling surface. Omit to track the document viewport. Passing the tracking document's root element is equivalent to omitting it: the root element is the viewport. Pass an element from the same document as `TocRoot` to track that scrollport. `null` deactivates tracking: `currentId` is `null`; this is not a fallback to the viewport. One `TocRoot` tracks one surface.                                                                                                                                                                                                                                                                                               |
| `activationOffset`             | `number`                              | `0`         | CSS pixels below the surface top edge that count as "reached". Must be finite and non-negative. Tracking-only: coordinate with CSS `scroll-padding` and `scroll-margin` for navigation landings.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `onCurrentChange`              | `(currentId: string \| null) => void` | —           | Change-only notification of the current target ID. Runs after commit, never during render. Replacing the callback identity does not re-notify the current value.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `actionsRef`                   | `React.RefObject<TocActions \| null>` | —           | Receives `{ refresh(): void }`. Distinct from `ref` by design.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `ref`                          | `React.Ref<HTMLElement>`              | —           | The rendered `<nav>` element.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `className`, `style`, `render` | —                                     | —           | Shared composition interface (see below).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| native props                   | —                                     | —           | All native `<nav>` props are accepted and merged; your handlers run first. Pass `aria-label` or `aria-labelledby` to override the default label.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

```ts
type TocRootState = {
    /** The ID of the current target, or null before the first crossing. */
    currentId: string | null;
};
```

| Attribute          | Description                             |
| :----------------- | :-------------------------------------- |
| `data-has-current` | Present when `currentId` is not `null`. |

Behavior:

- `TocRoot` owns the tracker: measurement scheduling, coalescing, and change notifications.
- Exactly one tracking lane is provided: `targetIds` alone, or `headings` alone; both or neither throws an `Error` at render. In the `targetIds` lane the entries are validated synchronously; in the `headings` lane the entries are validated exactly as `groupHeadings` validates them. Nothing is deduplicated, sorted, or rewritten.
- `activationOffset` is validated synchronously at render: a non-finite or negative offset throws an `Error`.
- `refresh()` re-resolves targets and measures again. It coalesces like any other scheduled update; it does not force a synchronous render, does not scroll, and returns nothing.

### `TocList` and `TocItem`

Structural composition parts. They render your children as-is:

|                 | `TocList` | `TocItem` |
| :-------------- | :-------- | :-------- |
| Default element | `<ol>`    | `<li>`    |
| State           | `{}`      | `{}`      |

The mapping lane renders one flat `<ol>` in document order; the tracked collection stays flat at any presentation depth. Semantic nesting is your composition: pass `groupHeadings` output and author the `<TocList>`/`TocItem` structure yourself when you want nested lists. The empty state object carries nothing, and the function forms of `className` and `style` are accepted for interface uniformity only.

`TocList` also accepts a function child `(entry) => ReactNode`, modeled on Base UI's `Select.Value`: with the `headings` lane, the part reads the entries `TocRoot` parsed from your `headings` prop, in document order, calling your callback once per heading. It renders the results as one flat `<ol>`, and it keys each mapped child from `entry.id`, so your callback output never needs a key. Each entry is `{ id, title, level }`: indent and style by `level` yourself. Function children throw under the `targetIds` lane, which owns no headings. Plain children render as-is in both lanes and outside any Root; `<TocList />` renders an empty list, not the entries. An empty heading list also renders an empty `<ol>`, and the callback never runs. A nested `TocList` given function children maps the same root entries again, so nest with plain children and `groupHeadings` output instead.

### `TocTitle`

The visible table-of-contents heading. It renders an `<h2>` by default and supports the shared composition interface. To use the heading as the navigation landmark's accessible name, give it an `id` and pass the same value to `TocRoot` as `aria-labelledby`. `aria-labelledby` takes precedence over the root's default `aria-label`.

```tsx
<TocRoot aria-labelledby="page-toc-title" targetIds={targetIds}>
    <TocTitle id="page-toc-title">On this page</TocTitle>
    <TocList>{/* links */}</TocList>
</TocRoot>
```

### `TocIndicator`

A decorative `<span>` that tracks the first link with `aria-current="location"` inside its `TocRoot`. It positions itself over the nearest `<li>`; if the link is not inside a list item, it follows the link. It is hidden until a current link has a layout box, and it always has `aria-hidden="true"`.

The root is the indicator's positioning container and needs a non-static position set in CSS. It measures after React commits and current-target changes, observes the root, its direct children, links, and list items for resizes, and follows descendant scrolling. Its inline `top`, `left`, `width`, and `height` place it; use `className` or `style` for its appearance and transitions. Its render state is `{ visible: boolean }`, with `data-visible` present when it has a target. When several links in one root share the current target, the first link in document order determines the indicator position.

`TocIndicator` must render inside a `TocRoot`.

### `TocLink`

A native fragment link to one configured target. Renders an `<a>` element.

| Prop                                                             | Type     | Default         | Description                                                                                                                                                                                             |
| :--------------------------------------------------------------- | :------- | :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `targetId`                                                       | `string` | —               | The canonical target ID. It must be a valid ID, and it must be a member of the root collection; both violations throw at render.                                                                        |
| `href`, `aria-current`                                           | —        | component-owned | `href` derives as `"#" + encodeURIComponent(targetId)`, and `aria-current="location"` appears exactly when the link is current. Component-owned values win over conflicting consumer values at runtime. |
| `ref`, `className`, `style`, `render`, other native anchor props | —        | —               | Shared composition interface (see below). Your `onClick` handlers merge and run before internals; preventing the native navigation yourself is allowed and respected.                                   |

```ts
type TocLinkState = {
    /** Whether this link's target is the current location. */
    current: boolean;
};
```

| Attribute      | Description                                |
| :------------- | :----------------------------------------- |
| `data-current` | Present when the link's target is current. |

Notes:

- A `TocLink` must render inside a `TocRoot`; outside, it throws. Use an ordinary anchor for destinations that are not in the collection.
- Rendering any subset of the collection is fine, and several links may share one configured target.
- Within one rendered navigation landmark, render at most one link per target, so one set never carries two `aria-current="location"` elements. Separate `TocRoot` instances may each link the same document targets.

### `TocValue`

The active item's value. It renders no element of its own, like Base UI's `Combobox.Value`. Use it for a "you are reading" readout, a breadcrumb, or any widget that needs the current location's label.

```tsx
<TocRoot headings={headings}>
    <p>
        Currently reading: <TocValue />
    </p>
</TocRoot>
```

The value is the current heading's title in the `headings` lane, and the current target ID in the `targetIds` lane, where no titles exist. While no target is current there is no value, and the part renders nothing.

| Prop       | Type                                                              | Default | Description                                                                                                                                                   |
| :--------- | :---------------------------------------------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `children` | `React.ReactNode \| ((value: string \| null) => React.ReactNode)` | —       | A static node replaces the value. A function receives it, so you can format it or label the empty state. Omit it or pass `null` to render the value directly. |

```tsx
<TocRoot headings={headings}>
    <p>
        Currently reading:{" "}
        <TocValue>{(value) => value ?? "nothing yet"}</TocValue>
    </p>
</TocRoot>
```

Notes:

- A `TocValue` must render inside a `TocRoot`; outside, it throws.
- A `TocRoot` needs its rendered nav element to track targets. A custom renderer must forward the received ref to that DOM element, as required by Base UI's composition contract. Without the ref, the tracker reports no current target.

### Shared composition interface

Every part exposes the same Base UI composition surface (see the [customization handbook](https://base-ui.com/react/handbook/composition)):

- `className`: `string | ((state) => string | undefined)`
- `style`: `React.CSSProperties | ((state) => React.CSSProperties | undefined)`
- `render`: `ReactElement | ((props, state) => ReactElement)`
- `ref` forwards to the rendered element, never to an actions object.
- All native props of the default element are accepted and merged, with your handlers running first.

`TocValue` is the exception: it renders no element, so it exposes no composition surface.

The state functions receive the part's state, so styling can follow the tracked location:

```tsx
<TocLink
  targetId={...}
  className="toc-link"
  style={({ current }) => (current ? { fontWeight: 700 } : undefined)}
/>
```

A `render` replacement must produce an element that forwards the received props and ref to its DOM node. For `TocLink`, hold the anchor behavior yourself (see Custom renderers below). `TocRoot` merges the whole interface on the `<nav>`: the default label occupies the merge's first slot, so your `aria-label` or `aria-labelledby` wins.

## Tracking behavior

Target IDs must be unique throughout the tracked document. Parsing checks uniqueness within the configured collection; `document.getElementById` resolves the first matching element when the document contains duplicate IDs.

### The current-location rule

The tracked surface has a top edge: the viewport's top edge in viewport mode, or the scroller's visible top edge in element mode. The activation line sits `activationOffset` pixels below that edge. A target whose top edge is above this line (distance less than or equal to the offset) has crossed.

At each measurement, the current target is the **last crossed** target in collection order (either lane):

- Before the first crossing there is no current target. A document open above the content reports `null`, and "before the first crossing" means before crossing the activation line, not before entering view.
- A large `activationOffset` can select a target below the fold: there is no clamp to the viewport height. A section stays current through the space after its heading, so the heading can be far offscreen.
- Configured order is authoritative. Geometrically non-monotonic collections are not repaired or sorted.
- **Bottom exception:** when the surface has real vertical overflow and its scroll position reaches the maximum, the current target becomes the last available target, even if it never crossed. On a surface with no overflow there is no bottom state, so a short page reports `null` everywhere. The bottom is the configured surface's bottom, including unrelated content such as footers; there is no article-end detection.

The output is only `currentId: string | null`. There is no progress value, no visible-target set, no per-target visibility, and no direction signal; compose such UI outside the core.

Unavailable targets — missing elements, box-less elements, and elements outside the tracked scroller — participate in neither the crossing rule nor the bottom exception. They re-resolve at every measurement, which repairs same-ID node replacement without any collection change.

### When tracking runs

Measurements resolve the configured IDs again and read current rectangles each time; there is no position cache. Scheduled work coalesces to at most one measurement per animation frame, and state publishes only when `currentId` changes. A measurement is scheduled by:

1. the first client commit after mount;
2. a `scroll` of the tracked surface (document viewport, or the configured element);
3. a layout-viewport `resize` (viewport mode), or a box resize of the configured element (`ResizeObserver`; a 0→size box transition also reactivates tracking, and a lost box deactivates it immediately);
4. a committed change to the tracking collection (either lane), `scrollElement` identity, or `activationOffset`;
5. an explicit `refresh()` call through `actionsRef`.

Documented gaps — with no trigger, not bugs:

- Stationary layout changes: images that load above the content, font swaps, stylesheet-driven reflow, CSS animation or transforms while stationary, Suspense or external DOM updates, and unrelated element scrollers moving the targets.
- Content height growth inside an element scroller with no box-size change.

Reaching a moved position still needs a scroll; otherwise the content owner calls `refresh()`. The component runs no `MutationObserver`, no interval, and no continuous polling.

A `TocLink`'s membership and the collection's validity throw synchronously at render. An element-mode target that resolves outside its configured scroller cannot be measured against that scroller, so it stays unavailable and the skip is reported in development. Throwing there used to surface as an uncaught exception from the scheduled measurement callback, which no error boundary catches and which repeated on every scheduled event.

## Server rendering and StrictMode

- The server render, the first client render, and an empty collection produce the same markup: `currentId` is `null`, with no loading placeholders and no automatic hiding of empty lists. You can render the full nav, lists, items, and links on the server, because a link's `href` is a pure function of its `targetId` — and the `headings` lane's function children map from prop data the server also holds.
- Discovery is client-only and never runs in render. If your content depends on the discovered headings, produce matching server markup yourself, or render the navigation after hydration; the component does not reconcile the two.
- After hydration, the first measurement can notify a change. The first measured `null` does not notify; the first measured non-null value does.
- Under StrictMode, effects and callback refs replay, and cleanups cancel pending work. The replayed effects measure once, so the first value is notified once. A remounted instance measures again and notifies its own first value.
- Without JavaScript, the links navigate natively. Tracking, `data-current`, and `refresh()` are inert.

## Preconditions and limitations

The component targets modern evergreen browsers, with no polyfills beyond what standard code needs. The browser owns navigation: fragment resolution, ancestor scrolling, CSS offsets, history entries, `hashchange`, `:target`, and the focus-navigation starting point. The component intercepts nothing and writes no history. Therefore:

- **Fragment aliases.** Native fragment lookup matches the literal fragment document-wide before percent-decoding. Keep no element with a literal ID equal to an encoded form (for example `id="%C3%A9"` competes with `id="é"`) unless you want it to capture that navigation. The component guarantees its one deterministic encoding; document-wide alias freedom is your authoring precondition and is not validated.
- **`<base>`.** A conflicting `<base href>` is unsupported: fragment URLs must resolve to the tracking document. `<base target>` must not redirect activation out of the current browsing context. Land with a header offset through CSS: `scroll-padding` on the scroller and `scroll-margin` on headings. `activationOffset` does not move the landing point.
- **Back and forward.** History paging restores scroll positions per the browser's own rules; the component neither enhances this nor fights it. Your own `pushState` and `replaceState` calls are your own contract and do not trigger tracker navigation.
- **Custom renderers.** A `render` replacement for `TocLink` must render an element that natively activates the navigation (an anchor or equivalent), spreads the received props — including the component-owned `href`, `aria-current`, and `data-*` — onto its DOM node, and forwards the ref. An element that intercepts activation breaks the navigation contract.

### Explicit non-goals

- Reading-progress percentages, scroll percentages, and per-target visibility sets.
- Drag-to-navigate, slider or listbox semantics, and hover-to-navigate.
- Heading ID generation, slugging, and document mutation.
- Continuous monitoring (`MutationObserver`, animation frames, polling) of every stationary layout shift.
- A controlled current-location override.
- Shadow roots, cross-document targets, nested or coordinated scrollers, and automatic scrollable-ancestor detection.
- Horizontal scrolling, vertical writing modes, visual-viewport and pinch-zoom geometry, and rotated or scaled scrolling surfaces.
- Label, Indicator, Preview, or Content parts, and built-in animation of any kind.
- Validation that a fragment name is unique across the whole document.
- Reporting the headings that discovery left out: the skips are reported in development, and the discovery result stays the source of truth.

### Consumer responsibilities

- Own the target collection and its order; keep IDs valid and unique; treat inputs as immutable snapshots (replace the array or entry objects, never mutate values in place). Keep the collection stable across renders — hoist it or memoize it — because the tracker reconfigures whenever the collection prop changes.
- Call `refresh()` after content changes that no scheduled event covers.
- Own presentation: styles, inspection state, previews, disclosures, animations, and empty states; `TocList` function children hand one flat entry per heading in document order, and indentation and any nested list structure are yours.
- Coordinate `activationOffset` with CSS scroll offsets where a landing position must correspond to a crossing.
- Honor the authoring constraints above (one current link per landmark set; the fragment-alias and `<base>` preconditions).
- Verify assistive-technology behavior manually.

## Contributing

Open to pull requests & suggestions.

## License

Licensed under the MIT License - see the [LICENSE file](LICENSE) for details.
