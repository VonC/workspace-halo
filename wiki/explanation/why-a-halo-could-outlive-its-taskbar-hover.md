# Why a halo could outlive its taskbar hover

Hovering a VS Code button on the Windows taskbar shows the halo of every
tracked window, so the thumbnail previews tell the windows apart. The halo
should then leave with the cursor. For a while it did not: it could stay on a
maximized, unfocused VS Code window for hours, whatever the mouse did. This
page explains what kept it alive, how the host now ends it, and which log
lines show what holds a halo.

## The symptom of a lingering halo

The halo stayed drawn over a maximized VS Code window that did not have the
focus: usually the border, the name and the logo, sometimes only the border.
Moving the mouse anywhere outside the taskbar did not remove it, and neither
did clicking into the window to give it the focus. Moving the window itself
was the only reliable way to make the halo disappear.

## What the host log recorded

Each host writes a `visibility=<reason>` line whenever the reason for showing
or hiding its halo changes, as listed in
[logs and processes](../reference/logs-and-processes.md). Measuring how long
each shown state lasted settled the question: `visibility=taskbar-hover`
stayed in force for more than four hours in a row, with `focused=false`. It
even survived several Alt+Tab gestures, coming back as `taskbar-hover` each
time Alt was released. Nobody hovers a taskbar for four hours: the trigger
itself was stuck on.

## Why focusing the window could not clear it

`taskbar-hover` ranks above `focused` in the priority order of the
[display triggers](../reference/display-triggers.md). That is deliberate:
hovering the taskbar is an explicit request for identification, so it shows
even the halo of the focused window, as
[why the halo shows only on triggers](why-the-halo-shows-only-on-triggers.md)
explains. The consequence was that once the trigger was stuck, giving the
window the focus could not hide the halo.

## The three surfaces that kept the hover alive

Only a direct taskbar hit starts the trigger. Three kinds of preview surface
can then keep it after the cursor leaves the taskbar, so that the halo stays
visible in the miniatures while you look at them. Each one had a flaw:

- **Thumbnail-class top-level windows of Explorer**: any visible, uncloaked
  `explorer.exe` window with a thumbnail class kept the hover, without
  looking at the cursor at all. Explorer reuses those classes well beyond
  thumbnails: its Alt+Tab island, for instance, is as large as the work area.
  One such window left uncloaked held the halo indefinitely.
- **Child windows of the taskbar**: any visible taskbar child under the cursor
  kept the hover, whatever its size. Taskbar children can report oversized
  rectangles, tens of thousands of pixels wide, so one of them shown could
  cover the whole screen.
- **The band above the taskbar**: Windows 11 can draw miniatures without any
  window of their own, so the host keeps the hover while the cursor stays in a
  band eight taskbar heights deep above a bottom taskbar. With a 48 pixel
  taskbar, the band covers the lowest 384 pixels of the screen, where the VS
  Code panel and terminal usually sit.

Nothing but the cursor leaving every surface ended the hover: no click and no
key press did. This also explains why moving the window helped. Grabbing the
title bar takes the cursor to the top of the screen, out of the band, and
dragging a window makes Explorer display, then put away, its snap surfaces,
which can also put away a stale one.

## How the hover now ends

Two rules replace the open-ended retention:

1. A child or top-level surface counts only while the cursor is on it and it
   lies entirely inside the preview reach: the rectangle of the taskbar that
   started the hover, enlarged by eight taskbar thicknesses on every side.
   Previews open next to their taskbar, so a real preview always fits, while
   a work-area-sized island or an oversized child rectangle never does.
   Moving the cursor off a real preview therefore always ends the hover.
2. A pointer button or a keyboard key held down while the cursor is off the
   taskbar ends the retention at once, whatever surface held it, the band
   included. Clicking a miniature activates its window and closes the
   previews; clicking or typing anywhere else means work has resumed. From
   then on, only a new direct taskbar hit starts the trigger again.

Two safeguards complete them:

- **The overlay visibility check**: on every tick, before applying its
  decision, the host compares the overlay's own visibility bit with the state
  it recorded. On a difference it logs the drift and adopts the real state;
  a halo found shown while it should be hidden is then hidden, and the VS
  Code window is asked to repaint. No drift appeared in the logs of the stuck
  halo: the check guarantees that a halo the host believes hidden cannot
  stay on screen.
- **Double-Shift acknowledges the activation halo**: a double-Shift gesture
  now also dismisses an activation halo still waiting for its first click.
  Before, that activation halo took over as soon as the requested halo ended,
  so the mouse move that should have cleared the requested halo left a halo
  on screen.

## What the band still allows on purpose

The band remains a geometric estimate, because the Windows 11 miniatures it
stands for have no window the host could test. Moving the mouse inside the
band without clicking or typing still keeps the halo: that is what keeps the
halo in the miniatures while you look at them. It leaves as soon as the cursor
leaves the band, or at the first click or key press.

## The log lines that trace a halo

Three lines now tell what holds a taskbar hover halo and why it went away:

- `taskbar hover retained by band|child|flyout <details>`: written each time
  a different kind of preview surface keeps the hover after the cursor left
  the taskbar. For the band, the details give the taskbar rectangle; for a
  child or a flyout, its window class and rectangle. Rectangles print as
  `{left top right bottom}` in screen pixels.
- `taskbar hover ended: <reason>`: written when the hover stops, with one of
  these reasons:
  - `cursor left the taskbar and its previews`;
  - `pointer press`;
  - `key press vk=0x<code>`, with the virtual-key code of the key;
  - `display topology`, when Duplicate mode or a display change suspends the
    previews.
- `overlay visibility drift: recorded=<bool> actual=<bool>`: written when the
  overlay was not in the state the host recorded, just before the host fixes
  it.

A typical hover, with the `workspace-halo:` date and time prefix left out,
reads like this: the cursor reaches the taskbar, moves up into the band, then
a Ctrl press (`vk=0x11`) ends the hover and the focused window hides its halo.

```text
taskbar hover
visibility=taskbar-hover focused=true minimized=false
taskbar hover retained by band taskbar={0 1032 1920 1080}
taskbar hover ended: key press vk=0x11
visibility=focused focused=true minimized=false
```

To investigate a halo that stays visible, open the `native-host.log` of its
window (the **Workspace Halo** output channel prints its path) and read the
last `visibility=` line: its reason names the trigger in force. When that
reason is `taskbar-hover`, the last `taskbar hover retained by` line names the
surface holding it. A `child` or `flyout` whose rectangle lies far from the
taskbar would be a new kind of stale surface, worth reporting with that line.
The complete list of log lines is in
[logs and processes](../reference/logs-and-processes.md), and the exact
retention conditions are in the
[taskbar hover retention details](../reference/display-triggers.md#taskbar-hover-retention-details).
