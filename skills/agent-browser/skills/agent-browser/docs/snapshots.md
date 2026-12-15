> Source: https://agent-browser.dev/snapshots



Menu


# Snapshots


Copy for LLM


View Markdown


The `snapshot` command returns a compact accessibility tree with refs for element interaction.

## <a href="#options" class="peer" data-card="">Options</a>

Filter output to reduce size:

Compact snapshots (`-c`) keep visible text, status text, and their direct ancestors. Empty sibling branches are removed. Interactive snapshots (`-i`) filter out noninteractive content. MCP snapshots default to interactive; set `interactive: false` to retain visible text and status text.

While a visible modal dialog (`aria-modal="true"` on a `dialog` or `alertdialog`) is open, a snapshot without a selector shows only the content inside the topmost one, the way a screen reader ignores the page behind it. The topmost dialog is the one the browser paints last, so nesting depth, DOM order, and `z-index` do not decide it on their own. A dialog that is closed, hidden, transparent, off-canvas, clipped, or has no size does not hide the page, and `-s` keeps an explicit scope.


``` m-0
agent-browser snapshot                    # Full accessibility tree
agent-browser snapshot -i                 # Interactive elements only (recommended)
agent-browser snapshot -c                 # Compact (remove empty elements)
agent-browser snapshot -d 3               # Limit depth to 3 levels
agent-browser snapshot -s "#main"         # Scope to CSS selector
agent-browser snapshot -i -c -d 5         # Combine options
```


| Option              | Description                                        |
|---------------------|----------------------------------------------------|
| `-i, --interactive` | Only interactive elements (buttons, links, inputs) |
| `-u, --urls`        | Include href URLs for link elements                |
| `-c, --compact`     | Remove empty structural elements                   |
| `-d, --depth`       | Limit tree depth                                   |
| `-s, --selector`    | Scope to CSS selector (every match)                |

## <a href="#output-format" class="peer" data-card="">Output format</a>

The default text output is compact and AI-friendly:


``` m-0
agent-browser snapshot -i
# Output:
# @e1 [heading] "Example Domain" [level=1]
# @e2 [button] "Submit"
# @e3 [input type="email"] placeholder="Email"
# @e4 [link] "Learn more"
```


## <a href="#control-hints" class="peer" data-card="">Control hints</a>

Controls whose accessible name is empty, or shared with another ref in the same snapshot, carry a hint read from the DOM after the ref. Refs themselves are unchanged:


``` m-0
agent-browser snapshot -i
# - link [ref=e1] hint="img:cart"
# - button [ref=e2] hint="icon:icon-trash; in:Blue mug"
# - button [ref=e3] hint="icon:fa-heart; in:Blue mug"
# - button [ref=e4] hint="img:pencil; id:edit-btn; in:Blue mug"
# - textbox "Email" [ref=e5] hint="name:login-email"
# - textbox "Email" [ref=e6] hint="name:newsletter-email"
```


Parts are joined with `; ` in this order, and each appears only when it is found:

| Part | Source |
|----|----|
| `icon:` | SVG sprite id from `<use href="#...">`, the `<svg>` `id` or `data-icon`, or an icon library class such as `lucide-trash` or `fa-heart` |
| `img:` | File name of an image inside the control, without the extension |
| `data-testid:`, `name:`, `id:` | The first of those attributes set on the control, skipping values that look auto-generated |
| `in:` | Text of the nearest table row, list item, or article around the control |

Hints are on by default in every snapshot mode. In `--json` output the hint sits in the `snapshot` text and the `refs` map keeps its empty `name`. Iframe refs never get a hint.

A hint is not the accessible name. `find role <role> --name` and stale-ref recovery match on the name only, so act on these elements by ref. A control with no name and nothing to read still prints with no hint.

## <a href="#using-refs" class="peer" data-card="">Using refs</a>

Refs from the snapshot map directly to commands:


``` m-0
agent-browser click @e2      # Click the Submit button
agent-browser fill @e3 "a@b.com"  # Fill the email input
agent-browser get text @e1        # Get heading text
```


## <a href="#ref-lifecycle" class="peer" data-card="">Ref lifecycle</a>

Surviving DOM elements retain their refs across snapshots and same-document updates. Replacing an element or navigating its page or iframe invalidates its refs without recycling IDs. Virtual accessibility nodes have snapshot-local refs. Using a ref issued for a document that has since been replaced, in the page or in its iframe (for example by a click that loads a new page), fails with "Ref @eN is from a document that is no longer loaded". A snapshot taken while the document is being replaced fails with "The document changed while the snapshot was being captured"; run it again. Re-snapshot after interactions to observe changes, and always after navigation:


``` m-0
agent-browser click @e4      # Navigates to new page
agent-browser snapshot -i    # Get fresh refs
agent-browser click @e8      # Use a ref from the new snapshot
```


A ref keeps pointing at its DOM node while that node exists. If the node was replaced, agent-browser falls back to the one element with the same role and name, but only when the ref was unique in its snapshot. When duplicates make the match ambiguous, the action fails without acting. Run `snapshot` again and use a fresh ref.

If a snapshot fails because its scope matches nothing, you can still use refs from the last successful snapshot as long as the document has not changed.

