# Chat Tag Builder for ArchMC

Design your ArchMC chat tag with a live preview, so you don't have to test it in-game over and over. Free, one file, no install.

## How to use it

1. Open `index.html` in any browser.
2. Type your tag in the **Your tag** box, for example `&6&lHELLO`.
3. Watch the preview at the top. It shows your tag next to a player name, like in chat.
4. Click **Copy tag** and paste it into ArchMC's chat tag prompt.

## Build a tag faster

- **Select, then click.** Select some letters and click a colour or a format button. Only those letters change, and your earlier colour comes back after them.
- **No selection.** Click a button and it inserts the code at your cursor.
- **Glitch.** Select letters and click **Glitch selection**. It adds `&k` and restores your colours after them.
- **Rainbow and gradient.** Select text and click the button. Gradients use hex colours, which not every server allows.
- **Start from an example.** The buttons under the tag box load a starter tag you can edit.
- **Tag position.** The preview shows the tag after the name. Use the toggle to see it before the name.

## Codes

| Code | Colour | Code | Colour |
|------|--------|------|--------|
| `&0` | Black | `&8` | Dark Gray |
| `&1` | Dark Blue | `&9` | Blue |
| `&2` | Dark Green | `&a` | Green |
| `&3` | Dark Aqua | `&b` | Aqua |
| `&4` | Dark Red | `&c` | Red |
| `&5` | Dark Purple | `&d` | Light Purple |
| `&6` | Gold / Orange | `&e` | Yellow |
| `&7` | Gray | `&f` | White |

| Code | Format |
|------|--------|
| `&l` | Bold |
| `&o` | Italic |
| `&n` | Underline |
| `&m` | Strikethrough |
| `&k` | Glitching letters |
| `&r` | Reset everything |

**Put the colour first, then the format.** A colour code switches formatting off, so `&6&lHI` is bold orange but `&l&6HI` is not bold.

## Tips

- The counter under the preview shows how many characters you typed and how many show. ArchMC's limit may count one or the other, so check which.
- `&k` swaps each character for a random one of the same width. For a thin glitch, use a thin character like `|` or `!`.
- ArchMC's filter may reject some symbols and words. If your tag is rejected, remove one part at a time to find the cause. Plain keyboard characters are the safest.
- Hex colours (`&#RRGGBB`) and some symbols depend on the server. Test them before relying on them.
- The preview uses your browser's font, so spacing can look a little different in Minecraft.

## Put it online (optional)

1. Upload `index.html` and this file to a GitHub repo.
2. Go to **Settings > Pages**, choose the main branch and the root folder, and save.
3. Your tool will be live at `https://<your-username>.github.io/<repo-name>/`.

## License

MIT. Fork it, improve it, share it.
