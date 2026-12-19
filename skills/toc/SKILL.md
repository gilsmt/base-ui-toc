---
name: toc
description: Add this unstyled, copy-and-paste Base UI Table of Contents to a React 19 project — fetch src/table-of-contents.tsx, adapt it safely to the project's conventions, component location, framework and styling system, then wire TocRoot/TocList/TocLink (and optionally TocIndicator/TocValue) into a page for in-page navigation and current-section tracking. Use when asked to add a table of contents, an "On this page" nav, in-page anchor navigation, or scroll-spy/current-location highlighting, or when given this skill from base-ui-toc.
---

# toc

base-ui-toc is one unstyled file — [`src/table-of-contents.tsx`](https://raw.githubusercontent.com/gilsmt/base-ui-toc/master/src/table-of-contents.tsx) — for in-page navigation alongside Base UI. Its links are native anchors: the browser owns fragment navigation, scrolling, history and focus. The component only tracks which target is current and marks that link with `aria-current="location"`. It ships no styles, generates no heading IDs, and intercepts no clicks.

Fetch the component file itself; do not reimplement it from the examples below or from memory. The [README](https://github.com/gilsmt/base-ui-toc/blob/master/README.md) is the full API reference for anything this skill does not cover.

## Work in passes

Don't rebuild the project's navigation or restyle the docs unasked. Start small, see it work, and go deeper only when the small one works or the user asks.

- **Pass 1, a minimal integration.** One page, one lane (below), the viewport as the surface unless the page obviously scrolls an inner element, a flat list, and only the CSS the indicator needs. Verify it (below), then stop and report.
- **Later passes, when asked:** nested lists with `groupHeadings`, an element scroller, `TocValue` readouts, custom `render` elements, sticky/mobile presentations, or wiring `refresh()` into content-change handlers. One addition per pass, each verified and reported.

## The loop (each pass)

1. **Read the project first.** Its package manager (lockfile), React version, framework (plain Vite/Next/etc.), where shared components and styles live, what its neighbours import, and how it names files. You'll add the TOC _inside_ that setup, not next to it.
2. **Pick one page, one lane, one surface** (table below) — and check the target headings actually have IDs before you write any JSX.
3. **Install** only what's missing: `@base-ui/react` and `@base-ui/utils` with the project's package manager. React 19 is a peer dependency. Don't switch managers or add a second lockfile.
4. **Get the file** (below) into the project's component directory, following its naming and location conventions.
5. **Adapt it safely** (below) — the smallest edits that make it belong in this codebase.
6. **Wire it in** beside the content it tracks, styling at the call site in the project's system — not inside the copied parts.
7. **Verify** with the project's own typecheck/lint/test/build commands, plus a scroll in a real browser or dev server.
8. **Report only what you ran and saw**: files changed, the lane and surface chosen and why, adaptations made to the copied file, commands and their actual output, and anything left unresolved.

## Pick the lane and surface

`TocRoot` takes exactly one lane; passing both or neither throws. One root tracks one surface.

| Situation                                                                             | Lane                                 | Notes                                                                                                                                    |
| ------------------------------------------------------------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Headings already in the DOM with IDs; the page wants its `h2`–`h6` discovered         | `headings` + `useTocHeadings(scope)` | Discovery runs in a layout effect (one snapshot per scope identity), never in render; the caller's callback ref hands the scope to state |
| Heading data is known ahead of the DOM (MDX/CMS/build-time list)                      | `headings` with your own data        | Server and first client render then match; `discoverHeadings` is still available for explicit re-discovery later                         |
| Targets aren't headings, or you hand-pick the order/subset, or you want a nested list | `targetIds`                          | You own discovery/grouping: `discoverHeadings` + `groupHeadings`, plain `TocList`/`TocItem` children, nested lists authored by you       |
| The page scrolls the document                                                         | omit `scrollElement`                 | The viewport is the surface                                                                                                              |
| An inner element scrolls the content                                                  | `scrollElement={el}`                 | Targets must be descendants of that element (not the element itself); same document only                                                 |
| Tracking must pause for a subtree/state                                               | `scrollElement={null}`               | Deactivates tracking (`currentId` is `null`); not a fallback to the viewport                                                             |

Heading titles come from the heading text (nested `hidden`/`aria-hidden` subtrees, `script` and `style` stripped, whitespace collapsed). A heading with no valid ID, a duplicate ID, or no text is skipped with a development warning — discovery never invents IDs, so missing IDs are a content/authoring prerequisite, not something to patch around at runtime.

## Install and get the file

```sh
# with the project's manager — one of:
npm install @base-ui/react @base-ui/utils
pnpm add @base-ui/react @base-ui/utils
bun add @base-ui/react @base-ui/utils
```

Fetch the single source file into the project's component directory (e.g. its `components/` folder, under whatever name its conventions use):

```text
https://raw.githubusercontent.com/gilsmt/base-ui-toc/master/src/table-of-contents.tsx
```

- If a file already sits at the destination, diff it against the fetched one first and merge deliberately. Never overwrite local modifications silently.
- The file imports `@base-ui/react/internals/useRenderElement`, `@base-ui/react/use-render`, and several `@base-ui/utils/*` helpers. Confirm those resolve against the installed versions. If they don't, report the version conflict — don't rewrite the tracker against guessed APIs, and don't pin or downgrade packages unasked.
- If the file can't be fetched (no network), ask the user to drop it into the repo rather than reconstructing it.

## Adapt safely

Copy first, adapt second, and keep every adaptation as small as the project's standards allow. When in doubt, prefer the upstream file unchanged plus styling at the call site over editing its internals.

Do:

- **Match the neighbourhood**: file location and name, export style, import style (`import * as React` vs named imports), path alias vs relative, and the project's formatter/lint rules — run its formatter/config on the copied file, don't hand-impose foreign style.
- **Keep the `"use client"` directive only if the project needs it** (a server-component framework where this file crosses the boundary). In a plain client app it is inert; follow the project's convention for client modules.
- **Style at the call site**: parts accept `className`/`style` (including state functions) and `render`. Use the project's system — Tailwind classes, CSS module, sibling `.css`, or global stylesheet — and don't introduce a second styling system or component library.
- **Rename exports or the file only** when the project genuinely requires it (naming convention, a name clash), and update every import/call site consistently, including the exported types (`Heading`, `HeadingNode`, `TocRootProps`, …).

Don't:

- **Change behavior while adapting.** The tracking rule (last crossed target wins, plus the bottom exception), lane validation, `href = "#" + encodeURIComponent(id)`, `aria-current` ownership, discovery skip rules, and the SSR contract (`currentId` is `null` on the server and first client render) are the component's contract — preserve them. If a project standard truly conflicts, raise it and get agreement before changing semantics, and call the change out in your report.
- Sort, dedupe, trim, decode or rewrite target IDs. IDs are raw and case-sensitive; invalid or duplicate entries throw by design.
- Generate heading IDs, slugify titles, or mutate the article DOM to make discovery "work". Reuse the project's existing heading-ID mechanism (MDX slugger, CMS field) if it has one; otherwise surface missing IDs as a prerequisite.
- Intercept link clicks, add `MutationObserver`s/intervals/polling, or smooth-scroll hacks. The browser navigates; after stationary layout changes (images/fonts loading above the content) the content owner calls `refresh()` via `actionsRef`.
- Leave example content, debug logging, or placeholder filler from the source in the integration.

## Wire it in

Headings lane (adjust the import path and ref pattern to the project):

```tsx
import {
    TocRoot,
    TocTitle,
    TocIndicator,
    TocList,
    TocItem,
    TocLink,
    useTocHeadings,
} from "<the component path chosen above>";

const TOC_TITLE_ID = "page-toc-title";

export function ArticlePage() {
    const [article, setArticle] = React.useState<HTMLElement | null>(null);
    const headings = useTocHeadings(article);

    return (
        <>
            <TocRoot
                headings={headings}
                aria-labelledby={TOC_TITLE_ID}
                className="toc-root"
            >
                <TocTitle id={TOC_TITLE_ID}>On this page</TocTitle>
                <TocIndicator className="toc-indicator" />
                <TocList>
                    {(entry) => (
                        <TocItem
                            style={{
                                paddingInlineStart: (entry.level - 2) * 12,
                            }}
                        >
                            <TocLink targetId={entry.id}>{entry.title}</TocLink>
                        </TocItem>
                    )}
                </TocList>
            </TocRoot>
            <article ref={setArticle}>
                {/* content with id'd headings */}
            </article>
        </>
    );
}
```

The function child of `TocList` maps the root's parsed headings in document order and is keyed for you; style indent by `entry.level` yourself. It throws under the `targetIds` lane, which owns no headings — there you render plain children from `groupHeadings(headings)` and author any nesting. A nested `TocList` with function children would map the same root entries again; nest with plain children instead.

Style only what the component leaves to you, in the project's stylesheet idiom:

```css
.toc-root {
    position: relative; /* the indicator positions against the root */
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

Anchor landings clear fixed headers through CSS, not the component: `scroll-padding-top` on the scroller and `scroll-margin-top` on the headings. `activationOffset` only moves the crossing line; it does not move where a click lands.

## Rules that matter

- **Exactly one lane** per `TocRoot`, and **one root per surface**.
- **Keep the collection stable**: hoist it or memoize it. A collection rebuilt every render reconfigures the tracker and re-renders every link. Treat inputs as immutable — replace the array/entries, never mutate.
- **IDs must be valid and unique** document-wide (non-empty, no ASCII whitespace, no unpaired surrogates). The component never trims, decodes, case-folds or generates them.
- **One current link per target per landmark**: render at most one link per target inside one navigation, so only one element carries `aria-current="location"`. Separate roots may link the same targets.
- `TocLink`, `TocIndicator` and `TocValue` must render **inside a `TocRoot`**; outside one they throw. Outside the collection, use a plain `<a>`.
- A `render` replacement must spread the received props (including component-owned `href`, `aria-current`, `data-*`) and **forward the ref** to its DOM node. For `TocLink` it must natively activate navigation — an element that intercepts activation breaks the contract.
- Name the landmark accessibly: a `TocTitle` with an `id` plus `aria-labelledby` on the root, or your own `aria-label` overriding the default `"Table of contents"`.
- Expect empty server/first-render markup from client-side discovery. Don't add render-time `document` reads, loading placeholders, or hydration hacks to hide it; pass server-known heading data instead when SSR output matters.
- Non-goals stay out unless explicitly asked: reading progress, per-target visibility, heading-ID generation, continuous DOM monitoring, controlled current-location overrides, shadow roots/cross-document targets.

## Verify

Run the project's existing commands (discovered from its `package.json`/lockfile — typecheck, lint, tests, build). Don't add a new test harness for a pass-1 integration.

Then, in a browser or dev server, confirm:

- Clicking a link lands on its heading, clear of any sticky header; the link navigates natively even with JavaScript off.
- Scrolling updates exactly one `aria-current="location"` link (and the indicator, hidden until a current link has a box); above the first heading there is none, and at the bottom of a scrollable surface the last available target becomes current.
- The landmark has the intended accessible name, and keyboard/assistive-technology behavior is checked manually — the component guarantees semantics, not your presentation of them.
- Development warnings name any skipped headings (missing/duplicate ID, empty title, hidden subtree) — fix the content or IDs, not the validation.

## Report

Tell the user: the destination path and any adaptations made to the copied file (and why each was necessary), the lane/surface chosen, dependencies and styles added, the commands you actually ran with their output, the browser checks you performed, and any unresolved prerequisite (missing heading IDs, a Base UI version conflict, assistive-technology verification still owed).