`back` and `forward` are the exception to that lifecycle. When Chrome restores a document you snapshotted earlier from its back/forward cache, or a step stays in the same document, the refs issued for that document stay valid, including refs inside same-origin iframes and cross-origin OOPIFs. Chrome caches up to 6 documents per tab, and the command reports `refsValid` when earlier refs survived. A restored ref is checked when an action uses it, so a node the page removed or replaced after the restore fails as stale instead of matching by role and name. Any other navigation, such as a page sent with `Cache-Control: no-store`, replaces the refs and fails with "Ref @eN is from a document that is no longer loaded".

## <a href="#annotated-screenshots" class="peer" data-card="">Annotated screenshots</a>

For visual context alongside text snapshots, use `screenshot --annotate` to overlay numbered labels on interactive elements. Each label `[N]` maps to ref `@eN`:

In native mode, annotated screenshots currently work on the CDP-backed browser path (Chromium/Lightpanda). The Safari/WebDriver backend does not yet support `--annotate`.


``` m-0
agent-browser screenshot --annotate ./page.png
# -> Screenshot saved to ./page.png
#    [1] @e1 button "Submit"
#    [2] @e2 link "Home"
#    [3] @e3 textbox "Email"
agent-browser click @e2
```


Headless Chromium screenshots hide native scrollbars for consistent image output. Pass `--hide-scrollbars false` when launching to keep native scrollbars visible.

Annotated screenshots also cache refs, so you can interact with elements immediately. This is useful when the text snapshot is insufficient for unlabeled icons, canvas content, or visual layout verification.

If an annotated capture fails, the previous refs stay in place as long as the document has not changed.

## <a href="#iframes" class="peer" data-card="">Iframes</a>

Presentational iframes use the same `Iframe` role for snapshots and stale-ref recovery.

Snapshots automatically detect and inline iframe content. Each `Iframe` node in the main frame is resolved and its child accessibility tree is included directly beneath it. Refs assigned to elements inside iframes carry frame context, so interactions work without switching frames first.


``` m-0
agent-browser snapshot -i
# @e1 [heading] "Checkout"
# @e2 [Iframe] "payment-frame"
#   @e3 [input] "Card number"
#   @e4 [button] "Pay"

agent-browser fill @e3 "4111111111111111"
agent-browser click @e4
```


Nested iframes are expanded up to 4 levels deep. Cross-origin iframes that block accessibility tree access and empty iframes are silently omitted.

A cross-origin frame can still share the page's renderer process, for example two ports on the same host. That frame has no CDP session of its own, so agent-browser takes the ref's press point from the browser's own box geometry, which stays correct across origin boundaries, frame nesting, and transformed frames. The browser then names the element and frame that would receive that exact point, and the click is refused unless the receiver is the ref itself, an element inside it, a label for it, or the frame the ref embeds.

To scope a snapshot to a single iframe, switch into it first:


``` m-0
agent-browser frame @e2
agent-browser snapshot -i       # Only elements inside that iframe
agent-browser frame main        # Return to main frame
```


## <a href="#best-practices" class="peer" data-card="">Best practices</a>

1.  Use `-i` to reduce output to actionable elements
2.  Re-snapshot after page changes to get updated refs
3.  Scope with `-s` for specific page sections
4.  Use `-d` to limit depth on complex pages
5.  Use `screenshot --annotate` when visual context is needed alongside refs

## <a href="#json-output" class="peer" data-card="">JSON output</a>

For programmatic parsing in scripts:


``` m-0
agent-browser snapshot --json
# {"success":true,"data":{"snapshot":"...","refs":{"e1":{"role":"heading","name":"Title"},...}}}
```


Note: JSON uses more tokens than text output. The default text format is preferred for AI agents.

## <a href="#post-action-observations" class="peer" data-card="">Post-action observations</a>

Pass `--observe` to a command that changes the page and its reply carries `data.observation` with the same full, unchanged, or delta body, so one call both acts and reports the change. In `batch`, each row keeps it under `result.observation`. On Chrome/CDP the observation waits a short, bounded time for the requests the command started and reports them under `data.observation.network`, so the same reply says whether the settle finished, what is still loading, what failed, and which page errors the action raised. Text output renders those signals as `network: waited ...`, `network: still loading ...`, `network: failed ...`, `network: settle incomplete` when `settled` is false with nothing pending (dropped events, a closed stream, or a request cap), and `page error: ...` lines.


``` m-0
agent-browser --observe click @e3
```


See <a href="/commands#post-action-observations" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Commands</a> for the skip and error cases, frame-scoped snapshots, the `batch` rule, and the `AGENT_BROWSER_OBSERVE`, `observe` config, and `--observe=false` switches.


<a href="/selectors" class="group grid w-fit grid-cols-[auto_1fr] items-center gap-x-1.5 gap-y-1 text-gray-1000"><span class="text-gray-900 text-sm col-start-2">Previous</span><span class="row-start-2 font-medium col-start-2">Selectors</span></a><a href="/sessions" class="group grid w-fit grid-cols-[1fr_auto] items-center gap-x-1.5 gap-y-1 justify-self-end text-right text-gray-1000"><span class="text-gray-900 text-sm col-start-1">Next</span><span class="row-start-2 font-medium col-start-1">Sessions</span></a>


