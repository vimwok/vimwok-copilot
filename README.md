# Copilot adapter

Explicit controls and suggestion keys for the Copilot provider.

```lua
require("nvim_copilot").setup()
```

Requires copilot.vim. Call `init()` before loading the provider to start with it disabled and use the package’s keys.

<!-- package-keys -->
## Developer profile shortcuts

`<leader>` is Space.

| Key | Mode | Action |
| --- | --- | --- |
| `<leader>cpt` | n | Toggle Copilot |
| `<leader>cps` | n | Copilot status |
| `<leader>cpa` | n | Copilot setup |
| `<leader>cpx` | n | Copilot sign out |

#### Copilot (when enabled)

| Key | Mode | Action |
| --- | --- | --- |
| `<C-g><C-y>` | i | Accept (copy) the Copilot suggestion |
| `<C-g><C-n>` | i | Next Copilot suggestion |
| `<C-g><C-p>` | i | Previous Copilot suggestion |
| `<C-g><C-e>` | i | Dismiss the Copilot suggestion |
<!-- /package-keys -->
