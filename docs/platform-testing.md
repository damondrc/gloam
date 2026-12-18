# Platform checklist

What gets run by hand before a release, and the reason the support table in the
README is allowed to say anything at all.

Gloam's automated tests cover the places where being wrong would be invisible —
the plan, the timer engine, preference validation, the keyboard, the hit-test
arithmetic, whether a remembered position is still on a screen. What they
cannot cover is the window itself: always-on-top, click-through, resizing,
trays, and the different opinions Windows and GTK hold about all four. Those
need a desktop, and a person.

This list is that person's job. It is deliberately not automated: driving a
frameless always-on-top window through WebDriver would be slow, fragile, and
would prove less than fifteen minutes of using it.

## How to record a result

| Mark | Means |
| --- | --- |
| **OK** | Works as described. |
| **CAVEAT** | Works, with something worth writing down. Add a note below. |
| **NO** | Does not work on this platform. Add a note below. |
| **—** | Not tested. No machine, no session, no hardware. |
| **n/a** | Does not exist on this platform. A `.deb` has no meaning on Windows. |

**"—" is a real answer.** A row nobody ran is not a row that passed, and the
README says "supported" only where this file says OK. It is worth keeping
apart from **n/a**, which is not a gap in the testing but a question the
platform never asks.

Run it on a **release build** (`npm run app:build`, then install the artifact),
not on `npm run app`. Development builds differ in ways that matter here: the
flock and the shooting star are scheduled far more often, and the console
window behaves differently on Windows.

---

## Results

Version: **1.2.0** — Date: **2026-12-18**, on the installers CI built for the
release pull request. Rows not new or rewritten since then keep the marks they
earned against **1.0.0-rc.1** on 2026-09-14.

Windows: **Windows 11** — Linux: **Linux Mint 22, Cinnamon, X11** for 1.0.0;
for 1.2.0, only D9 was run on Linux.

Wayland was not tested: no session available. Every claim this project makes
about it is inference, and the README says so.

### A · Startup and position

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| A1 | Opens at the position it was last left, with no visible jump from the default corner | OK | OK |
| A2 | The position survives Quit and relaunch, not just hide and show | OK | OK |
| A3 | Moved to the second monitor, closed, reopened — comes back on the second monitor | OK | OK |
| A4 | With that monitor disconnected, it opens **visibly** in the default corner instead of vanishing | OK | OK |
| A5 | Dragged until almost entirely off-screen, then reopened — the position is discarded and it opens in the corner | OK | OK |
| A6 | Launching Gloam a second time surfaces the running copy rather than starting another | OK | OK |
| A7 | On a first run — no stored preferences — it opens in the **bottom right**, inside the usable area and clear of the taskbar or dock | OK | OK |
| A8 | On that first run it opens at **150%**, not 100% | OK | OK |
| A9 | The tour appears on that first run, unfolded below the widget and entirely on screen | OK | OK |
| A10 | Its four steps move forward and back, and `Skip` ends it | OK | OK |
| A11 | Locking, folding to compact or closing the panel **suspends** the tour and returns to the same step; only `Skip` and the last arrow end it | OK | OK |
| A12 | It does not appear on the next launch, and **Settings → Keys → Show the tour again** brings it back | OK | — |

**A7 to A12 are the exception to the release-build rule at the top**, and it is
worth saying why rather than leaving it to be worked out. A first run means no
stored preferences, and the only way to arrange one on an installed build is to
find and delete the WebView's data directory — a path that differs by platform
and that nobody has written down here, so it would be a step invented on the
spot each time. On a development build it is one line in the console:

```js
localStorage.removeItem("gloam.prefs.v1"); location.reload()
```

Nothing in these six rows behaves differently between the two builds. Where it
opens, how big it opens and what the tour does are all frontend logic with no
platform-specific path behind them — unlike the flock and the shooting star,
which are the reason that rule exists. Check the key is actually gone before
reading A7.

### B · Always on top

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| B1 | Stays above a maximised ordinary window | OK | OK |
| B2 | Stays above a fullscreen video or presentation | OK | OK |
| B3 | Still on top after being hidden and shown again from the tray | OK | OK |

