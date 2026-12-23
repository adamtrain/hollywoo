# HOLLYWOO

> [!CAUTION]
> ## ⚠️ Flashing lights
>
> **Hollywoo flashes and blinks constantly, with fast motion across the whole window.
> Please don't run it if you have photosensitive epilepsy or are sensitive to
> flashing lights.** Check with anyone who can see your screen, too.

**Look extremely busy hacking the mainframe.**

You know the scene. Someone in a dark room types for four seconds, says "I'm
in", and every screen in the building turns green. Hollywoo is that, in your
terminal, forever.

It fills the window with panels of real command output and complete nonsense,
adds a synth soundtrack, and occasionally asks if you're sure.

Inspired by [hollywood](https://github.com/dustinkirkland/hollywood), Dustin
Kirkland's original and much-loved busy terminal. That one walked so this one could
trip over the power cable. Hollywoo is a new take written from scratch, and shares no
code with it.

## Get in

```bash
git clone https://github.com/adamtrain/hollywoo.git
cd hollywoo
./hollywoo
```

That's the whole installation. It's one Python file with no dependencies. You
need Python 3.8+, macOS or Linux, and a UTF-8, 256-colour terminal. A big window
and a straight face both help.

If it won't start, it may need permission first, like all good hackers:

```bash
chmod +x hollywoo
```

## The controls

| Key | What it does |
| --- | --- |
| `h` | Hack something. You will be asked to confirm. Think about what you're doing |
| space | Shuffle the panels, as if you'd noticed something |
| `m` | Next track, and eventually silence |
| up, down | Music volume |
| `s` | Sound effects on or off |
| `q`, Esc, Ctrl-C | Leave before they trace you |

## What's on the screens

Radar. A spinning globe. A password being cracked one letter at a time. A reactor
that is probably fine. A neural net. A self-destruct countdown that always stops
with less than a second to go, because that's how those work.

There's also a mine where somebody reads out possible Names of God for two cents
each, and notifications you'll wish you hadn't read.

## Set pieces

Press `h`, choose Yes, and hold on. There are eight, picked at random, and none
repeats until you've seen them all.

- **Hack time.** It goes about as well as you'd expect.
- **Hijack a satellite.** Enhance. Enhance. Enhance.
- **Hack the planet.** Then turn it off and on again.
- **Go too deep.** The mainframe has layers. So does the ice.
- **Upload a virus.** It has a sense of humour.
- **Two hackers, one keyboard.** Twice the hands, twice the speed. This is science.
- **Delegate.** Ask one AI agent to fix one typo. What could it possibly need?
- **Deliver a pizza.** Hackers have day jobs too. Yours is with the mob.

Hack time at least once, and theoretical physics becomes available. It isn't
right, but it is available.

## The soundtrack

Six original tracks, generated from scratch by the script. There are no audio files
in here, just maths with an attitude.

- **Overclocked**: one enormous digital guitar, and then somebody finds the drums
- **Hack Time**: soaring synthwave
- **Heavy Machinery**: low, distorted, and in need of a safety inspection
- **Midnight Upload**: it's at 99% and the guards are coming back
- **Zero Day**: acid techno at 150 BPM
- **Kernel Panic**: drum and bass at 174 BPM

A track loops until you press `m`. Panels make noises too, politely, one at a time:
the one with the thick bright border has the floor.

The first run spends a few seconds composing everything into `~/.cache/hollywoo`.
You can delete that folder whenever you like and it will be made again. Sound plays
through `afplay` on macOS, or `pw-play`, `paplay`, `aplay` or `ffplay` on Linux.

## Options for the discerning hacker

| Option | What it does |
| --- | --- |
| `-g` | Everything in green, like it's 1983 |
| `-p N` | Number of panels |
| `-d SEC` | Time between full rearrangements (default 45) |
| `-s X` | Speed multiplier |
| `-t SEC` | Quit by itself, for a dramatic exit |
| `--fps FPS` | Frames per second (default 24) |
| `--no-music` | Start without music |
| `--no-effects` | Start without sound effects |
| `-m` | Start silent, for open-plan offices |

## Is it actually hacking anything?

No. But **some panels are real**. They run ordinary read-only commands such as `ps`,
`top`, `netstat` and `find`, so your process names and network connections can show
up on screen. Remember that before you share your screen or film yourself
looking cool.

The RSA keys are real too, for about a second. They're never saved.

## Add your own nonsense

- **A real command:** add a line to `command_catalogue()`.
- **A fake panel:** subclass `Panel`, implement `draw(view)`, and add it to `FAKES`.
- **A set piece:** subclass `SetPiece` and add it to `PIECES`.
- **A noise:** set `bed` to a name from `BEDS`, or call `say()` with one from `SAYS`.

## Credits

- [hollywood](https://github.com/dustinkirkland/hollywood), for the whole idea.
- The Name mine is a fond nod to [Unsong](https://unsongbook.com/), Scott Alexander's
  web serial.
- The pizza run is a nod to the opening of Neal Stephenson's *Snow Crash*.
- Built with [Claude Code](https://claude.com/claude-code), which would like to
  stress that it was only asked to fix a typo.

## License

[CC0 1.0](LICENSE): public domain, as far as the law allows. Copy it, change it, sell it,
put it on the big screen behind the villain. You don't have to ask or give credit.
