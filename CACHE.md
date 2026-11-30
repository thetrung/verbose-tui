# verbose-tui — API Cache

## Project Summary

**verbose-tui** (`v0.2.1`) is a **Ratatui-inspired**, **100% pure VerBose-Lang** (zero custom C files, zero `ncurses`) zero-GC, double-buffered Terminal UI framework. It pairs an Arena-allocated front/back cell diff renderer (24-bit TrueColor RGB + ANSI attributes) with direct POSIX `termios`/`ioctl`/`poll` FFI, percentage/fixed layout splits, and Unicode widgets.

- **Umbrella Include**: `Include "tui.vb"` (re-exports `tui_types.vb`, `tui_term.vb`, `tui_layout.vb`, `tui_buffer.vb`, `tui_widgets.vb`)

---

## Types, Colors, Styles & Events (`src/tui_types.vb`)
*Public enums:* `TuiKey`, `TuiBorderStyle`, `TuiAttr`
*Public structs:* `TuiRect`, `TuiColor`, `TuiStyle`, `TuiCell`, `TuiEvent`

| Function | Description |
| :--- | :--- |
| `TuiColorDefault() As TuiColor` | Return terminal-default (unset) color. |
| `TuiRgb(r, g, b As Byte) As TuiColor` | Construct a 24-bit TrueColor RGB `TuiColor`. |
| `TuiStyleDefault() As TuiStyle` | Return default foreground/background style with no attributes. |
| `TuiStyleFg(fg As TuiColor) As TuiStyle` | Construct a style with foreground color `fg` and default background. |
| `TuiStyleFull(fg, bg As TuiColor, attrs As Integer) As TuiStyle` | Construct a style with foreground, background, and `TuiAttr` bitmask. |
| `TuiColorEq(a, b As TuiColor) As Boolean` | Return `True` if two `TuiColor` values are equal. |
| `TuiStyleEq(a, b As TuiStyle) As Boolean` | Return `True` if two `TuiStyle` values match in fg, bg, and attrs. |
| `TuiCellEq(a, b As TuiCell) As Boolean` | Return `True` if two cells have the same codepoint and style. |
| `TuiWhite()`, `TuiGray()`, `TuiDarkBg()`, `TuiSurfaceBg()`, `TuiCyan()`, `TuiGreen()`, `TuiYellow()`, `TuiRed()`, `TuiPurple()` | Theme palette `TuiColor` constructors. |
| `TuiPollEvent(timeoutMs As Integer) As TuiEvent` | Poll stdin/SIGWINCH for up to `timeoutMs` ms and return decoded `TuiEvent`. |

---

## Pure-VerBose POSIX Terminal Backend (`src/tui_term.vb`)
*Public structs:* `PosixTermios`, `PosixWinsize`, `PosixPollFd`

| Function / Sub | Description |
| :--- | :--- |
| `TuiTermInit() As Integer` | Switch tty into raw mode + alternate screen, hide cursor, install `SIGWINCH`/`SIGINT`/`SIGTERM` handlers (`1` on success). |
| `TuiTermShutdown()` | Restore original `termios`, show cursor, and leave alternate screen. |
| `TuiTermGetSize(ByRef outW, outH As Integer)` | Query terminal columns/rows via `TIOCGWINSZ` (defaults to `80×24`). |
| `TuiTermWasResized() As Integer` | Return `1` once if `SIGWINCH` fired since the last check, else `0`. |
| `TuiTermWriteBytes(data As Pointer, length As Integer)` | Write `length` bytes reliably to stdout (`fd 1`). |
| `TuiUtf8Encode(cp As Integer, dst As Pointer) As Integer` | Encode Unicode codepoint `cp` as UTF-8 into `dst`; returns byte count (`1..4`). |
| `TuiDecodeKeyBytes(buf As Pointer, length As Integer, ByRef outCh As Integer) As Integer` | Decode raw terminal bytes / ANSI CSI escape sequences into a `TuiKey` code. |
| `TuiTermPollKey(timeoutMs As Integer, ByRef outCh As Integer) As Integer` | Wait up to `timeoutMs` ms via `poll()` for key input or resize event. |
| `TuiFmtInt(v As Integer, dst As Pointer) As Integer` | Format integer `v` into `dst` via `snprintf` and return byte length. |

---

## Double-Buffered Cell Grid & ANSI Diff Renderer (`src/tui_buffer.vb`)
*Public structs:* `TuiBuffer`

