# hollywoo

Makes your terminal look like a hacker's in a bad movie. It takes over the
window, splits it into panels, and fills them with real command output and
total nonsense. Inspired by the original
[hollywood](https://github.com/dustinkirkland/hollywood); shares no code with it.

```bash
./hollywoo
```

It needs Python 3.8+ and a UTF-8, 256-colour terminal. There is nothing to
install, not even tmux. To run it from anywhere, link it into a directory on
your `PATH`.

| Key | Does |
| --- | --- |
| `q`, Esc, Ctrl-C | quit |
| space | shuffle the panels |
| `h` | hack something (asks first: arrows to choose, Enter to confirm, Esc to back out) |
| `m` | next track, then music off |
| up, down | music volume (starts at 50%) |
| `s` | sound effects on or off |

| Option | Does |
| --- | --- |
| `-p N` | number of panels (default: depends on window size) |
| `-d SEC` | time between full rearrangements (default 45) |
| `-s X` | speed multiplier |
| `-t SEC` | quit by itself after this long |
| `-g` | everything in green |
| `--no-music` | start with the music off |
| `--no-effects` | start with the sound effects off |
| `-m` | start with both off |

## Set pieces

Press `h`, choose Yes, and hold on. You get one of the big full-screen set pieces,
picked at random. None repeats until you have seen them all; then they are
shuffled and start over. Backing out keeps the same one waiting.

The Name mine panel and the set piece about saying a Name are a nod to
[Unsong](https://unsongbook.com/), Scott Alexander's web serial.

Once you have hacked time, the theoretical physics panel can appear, and other
famous equations start going wrong in their own ways. Each breakthrough takes
longer than the last.

## Sound

There are six original tracks. It opens with Overclocked and loops it until you
press `m`; the bottom bar shows which one is playing. The script generates them itself, so there is nothing to license.

- **Overclocked**: one enormous digital guitar, and then the drums
- **Hack Time**: soaring synthwave
- **Heavy Machinery**: fast, industrial, distorted and low
- **Midnight Upload**: dark and driving
- **Zero Day**: pounding acid techno at 150 BPM
- **Kernel Panic**: frantic drum and bass at 174 BPM

The first run takes a few seconds to render them into
`~/.cache/hollywoo`. The original hollywood once used the Mission: Impossible
theme, which is under copyright, so it isn't used here.

Every panel has sounds that follow its motion: the radar pings as the sweep hits
a target, the root shell bleeps as it types. Only one panel is heard at a time,
for five to eight seconds, and it gets a thick bright border and a little level
meter in its title.

Playback uses `afplay` on macOS, or `pw-play`, `paplay`, `aplay` or `ffplay` on
Linux. With none of those there is no music, and sound effects fall back to
the terminal bell.

## Good to know

- **It flashes a lot.** The big blinking parts blink twice a second, but fast
  motion is constant. Avoid it if you are sensitive to flashing.
- **Some panels are real.** They run read-only commands such as `ps`, `top`,
  `netstat`, `find` and `otool`, so your process names and network connections
  can appear on screen. Keep that in mind when sharing your screen.
- The generated RSA keys are throwaways and are never saved.

## Adding panels

For a real command, add a line to `command_catalogue()`. For a fake one,
subclass `Panel`, implement `draw(view)`, and add it to `FAKES`. For a set piece,
subclass `SetPiece` and add it to `PIECES`.
To give it sound, set `bed` to a name from `BEDS`, or call `say()` or `voice()`
with a name from `SAYS` when something moves.
