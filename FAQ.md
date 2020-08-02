### How to display dot (.) files

Execute `hidden:set` adtion or hit `!` to toggle.


### How to filter nodes

Execute `include` or `exclude` action or hit `fi` or `fe` to enter a pattern (Vim's regular expression) to filter nodes.

### How to get back from fern without performing actions (split window)

Use one of the following Vim's native mapping

| Mapping | Description |
| --- | --- |
| `<C-o>` | Get back to a previous cursor position |
| `<C-^>` (`<C-6>`) | Jump to an alternative buffer |

### How to get back from fern without performing actions (drawer style)

Use one of the following Vim's native mapping

| Mapping | Description |
| --- | --- |
| `<C-w>p` | Jump to the previous window |
| `:q` | Close the drawer (it automatically jumps to the previous window) |

Or use `-stay` option to show fern drawer like

```
:Fern -drawer -stay .
```