| Function / Sub | Description |
| :--- | :--- |
| `TuiBufferCreate(ByRef a As Arena, maxW, maxH As Integer) As TuiBuffer` | Allocate front/back cell grids and ANSI output buffer inside `Arena` `a`. |
| `TuiBufferResize(ByRef b As TuiBuffer, w, h As Integer)` | Update active viewport dimensions (clamped to `maxW`/`maxH`) and invalidate front buffer. |
| `TuiBufferArea(ByRef b As TuiBuffer) As TuiRect` | Return the full `(0, 0, w, h)` `TuiRect` of buffer `b`. |
| `TuiBufferClear(ByRef b As TuiBuffer, style As TuiStyle)` | Fill back buffer with spaces using `style`. |
| `TuiSetCell(ByRef b As TuiBuffer, x, y, ch As Integer, style As TuiStyle)` | Write Unicode codepoint `ch` and `style` at `(x, y)` (clipped to bounds). |
| `TuiGetCell(ByRef b As TuiBuffer, x, y As Integer) As TuiCell` | Read cell from back buffer at `(x, y)`. |
| `TuiFillRect(ByRef b As TuiBuffer, r As TuiRect, ch As Integer, style As TuiStyle)` | Fill rectangle `r` with codepoint `ch` and `style`. |
| `TuiPutStr(ByRef b As TuiBuffer, x, y, maxW As Integer, text As String, style As TuiStyle)` | Write UTF-8/ASCII string starting at `(x, y)` clipped to `maxW` columns. |
| `TuiBufferDiff(ByRef b As TuiBuffer) As Integer` | Diff back vs. front buffers into minimal ANSI escape bytes in `b.outBuf`; returns byte length. |
| `TuiBufferFlush(ByRef b As TuiBuffer)` | Compute ANSI diff and flush frame to stdout in a single POSIX `write()`. |

---

## Layout Engine (`src/tui_layout.vb`)

| Function / Sub | Description |
| :--- | :--- |
| `TuiRectMake(x, y, w, h As Integer) As TuiRect` | Construct a `TuiRect` with negative width/height clamped to `0`. |
| `TuiRectInner(r As TuiRect, padX, padY As Integer) As TuiRect` | Inset rectangle `r` by horizontal `padX` and vertical `padY`. |
| `TuiSplitVFixed(area As TuiRect, topH As Integer, ByRef topOut, botOut As TuiRect)` | Split `area` vertically into a fixed `topH`-row top pane and remaining bottom pane. |
| `TuiSplitV3(area As TuiRect, headerH, footerH As Integer, ByRef headOut, bodyOut, footOut As TuiRect)` | Split `area` into fixed header, flexible body, and fixed footer panes. |
| `TuiSplitHPercent(area As TuiRect, leftPct As Integer, ByRef leftOut, rightOut As TuiRect)` | Split `area` horizontally by percentage (`0..100`) into left and right panes. |
| `TuiSplitVPercent(area As TuiRect, topPct As Integer, ByRef topOut, botOut As TuiRect)` | Split `area` vertically by percentage (`0..100`) into top and bottom panes. |
| `TuiCenterRect(area As TuiRect, w, h As Integer) As TuiRect` | Center a `w × h` rectangle inside `area`. |

---

## Built-In Widgets (`src/tui_widgets.vb`)

| Function / Sub | Description |
| :--- | :--- |
| `TuiDrawBlock(ByRef b As TuiBuffer, area As TuiRect, title As String, borderKind As Integer, borderStyle, titleStyle As TuiStyle) As TuiRect` | Draw a bordered panel (`Plain`/`Rounded`/`Double`/`ASCII`) with optional title; returns inner content `TuiRect`. |
| `TuiDrawParagraph(ByRef b As TuiBuffer, area As TuiRect, text As String, style As TuiStyle)` | Render multi-line `\n`-separated text clipped to `area`. |
| `TuiDrawGauge(ByRef b As TuiBuffer, area As TuiRect, percent As Integer, label As String, fillStyle, emptyStyle As TuiStyle)` | Render a `0..100%` progress bar with optional centered label. |
| `TuiDrawSparkline(ByRef b As TuiBuffer, area As TuiRect, values() As Integer, count, maxVal As Integer, style As TuiStyle)` | Render an 8-level Unicode (`▁▂▃▄▅▆▇█`) bar chart scaled to `maxVal`. |
| `TuiDrawList(ByRef b As TuiBuffer, area As TuiRect, items() As String, count, selected As Integer, normalStyle, selStyle As TuiStyle)` | Render a scrollable selectable item list with `▸` indicator. |
| `TuiDrawTabs(ByRef b As TuiBuffer, area As TuiRect, titles() As String, count, active As Integer, normalStyle, activeStyle As TuiStyle)` | Render a horizontal tab bar highlighting the `active` tab. |
| `TuiDrawStatusBar(ByRef b As TuiBuffer, area As TuiRect, leftText, rightText As String, style As TuiStyle)` | Render a full-width status bar with left-aligned and right-aligned text. |