### C · Lock mode

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| C1 | The padlock dims the widget and a click on it lands on the window underneath | OK | OK |
| C2 | While locked, moving the cursor onto the padlock and **clicking** it unlocks the widget. Hovering alone does not unlock anything — it only lets the click reach the padlock instead of passing through | OK | OK |
| C3 | `Ctrl+Alt+G` locks and unlocks while another application has the focus | OK | OK |
| C4 | C2 still works at 80% scale | OK | OK |
| C5 | C2 still works at 180% scale | OK | OK |
| C6 | C2 still works with the widget on the second monitor | OK | OK |
| C7 | The hint naming `Ctrl+Alt+G` appears each time it locks | OK | OK |

### D · Scale, layout and the panel

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| D1 | The grip resizes from 80% to 180% without the edges shimmering | OK | CAVEAT |
| D2 | Text stays crisp at every scale — no blurring, no half pixels | OK | OK |
| D3 | Double-click folds to compact and back | OK | OK |
| D4 | The panel opens and closes, and the window grows and shrinks with it | OK | OK |
| D5 | No resize border or resize cursor appears around the widget | OK | OK |
| D6 | The bottom corners stay rounded with the panel open and closed | OK | OK |
| D7 | Locking with the panel open closes the panel, leaving only the dimmed backdrop | OK | OK |
| D8 | Cycle and Music fit the panel without clipping at the bottom, in English and in Spanish — at 80% and at 180%. A Settings page that runs longer scrolls with the wheel, and its bottom edge fades while there is more below | OK | — |
| D9 | Each of the three horizons draws: Water, Skyline, Ridge. On Skyline and Ridge the two far planes are there and filled — neither missing nor black — and paler at the foot than at the top | OK | OK |
| D10 | The choice survives a restart, and the same city or range comes back while the window stays open | OK | OK |
| D11 | Compact keeps whichever horizon was picked, as a low profile rather than dropping it | OK | OK |
| D12 | Nothing beside or below the widget catches clicks — at 80%, at 180%, in compact, and again after locking and unlocking. See below | OK | — |
| D13 | Clouds at dusk have soft edges, with no vertical seams down the sides of a bank | OK | — |
| D14 | On water, the sun leaves a soft reflection as it comes down and none once it is under; the moon's, at the start of a break, is plainly fainter | OK | — |
| D15 | At rest, the processor cost is recorded. Not a pass or a fail — a number, so the next version has something to be compared with. See below | — | — |

**D8 is the one to look at first.** The panel is one height for every tab,
sized to the tallest, and that height is a constant somebody has to keep in
step by eye. A tab that grew a row is how it goes wrong, and it goes wrong at
the bottom edge where nothing else draws.

### E · The tray, and launching into it

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| E1 | A tray icon appears at startup | OK | OK |
| E2 | The close button hides the widget, and the run carries on | OK | OK |
| E3 | Left-clicking the icon toggles the widget away and back | OK | NO |
| E4 | The menu's first entry toggles, and says which way it will go | OK | OK |
| E5 | `Reset position` recovers a widget dragged off-screen, into the bottom-right corner | OK | OK |
| E6 | `Reset position` works while the widget is locked | OK | OK |
| E7 | `Quit` really ends the process — check Task Manager or `ps aux \| grep gloam` | OK | OK |
| E8 | `Reset position` lands in the same spot a fresh install does, and clear of the taskbar | OK | OK |
| E9 | `Reset position` on a compact widget puts it in the corner too, not where an unfolded one would go | OK | OK |
| E10 | Turning **Launch at login** on creates the startup entry, and it carries `--hidden` | OK | OK |
| E11 | Turning it off removes the entry again | OK | OK |
| E12 | After a real log out and back in, Gloam is running and **in the tray**, not on screen | OK | OK |
| E13 | The switch shows the truth after the entry is removed from outside the app and Gloam is restarted | OK | OK |

**E10 and E11, where to look.** On Windows,
`reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v Gloam`. On
Linux, `ls ~/.config/autostart/`. The entry should name the installed binary —
if it names something under `target/debug`, this was run on a development
build and E12 will not mean anything.

**E12 needs a real log out.** Launching the binary by hand with `--hidden`
proves the flag is read; it does not prove the session manager runs the entry,
which is the part that has never been watched.

### F · The timer under interruption

