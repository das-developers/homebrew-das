# das-developers Homebrew tap

Homebrew formulae for the das family of space physics data tools.

## Install

```sh
brew tap das-developers/das
brew install das2c
```

`brew tap` adds this repository to Homebrew's list of package sources.  It
only has to be run once per machine, and not again to get new versions:
`brew update` refreshes the tap along with Homebrew's own formulae, and
`brew upgrade das2c` installs the newer version.

The two steps can also be done in one, `brew install das-developers/das/das2c`
adds the tap if it isn't there yet.

Or, in a `brew bundle` `Brewfile`:

```ruby
tap "das-developers/das"
brew "das2c"
```

## Formulae

| Formula | Contents |
|---------|----------|
| `das2c` | das2/das3 stream utilities, plus the static `libdas3.a` and headers for building against das2C |

Bottles are built for Apple Silicon Macs running macOS 15 (Sequoia) or later,
and for x86_64 Linux.  Intel Macs, older macOS versions and ARM Linux aren't
supported at present; `brew install` stops with a message on those rather
than building from source.

The `das2c` programs include [CDF](https://cdf.gsfc.nasa.gov/) and
[CSPICE](https://naif.jpl.nasa.gov/naif/toolkit.html), linked in statically.
Their libraries are not installed.

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).
