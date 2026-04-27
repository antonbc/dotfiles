# tmux

Personal tmux configuration.

## What is tmux?

tmux lets you split one terminal window into multiple panes (side by side or stacked), and run several "windows" (like browser tabs, but for terminals) inside a single session. You can also detach from a session and reattach later — useful for keeping work running on a remote server.

## The prefix key

tmux shortcuts work in two steps:

1. Press the **prefix** (in this config, `Ctrl+Space`) and let go.
2. Press the next key.

So when the table says "prefix `v`", it means: hold `Ctrl` and tap `Space`, release both, then press `v`.

This config replaces the default prefix (`Ctrl+b`) with `Ctrl+Space`.

| Shortcut             | What it does                                                       |
| -------------------- | ------------------------------------------------------------------ |
| `Ctrl+Space`         | The prefix — press before any of the shortcuts below               |
| prefix `Ctrl+Space`  | Sends an actual `Ctrl+Space` to whatever is running inside tmux    |

## Moving between panes

The four keys `h j k l` are the same arrow-keys vim uses: left, down, up, right.

| Shortcut    | What it does                  |
| ----------- | ----------------------------- |
| prefix `h`  | Move to the pane on the left  |
| prefix `j`  | Move to the pane below        |
| prefix `k`  | Move to the pane above        |
| prefix `l`  | Move to the pane on the right |

## Splitting panes

| Shortcut   | What it does                                                                    |
| ---------- | ------------------------------------------------------------------------------- |
| prefix `v` | Split the current pane into two side-by-side panes (new pane opens on the right) |
| prefix `s` | Split the current pane into two stacked panes (new pane opens below)             |

Both new panes open in the same folder as the one you split from.

## Windows (like tabs)

A "window" in tmux is basically a tab — it fills the screen and can have its own panes inside.

| Shortcut   | What it does                                                              |
| ---------- | ------------------------------------------------------------------------- |
| prefix `c` | Open a new window right **after** the current one, in the same folder    |
| prefix `C` | Open a new window at the **end** of the tab bar, in the same folder      |

Other useful built-in window shortcuts (not customized here, but good to know):

| Shortcut         | What it does                          |
| ---------------- | ------------------------------------- |
| prefix `n`       | Go to the next window                 |
| prefix `p`       | Go to the previous window             |
| prefix `1`…`9`   | Jump to window number 1 through 9     |
| prefix `,`       | Rename the current window             |
| prefix `&`       | Close the current window (asks first) |

Windows are numbered starting at 1 (matches the keyboard layout), and they're renumbered automatically when you close one so there are no gaps. Each window's name is set automatically to the folder it's in.

## Copying text (copy mode)

To copy text from the terminal, you first enter "copy mode", which lets you scroll up and select text with the keyboard.

- **Enter copy mode:** prefix `[`
- **Exit copy mode:** `q` or `Esc`
- **Paste what you copied:** prefix `]`

Once you're in copy mode, the keys below select and copy text. The selection style mirrors vim, but you don't need to know vim — just remember:

| Key       | What it does                                                                |
| --------- | --------------------------------------------------------------------------- |
| `v`       | Start selecting (move the cursor to extend the selection)                   |
| `V`       | Select the whole current line                                               |
| `Ctrl+v`  | Switch the selection to a rectangle/block (good for selecting columns)      |
| `y`       | Copy the selection (to both tmux's internal clipboard and your system clipboard) |

Your system clipboard is hooked up automatically, so after pressing `y` you can paste into any other app with the usual `Cmd+V` / `Ctrl+V`. This works even when you're SSH'd into a remote machine, as long as your local terminal app supports it.

## Cheatsheet

Every shortcut in one table. `Ctrl+Space` is always tapped first and released, then the next key — so `Ctrl+Space+h` means: press `Ctrl+Space`, let go, then press `h`.

| Shortcut                      | What it does                                                  |
| ----------------------------- | ------------------------------------------------------------- |
| `Ctrl+Space`                  | The prefix (press before any shortcut below)                  |
| `Ctrl+Space` `Ctrl+Space`     | Send an actual `Ctrl+Space` to the program inside tmux        |
| `Ctrl+Space+h`                | Move to the pane on the left                                  |
| `Ctrl+Space+j`                | Move to the pane below                                        |
| `Ctrl+Space+k`                | Move to the pane above                                        |
| `Ctrl+Space+l`                | Move to the pane on the right                                 |
| `Ctrl+Space+v`                | Split current pane side-by-side (new pane on the right)       |
| `Ctrl+Space+s`                | Split current pane stacked (new pane below)                   |
| `Ctrl+Space+c`                | New window right after the current one, in the same folder    |
| `Ctrl+Space` then `Shift+C`   | New window at the end of the tab bar, in the same folder      |
| `Ctrl+Space+n`                | Go to the next window                                         |
| `Ctrl+Space+p`                | Go to the previous window                                     |
| `Ctrl+Space+1` … `Ctrl+Space+9` | Jump to window number 1 through 9                           |
| `Ctrl+Space+,`                | Rename the current window                                     |
| `Ctrl+Space+&`                | Close the current window (asks first)                         |
| `Ctrl+Space+[`                | Enter copy mode (to scroll and select text)                   |
| `Ctrl+Space+]`                | Paste what you last copied                                    |
| `v` *(in copy mode)*          | Start selecting text                                          |
| `Shift+V` *(in copy mode)*    | Select the whole current line                                 |
| `Ctrl+v` *(in copy mode)*     | Switch to rectangle/block selection                           |
| `y` *(in copy mode)*          | Copy selection to system clipboard                            |
| `q` or `Esc` *(in copy mode)* | Exit copy mode                                                |