Use Focus 1, Break 1, Sessions 2 from the panel to keep these short. Every row
here has two halves — **when it sounded** and **what state it is in** — and
they have to be answered separately. Watching the clock with the volume up is
the row; opening the widget afterwards is not.

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| F1 | A full run completes with exactly one sound per transition | OK | OK |
| F2 | Hidden to the tray across a boundary: the sound arrives **at the boundary**, while it is still hidden — not on the way back, and not at all late | OK | OK |
| F3 | And on returning: the state is right and there was no burst | OK | OK |
| F4 | Minimised rather than hidden, for longer than a segment: both halves again | OK | OK |
| F5 | Machine suspended mid-run — lid closed or sleep — correct state on waking, and **one** sound for where it arrived rather than one per boundary it slept through | OK | CAVEAT |
| F6 | The end-of-run sound arrives on time with the widget hidden, the same as a transition | OK | OK |
| F7 | Session locked mid-run: correct state on unlocking | OK | OK |

**Why F2 was split.** It used to read *"correct state on return, one sound, not
a burst"*, and it was marked OK on both platforms for two releases. Every word
of it can be true while the widget spends twenty minutes in the tray in
complete silence: it asks what the widget looks like when you come back and how
many sounds there were, and never asks *when*. A row that can pass without the
behaviour working is worse than no row, because it also stops anyone looking.

The behaviour turned out to be correct — the sounds do arrive on time, hidden,
minimised and with the lid shut. That is the reason to fix the row rather than
the reason not to: it passed for the wrong reason, and the next thing it was
asked about might not have.

### G · Multiple monitors and DPI

Set one display to 100% and the other to 150% for these.

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| G1 | Dragged from one monitor to the other, the widget redraws at the right size | OK | OK |
| G2 | The padlock hotspot is still correct after that move | OK | OK |
| G3 | Changing a display's scaling with Gloam open leaves it usable | OK | OK |
| G4 | Unplugging a monitor with Gloam on it leaves it recoverable — by hand or via `Reset position` | OK | OK |

### H · Packaging

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| H1 | The installer runs, and the app starts afterwards | OK | OK |
| H2 | The SmartScreen warning appears, and says what the README says it will | OK | n/a |
| H3 | The published checksum matches the file that was downloaded | OK | OK |
| H4 | Uninstalling removes it | OK | OK |
| H5 | The `.deb` installs, and the desktop entry launches it | n/a | OK |
| H6 | A shortcut on the desktop shows the app's own icon, not a placeholder | n/a | OK |
| H7 | The binary needs no glibc newer than 2.35 — see below | n/a | OK |

**H7, without a virtual machine.** The Linux packages are built in an Ubuntu
22.04 container so that they reach back to Ubuntu 22.04, Debian 12 and Mint 21.
Proving that normally means installing one of those. It can also be read
straight off the binary:

```bash
objdump -T "$(which gloam)" | grep -o 'GLIBC_[0-9.]*' | sort -Vu | tail -3
```

Every symbol the binary imports carries the glibc version that introduced it,
and the highest one is the oldest system it can start on. **2.35 or below
passes.** Anything higher means the build escaped its container and the claim
in the README is wrong.

Measured again on 1.0.0: `GLIBC_2.32`, `GLIBC_2.33`, `GLIBC_2.34`. The binary
asks for nothing newer than **2.34**, which is a year older than the container
it was built in and comfortably inside the claim — unchanged since 0.6.0.

Which means glibc is not what decides the floor. The `.deb` also depends on
`libwebkit2gtk-4.1`, and that package first appears in Ubuntu 22.04 and Debian
12 — so those remain the oldest supported releases, for a different reason than
the one this check was written to test. Worth knowing before anyone tries to
widen the range by building somewhere older still.

**D9 was passed for 1.0.0 and is blank again on purpose.** The far planes of
the city and the range used to be flat colours from the stylesheet. Since 1.2
each is filled by a gradient named in a `fill` attribute, whose two stops take
their colours from custom properties — and if an engine fails to resolve
either half of that, the plane is not the wrong colour, it is not drawn. It
was checked in Chromium while it was being built. WebKitGTK is the one that
has to be watched doing it, so the Linux column of this row is the one that
matters: a city with only its nearest row of houses, or a range with only its
nearest hill, is a NO.

