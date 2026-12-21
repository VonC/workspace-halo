# Changelog

## Unreleased

## 0.0.25

- Stop a halo from staying on screen after the cursor leaves the taskbar: a
  thumbnail flyout, a taskbar child or the band above the taskbar now keeps the
  hover only while the cursor is on it and it lies within the taskbar's reach,
  and a click or key press off the taskbar ends it.
- Hide and repaint a halo found shown while it should be hidden, and log which
  surface held a taskbar hover and why the hover ended.
- Let a double-Shift dismiss a pending activation halo, so the next input
  clears every halo it showed.
- Upgrade the `@vscode/vsce` packaging tool to 4.1.1 and update its lockfile
  entries for 22 security advisories; none of them ships in the extension.

## 0.0.24

- Stop VS Code windows from taking turns coming to the front after a monitor
  unplug: the native host now intercepts a minimize only when it observes the
  window go from shown to minimized without its own doing, so late or
  reordered minimize events no longer restart the interception.
- Keep the thumbnail halo for every prompt minimize, with exactly one restore
  per interception; a minimize seen while the replay is pending completes it
  instead of restoring the window again.
- Let minimizes of unknown age, uncertain own calls, and capped or latched
  cases through without the halo, and log each decision in
  `native-host.log`.
- Package only the extension runtime in the VSIX: the manifest, README,
  changelog, license, icon, bundled extension and native host, without the
  local review files, effort documents and build scripts.
- Update the `fast-uri`, `js-yaml` and `undici` entries of the packaging
  toolchain for twelve security advisories; none of them ships in the
  extension.

## 0.0.23

- Show the halo for a linked Git worktree whatever its folder is named, as
  long as its main working tree holds the same
  `.vscode\<name>.code-workspace`; the worktree's own logo is used.
- Draw the worktree branch in italic under the workspace name, same font and
  size, with both lines centered together; a detached HEAD shows the short
  commit, and a branch switch redraws the line.
- Add `workspaceHalo.showBranch` (default `false`) to show the branch line in
  any Git working tree; the native host receives it as `--branch`.
- Memorize the Git detection in the workspace state, so refreshes only
  re-read HEAD instead of probing the repository layout again.

## 0.0.22

- Show the halo for any workspace saved as `.vscode\<name>.code-workspace` in
  its matching root folder: the logo file is now optional, and the halo
  renders its border and name without one.
- Make the saved workspace file location the single activation condition;
  plain opened folders and workspace files saved elsewhere stay inert, and
  logo files matching no workspace name raise a warning instead of silence.
- Assign a vivid random color to a workspace with neither `peacock.color` nor
  `workspaceHalo.color`, remember it in the workspace state, and reuse it
  across restarts so unconfigured windows stay tellable apart.
- Add `workspaceHalo.logoScale` (1 to 100, default 33) to size the logo's
  longer side as a percentage of the window height, replacing the fixed
  one-third rule; the value reaches the native host as `--logo-scale`.

## 0.0.21

- Keep every VS Code halo visible while the cursor moves from the taskbar onto
  its thumbnail flyout in non-Duplicate display modes.
- Limit thumbnail-hover detection to visible, uncloaked Explorer-owned Windows
  11 and classic thumbnail surfaces, excluding Task View and retaining the
  existing Duplicate-mode and topology-transition protections.
- Stamp every VSIX with its Git commit and dirty state, include the same data
  inside the package and native host, and reject provenance mismatches before
  reporting a successful build.
- Add `version.bat` to audit a VSIX against its embedded version, full Git
  SHA-1, native host stamp, local version tag, and SHA-256 digest.
- Retain the taskbar trigger through the Windows 11 miniature band even when
  its composition-only flyout exposes no independently hit-testable window.

## 0.0.20

- Restrict halo display to extension activation, real window overlap, Alt+Tab,
  mouse taskbar hovering, double-Shift, and minimized-window thumbnail
  composition; remove Task View and shell-flyout-only display paths.
- Render the activation halo immediately and dismiss it on a focused click or
  focus gain. Alt+Tab and taskbar-hover triggers outrank focus; focus suppresses
  ambient overlap halos.
- Restore double-Shift as an explicit focused-window trigger and restore the
  DWM composition/replay path that preserves halos in minimized Alt+Tab and
  taskbar thumbnails.
- Ignore every Workspace Halo overlay during occlusion checks, preventing
  relocated VS Code windows from triggering one another indefinitely when a
  multi-monitor desktop is consolidated onto one monitor.
- Detect Windows' Duplicate (clone) display topology and suspend ambient
  overlap halos there, preventing Halo overlays from cycling overlapping VS
  Code windows through the foreground after Win+P.

## 0.0.19

- Start the native host as soon as the extension is ready and bind immediately
  when exactly one stable VS Code window title matches the workspace name.
- Keep the focus-confirmation handshake as the fallback for customized or
  ambiguous window titles.

## 0.0.18

- Use DWM extended-frame bounds for occlusion checks so invisible resize borders
  from maximized windows on adjacent monitors do not count as real overlap.
- Let fully exposed VS Code windows hide their halos immediately after Alt+Tab,
  while preserving halos for windows with genuine visible overlap.

