# COSMIC 3-finger swipe → Workspace Overview

A small patch for [`cosmic-comp`](https://github.com/pop-os/cosmic-comp) (the Pop!_OS
COSMIC Wayland compositor) that makes a **3-finger upward swipe open the workspace
overview**.

> **3손가락으로 위로 스와이프하면 워크스페이스 오버뷰가 열리도록** cosmic-comp를
> 패치한 작업. 대상 환경: Pop!_OS COSMIC 데스크톱 (Wayland).

- **Patch:** [`three-finger-gesture.patch`](./three-finger-gesture.patch)
- **Base commit:** `22fe419` of [pop-os/cosmic-comp](https://github.com/pop-os/cosmic-comp)
- **License:** GPL-3.0-only (same as cosmic-comp — this is a derivative work)

---

## Why / 동기

COSMIC's default touchpad gestures only map **4-finger** swipes to workspaces
(4-finger up/down = switch workspace); the **3-finger** gesture is unassigned (no
action on this machine). The COSMIC settings GUI does not yet expose remapping the
finger count / action of gestures (upstream: cosmic-epoch#54, #1367, cosmic-comp#315).

An external gesture daemon (fusuma / libinput-gestures + ydotool) is possible but has
more moving parts and needs extra permissions. Since 3-finger is free (no conflict),
this patches the compositor directly instead.

## How it works / 동작 원리

- Gestures are handled by the compositor (`cosmic-comp`) on top of Smithay. The swipe
  handler lives in `src/input/mod.rs` (`InputEvent::GestureSwipe{Begin,Update,End}`).
- `GestureSwipeBegin` already enters the custom-gesture path when `event.fingers() >= 3`
  and the overview is **closed**, so 3-finger swipes were already arriving — only the
  action mapping was `None` (unimplemented).
- The workspace overview is **not** drawn by cosmic-comp itself. A separate process,
  **`cosmic-workspaces`**, renders it as a `cosmic-workspace-overview` layer-shell
  surface. cosmic-comp toggles it by **spawning the command** configured for the
  `System::WorkspaceOverview` system action (same path as the panel "Workspaces" button
  / keyboard shortcut).
- So the patch wires **3-finger up swipe → run the existing `System::WorkspaceOverview`
  command**. If you change that command, the gesture follows automatically.
- The action fires once on `first_update`. Workspace-switch delta animation and the
  `GestureSwipeEnd` finalize branches safely ignore the new variant via `_ => {}`.

## Changed files / 변경 파일 (3)

| File | Change |
|---|---|
| `src/input/gestures/mod.rs` | Add `OpenWorkspaceOverview` to `enum SwipeAction` |
| `src/input/mod.rs` | Finger-count match: `3 => None` → `3 =>` (up direction) `OpenWorkspaceOverview` |
| `src/input/actions.rs` | Import `System`; in `handle_swipe_action`, spawn the command set for `System::WorkspaceOverview` |

See [`three-finger-gesture.patch`](./three-finger-gesture.patch) for the full diff.

## Build & install / 빌드·설치

Build dependencies (one-time, needs sudo):

```bash
sudo apt-get install -y cargo rustc libinput-dev libudev-dev libgbm-dev \
  libseat-dev libxkbcommon-dev libwayland-dev libpixman-1-dev \
  libdisplay-info-dev pkg-config
```

Clone cosmic-comp, apply the patch, build:

```bash
git clone --depth 1 https://github.com/pop-os/cosmic-comp.git
cd cosmic-comp
git apply /path/to/three-finger-gesture.patch
cargo build --release          # ~10 min first time; result: target/release/cosmic-comp (~31M)
```

Install (needs sudo — back up the original first):

```bash
sudo cp -a /usr/bin/cosmic-comp /usr/bin/cosmic-comp.bak
sudo install -Dm0755 target/release/cosmic-comp /usr/bin/cosmic-comp
```

Apply: **log out → log back in** (restarts the compositor). Then swipe up with 3 fingers.

## Recovery / 복구 (if the screen won't come up)

Switch to a TTY with `Ctrl+Alt+F3`, then:

```bash
sudo cp -a /usr/bin/cosmic-comp.bak /usr/bin/cosmic-comp
```

and log back in.

## Caveats / 주의

- Replacing the whole compositor binary: a broken build can stop COSMIC from starting.
  **Always keep the `.bak` backup.**
- **A system package update will overwrite `/usr/bin/cosmic-comp` with the stock build** —
  rebuild & reinstall after updates (this also acts as a safety net).
- **Open-only** for now. Closing via swipe (e.g. 3-finger down) is not implemented; close
  the overview with Esc or its own action.

## Ideas / 향후

- Make the 3-finger action a cosmic-comp config value instead of hard-coded → could be
  submitted upstream (cosmic-epoch#54 style).
- Add a close gesture (3-finger down = close overview).