**D12, tested by clicking rather than looking.** The band this row exists for
is invisible by nature, and on Linux it is still there — GTK will not make the
window shorter than 200 pixels — so measuring the window proves nothing. What
has to hold is that the band is inert. Put something clickable just below the
widget's bottom edge, a link or a folder icon, and click it: it has to respond.
Then lock and unlock the widget and click it again, because unlocking is the
moment the window's input region is reset and has to be cut back down.

**D15, the cost of sitting there.** Gloam is meant to stay open all day, often
on a laptop, so what it costs while nobody is touching it matters more than
what it costs while somebody is. On the installed build, with no inspector
open, let a focus run go, keep the pointer off the widget, and wait a minute.
Then sample for thirty seconds:

```bash
top -b -d 1 -n 31 | awk '/^top -/ {i++} i > 1 && tolower($0) ~ /gloam|webkit/ {s += $9} END {printf "%.1f%% of one core, averaged\n", s / (i - 1)}'
```

On Linux the widget is several processes — `gloam`, and the `WebKitWebProcess`
that draws it among others — and the line adds every one of them, sample by
sample. The first sample is dropped, because `top` measures it from when each
process started rather than over the last second. On Windows, Task Manager's Details tab shows
`gloam.exe` and the `msedgewebview2.exe` entries under it; add those. Write the
number in the row as it came out.

### I · Music

Appended rather than slotted in after F, where it belongs by subject. The
letters are positional, and renaming two sections would rewrite a table of
results somebody actually observed — which is a worse trade than a list that
grew in the order the features did.

This section carries more weight than its length suggests. Everything else here
is drawn by the WebView, which behaves the same on both machines because it is
the same engine. Playback is not: it is Rust talking to WASAPI on one side and
to ALSA, PulseAudio or PipeWire on the other, depending on what the machine
happens to run. Audio on Linux is also the exact ground that made the AppImage
ship silent, so a pass here is worth more than a pass anywhere else in this
document.

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| I1 | The folder picker opens, and the folder chosen appears in the panel with the right number of tracks | OK | — |
| I2 | FLAC plays. So does anything else in the folder | OK | — |
| I3 | Previous, play/pause and next all do what they say, and the name on the face follows | OK | — |
| I4 | A track ending on its own moves to the next one, with no gap worth noticing | OK | — |
| I5 | The music volume moves the music and nothing else; the widget's own volume moves the widget and nothing else | OK | — |
| I6 | The folder survives a restart, and **nothing plays until asked** | OK | — |
| I7 | A folder that has been renamed or unplugged since says so, rather than pretending | OK | — |
| I8 | A phase boundary ducks the music and lets it back up, with no step audible in either fade | OK | — |
| I9 | Pressing buttons during a phrase does not make the music bounce | OK | — |
| I10 | Plugging in headphones mid-track moves the music within a couple of seconds, near where it was — **and stops the old device** | OK | — |
| I11 | Unplugging them again comes back the same way | OK | — |
| I12 | Changing device while paused does not start the music | OK | — |
| I13 | Quitting Gloam stops the audio, with no process left holding the device | OK | — |
| I14 | Shuffle plays every track once before any repeats, and turning it off carries on in folder order from the current track | OK | — |
| I15 | With crossfade on, a track ending by itself blends into the next with no dip in the middle; next and previous still cut straight away | OK | — |
| I16 | Both switches survive a restart | OK | — |

**I10 on Linux** is the row most likely to behave differently. PulseAudio and
PipeWire both move streams between devices on their own, which may mean the
music follows before Gloam has noticed anything — a pass either way, as long as
it ends up in the headphones and leaves the speakers. What would be a failure
is hearing it in both.

**I2 on Linux** is the AppImage's ghost. FLAC decodes inside the binary now, so
a machine with no gstreamer plugin for it should be no different from one with;
if FLAC is silent here and plays elsewhere, that assumption is wrong and the
whole shape of the feature needs revisiting.

### J · Language

Gloam asks the WebView which languages the system prefers, and the WebView
does not get the answer the same way on both platforms. On Windows it is the
display language set in Settings. On Linux, WebKitGTK reads it from the
environment — `LANGUAGE`, `LC_ALL`, `LC_MESSAGES` or `LANG` — which is what
a desktop sets from its region settings and what a terminal can override
for one launch: `LANG=es_MX.UTF-8 gloam`. The automated tests cover what
Gloam does with the list. J1–J4 cover whether the list arrives at all,
and J5–J7 what happens once somebody chooses for themselves.