## 0.0.17

- Intercept the first minimize transition, restore it without activation, compose
  and flush the child halo, then replay minimization after a short settling
  interval so DWM captures the already-visible halo.
- Remove direct GDI painting into the VS Code surface, which could leave a halo
  visible after the window was restored and fully exposed.

## 0.0.16

- Composite the halo directly into the tracked VS Code window at minimize
  start, making it part of the DWM snapshot used by minimized Alt+Tab and
  taskbar thumbnails. This replaces reliance on child-overlay composition,
  which Windows 11 omits from minimized thumbnails on affected systems.
- Keep the child overlay for normal visible-window policy and explicit
  double-Shift display.

## 0.0.15

- Keep the child overlay surface composed while its halo is hidden by using
  `DWMWA_CLOAK` instead of `SW_HIDE`. Uncloaking and flushing that retained
  surface lets minimized Alt+Tab and taskbar thumbnails display the halo.

## 0.0.14

- Paint the halo on Windows' minimize-start event, before DWM captures the
  minimized window surface, so Alt+Tab and taskbar miniatures retain it.
  Minimized windows then keep the halo active.
- Remove the focus-loss and preview latch: a fully visible, non-minimized
  window hides its halo as soon as no Alt+Tab, taskbar-preview, or
  double-Shift trigger is active.
- Bind each native host through a two-phase focus handshake with its launching
  VS Code extension window. The host rechecks the proposed foreground HWND at
  confirmation time and rejects stale proposals, preventing rapid window
  switches and session restoration from attaching one workspace's halo to
  another VS Code window.
- Add `install.bat` to force-install the packaged VSIX with the project's
  `%PRGS%\vscodes\current\bin\code.cmd`, plus the `i` project environment
  alias.

## 0.0.13

- Re-arm the latch when the window loses the focus: a window the user just
  left keeps its halo until the next click inside it.
- Keep the pill and the name at least `workspaceHalo.pillMargin` pixels
  (default 50) away from the left and right window edges; the font fitting
  accounts for the pill cap overhang.
- Default the pill opacity to 100 (solid), still configurable.
- Alternate opaque black segments in the border, `workspaceHalo.borderSegment`
  pixels long (default 50); the black runs are painted, never transparent,
  and 0 restores the continuous `borderMotif` rendering.

## 0.0.12

- Tint the pill with the name color: one eighth of the text color mixed
  into its higher-contrast pole, so the pill visibly carries the hue. The
  pure pole stays as the fallback when the tint would drop the contrast
  under the 3:1 WCAG large-text minimum.

## 0.0.11

- Hug the pill to the ink of the name: trim the font's internal leading,
  keep only a sliver below the descent, and shrink the horizontal pad. The
  pill no longer inflates from the text cell height.
- Align the black-or-white crossover on the exact WCAG break-even
  luminance.

## 0.0.10

- Draw a rounded pill behind the workspace name, black or white by the WCAG
  contrast computation against the name color, at a configurable opacity
  (`workspaceHalo.namePill`, `workspaceHalo.pillOpacity`, default 80). The
  color-keyed overlay has no alpha blending, so the opacity is rendered as
  an ordered dither.

## 0.0.9

- Release the latched halo on any keystroke while its window is focused,
  so a keyboard-only return into the window clears the halo without a
  mouse click.

## 0.0.8

- Latch a taskbar-triggered halo: moving from the taskbar up into the
  thumbnail miniatures no longer drops it. The halo stays until the next
  mouse click inside that window.

## 0.0.7

- Show the halo whenever the mouse is over the taskbar: the reliable cue
  that the thumbnail previews may be displayed, independent of how the
  shell renders them. The flyout-window detection stays as a secondary cue.

## 0.0.6

- Fix the shell preview detection: the flyouts live in z-bands that a
  sibling walk from an application window never enters, so the host now
  scans them with `EnumWindows`, recognizes the Windows App SDK taskbar
  classes (`XamlExplorerHostIslandWindow_WASDK`, WinUI popup site bridges),
  and ignores surfaces parked with an empty rectangle.

## 0.0.5

- Show the halo while a shell window-picking surface is displayed: the
  taskbar thumbnail previews (hovering the VS Code taskbar icon), Alt+Tab,
  and Task View. The halo now also shows on the focused window in that case,
  so its miniature is identifiable like the others.

## 0.0.4

- Add the `workspaceHalo.rootSynonyms` workspace setting: extra root folder
  names accepted as the workspace root when no root folder name matches the
  workspace name.

## 0.0.3

- Add the Workspace Halo logo as the extension icon.
- Mark the Workspace Halo workspace with its own logo, so the extension shows
  its halo on its own repository.
- Keep the development `.vscode` directory and scratch files out of the VSIX.

## 0.0.2

- Derive saved workspace identity from the `.code-workspace` filename instead
  of the VS Code display label containing the localized `(Workspace)` suffix.
- Report the native host PID and log path in the Workspace Halo output channel.

## 0.0.1

- Add workspace-logo activation and workspace-scoped configuration.
- Add Alt+Tab, occlusion, and double-Shift overlay behavior on Windows 11.
- Bundle the Go/Win32 native host in a Windows x64 VSIX.
