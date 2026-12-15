# UI strategy for Pi on a VPS through Herdr and Ghostty

## Decision

For a setup where Pi runs on a headless VPS, Herdr owns the persistent remote session, and Ghostty is the local terminal, the primary UI should be **Pi's terminal user interface (TUI)**. Use Pi TUI components for dialogs and forms, Unicode Mermaid for diagrams, and Kitty graphics only as an optional image layer.

Glimpse is not the right default in this topology. It creates a native WebView or Chromium window on the machine where the process runs, which is the VPS rather than the user's desktop. Glimpse documents Linux backends based on GTK/WebKitGTK or a system Chromium window, both of which assume a graphical desktop session ([Glimpse README](https://github.com/hazat/glimpse#readme)).

## Why the terminal is the correct UI boundary

Herdr's remote mode runs a thin client locally, connects over SSH, and streams the remote session into the local terminal. It also bridges local clipboard images into the remote session, which confirms that the intended user-facing boundary is the local Herdr client rather than a remote desktop ([Herdr remote access](https://herdr.dev/docs/persistence-remote/), [Herdr workflow guide](https://herdr.dev/docs/how-to-work/)).

Pi exposes terminal-native components for selection lists, settings, dialogs, overlays, widgets, Markdown, and images. These components render through the terminal stream, so they survive the VPS and SSH boundary without requiring X11, Wayland, Virtual Network Computing (VNC), or a browser on the server ([Pi TUI components](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/tui.md)).

Ghostty supports the Kitty graphics and keyboard protocols. Pi explicitly supports Ghostty for inline images and fullscreen terminal operation ([Ghostty features](https://ghostty.org/docs/features), [Pi terminal setup](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/terminal-setup.md), [Pi usage](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/usage.md)).

## Recommended layers

| Need | Recommended mechanism | Reliability |
|---|---|---:|
| Confirmation, form, picker, menu | Pi TUI component or overlay | High |
| Status, progress, active mode | Pi widget, status item, footer, or Herdr pane UI | High |
| Architecture and flow diagrams | Mermaid rendered as Unicode | High |
| Screenshots and generated charts | Kitty graphics through Pi and Herdr | Experimental in Herdr |
| Large report or interactive dashboard | HTML on VPS through an SSH local port forward | High, but separate from the TUI |
| Native popup on the local desktop | A purpose-built local companion | Requires new client/server integration |
| Native Glimpse window started by server-side Pi | Do not use | Window opens on the wrong machine or fails headless |

## Mermaid is the best default visual format

Pi does not need a browser to render Mermaid. Its Mermaid transformer converts top-level Mermaid blocks into styled Unicode terminal diagrams, and falls back to the original block if the diagram does not fit the available width ([Pi Mermaid transformer](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/interactive/components/mermaid.ts)).

This makes Mermaid especially suitable over Herdr because it is text, remains selectable, survives reconnects and history replay, and does not depend on graphics protocol negotiation.

Recommended Pi setting:

```json
{
  "tuiMode": "fullscreen",
  "markdown": {
    "mermaid": "streaming"
  },
  "terminal": {
    "showImages": true
  }
}
```

## Kitty graphics should be optional

Ghostty supports the Kitty graphics protocol, and Pi can render images through it. The protocol explicitly supports remote clients by transferring base64 image data in chunked escape sequences rather than asking the local terminal to read a remote file ([Kitty graphics protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/#remote-client)).

Herdr also supports Kitty graphics, including attached clients and remote panes, but its official configuration describes the feature as experimental and disabled by default ([Herdr configuration](https://herdr.dev/docs/configuration/#kitty-graphics)). Enable it only if inline images provide enough value to justify testing redraw, reconnect, resizing, and bandwidth behavior:

```toml
[experimental]
kitty_graphics = true
```

Keep Mermaid and text fallbacks even after enabling it. Images should improve the experience, not become required to understand a response.

## Rich HTML should use an SSH tunnel

For reports that genuinely need browser interaction, run a short-lived service bound to loopback on the VPS and expose it only through SSH local forwarding. OpenSSH defines `-L` as forwarding a local client port to a host and port reachable from the remote side ([OpenSSH manual](https://man.openbsd.org/ssh.1#L)).

Example:

```bash
# VPS
python3 -m http.server 8765 --bind 127.0.0.1 --directory ./report

# Local machine
ssh -N -L 8765:127.0.0.1:8765 server
```

Then open `http://127.0.0.1:8765` locally. Do not expose an unauthenticated report server publicly merely to avoid the tunnel.

## Configuration notes

- Prefer `herdr --remote <host>` over first opening SSH and then starting Herdr. Herdr documents the former as the path that feels local and supports clipboard-image bridging.
- Do not nest tmux inside Herdr unless a workflow specifically requires it. Herdr already provides persistence and panes, while another terminal multiplexer adds keyboard and graphics translation boundaries.
- Ghostty's `+ssh` wrapper helps ordinary SSH sessions install terminfo and forward terminal identity. Herdr panes deliberately use a stable terminal abstraction, so `+ssh` is useful for direct SSH shells but is not the central solution for Herdr's own remote mode ([Ghostty SSH](https://ghostty.org/docs/features/ssh)).
- Pi recommends `keybind = alt+backspace=text:\x1b\x7f` in Ghostty. Avoid legacy `shift+enter=text:\n` mappings unless another application still requires them, because they collapse the key into a raw linefeed before Pi receives it ([Pi terminal setup](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/terminal-setup.md#ghostty)).

## Suggested architecture

```mermaid
flowchart LR
    A[Pi on VPS] -->|text, TUI, optional Kitty graphics| B[Herdr server]
    B -->|SSH session protocol| C[Local Herdr thin client]
    C --> D[Ghostty]
    D --> E[User]

    A -. rich HTML .-> F[Loopback web server on VPS]
    F -. SSH local port forward .-> G[Local browser]
```

## Final recommendation

1. Build interactive Pi features with TUI components, not Glimpse.
2. Keep fullscreen mode and streaming Unicode Mermaid as the default visual layer.
3. Enable Herdr Kitty graphics only as a tested enhancement for images.
4. Use a loopback web server plus SSH forwarding for rich dashboards.
5. Remove Glimpse from the VPS if no local or graphical use case depends on it; otherwise keep it installed but do not invoke it from remote Pi sessions.