| # | Check | Win 11 | Linux |
| --- | --- | --- | --- |
| J1 | With the system in Spanish (any region), the **first frame** is in Spanish — the tour, the tooltips, the panel — with no English shown first | OK | — |
| J2 | With the system in any other language, it opens in English | OK | — |
| J3 | The tray menu is in the same language as the widget the first time it is opened | OK | — |
| J4 | FOCUS, BREAK and DONE stay as they are in Spanish, and with music loaded the label does not run under the transport controls on hover | OK | — |
| J5 | Choosing a language in **Settings → Language** changes every word at once — the panel, the tooltips and the tray menu — without a restart | OK | — |
| J6 | A language chosen by hand survives Quit and relaunch, and is the **first frame** shown, even with the system in the other language | OK | — |
| J7 | Back on **System**, it follows the system again, and the line under it names the language the system is in | OK | — |

### Notes

**D1 · Linux** — resizing with the grip is noticeably less smooth than on
Windows. Expected, and already explained in the README: the compositor resizes
the surface on a different beat from the WebView's repaint, and no amount of
CSS reaches underneath that. Not a defect to fix.

**E3 · Linux** — clicking the icon, with either button, only opens the menu.
Not fixable: the AppIndicator protocol that Linux trays speak has no notion of
a click on an icon. E4 exists because of it — the menu had to learn to do both
directions, since on Linux it is the only interaction a tray has.

**F5 · Linux** — a run left going on an unattended laptop announced its end at
a moment nobody expected, with the lid shut. Everything about that is
consistent with the engine working: the end-of-run sound cannot fire unless a
run is in progress, and the countdown is held against an absolute deadline
rather than accumulated ticks, so a run that spans a suspend completes at the
instant the machine comes back rather than drifting by however long it slept.
That is the row passing, and it is also what it sounds like from across a
room. It is marked CAVEAT rather than OK because nobody has yet watched it
happen while knowing a run was going, which is the difference between an
explanation and an observation. On the list, with what would settle it.

**Dragging feels sticky on Linux** — not a row, and not Gloam. The window
resists screen edges and other windows' edges because Muffin does that to every
window. The screen-edge half is configurable; the window-to-window half has not
been since Cinnamon 5.4.

**For 1.2.0, Linux was run only where it had to be.** D9 is the row this
version could not ship without, since a gradient WebKitGTK fails to resolve
leaves a far plane undrawn rather than miscoloured, and it was watched there.
Every other row new to 1.2.0 was run on Windows; their Linux column is "—",
which the README's support table reflects. D15 is a number nobody has taken
yet.

**For 1.0.0, nothing was left unrun.** Every one of the sixty-four rows was checked on
every platform it exists on, for 1.0.0 — including the twenty-one that were
new or rewritten, and the three whose old marks were withdrawn because they had
been earned by a different question. The four `n/a` are questions Windows does
not ask about a `.deb`, and the Wayland column is absent rather than empty:
there is no session to run it on, which `docs/platforms.md` says in the only
place a reader would look.

**What the first run found, and what became of it** — the widget not returning
where it was put away, the settings panel staying opaque over a locked widget,
a tray click that only ever showed, a desktop shortcut with no icon, and an
AppImage that first played nothing and then would not start. All fixed except
the last, which was withdrawn: two rounds on the least used package, at a
problem belonging to somebody else's packaging.

---

## When it is run

Before tagging any release that changed how the window behaves, and before
1.0.0 whatever changed. Sections A, B, C, E and G are the ones that go stale.
D used to be one of the quiet ones and has stopped being: the panel's height is
a constant kept in step by eye, and it has moved twice.

A note on writing rows, earned the hard way by F2. **A row has to be able to
fail.** State the moment, not only the outcome — "the sound arrives at the
boundary" rather than "the state is correct afterwards" — because the second
one is satisfied by a widget that does nothing at all until you look at it.
When a row covers two questions, split it, or the easy half will answer for
both.

A release that only touches documentation, the backdrop or the sound does not
need this. Opening it, dragging it, locking it and closing it is enough.
