# tvhp

A [Tvheadend](https://tvheadend.org/) client for jailbroken PS4 and PS5 consoles.
Most of the code was written with Claude.ai.

![tvhp](screenshot.jpg)

## Prerequisites
- A jailbroken PS4 or PS5 that can install and launch fake packages (`.pkg`)
- A Tvheadend server (4.2 or newer) with an HTSP user (default port 9982)

## Install
Grab the `.pkg` from the [releases page](../../releases) and install it with
your package installer.

## Building
For the consoles, you'll need the [LibreSCE SDK](https://github.com/libre-sce-dev/sdk)
with the libraries from [packages-sdk](https://github.com/LibreSCE/packages-sdk#installing).
Then, for the PS4, just run:
```sh
/opt/libre-sce-sdk/bin/orbis-cmake -S . -B build-ps4
make -C build-ps4
```

For the PS5:
```sh
/opt/libre-sce-sdk/bin/prospero-cmake -S . -B build-ps5
make -C build-ps5
```

On a GNU/Linux system, you'll need SDL2, SDL2_image, RmlUi 6.2, libmpv and libavformat.
Then, just run:
```sh
cmake -S . -B build-pc
make -C build-pc
```

## Troubleshooting
If a button on your TV's remote does nothing, turn on **Show input** in the
Options menu (or set `TVHP_INPUT_LOG=1`): every key and button is then shown
as it arrives, and written to the log, including the ones tvhp ignores.

## Known limitations
- No series or manual (time-based) recordings
- No teletext subtitles
- No transcoding profile selection
- `picon://` logos aren't supported; set a picon path in Tvheadend instead
- Switching audio track on live TV can cause a few seconds of silence

## License
GPL-3.0-or-later, see [LICENSE](LICENSE).
