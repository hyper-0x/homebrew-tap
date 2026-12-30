# Hyper-0x ADE Homebrew tap

    brew install hyper-0x/tap/hyper-0x-ade
    h0x-ade

Use the full name, `hyper-0x/tap/hyper-0x-ade`.

For macOS on Apple silicon and for Linux (x86_64 and aarch64).

## Signing on macOS

The macOS app is ad-hoc signed. It is **not notarized by Apple** and carries no
Apple developer certificate. Homebrew checks the download's SHA-256.

This is a formula and not a cask on purpose. Homebrew marks cask downloads as
quarantined, and macOS blocks a quarantined app that is not notarized. A
formula's download is not marked. Nothing here changes Gatekeeper's settings or
removes quarantine flags.

The app is kept in Homebrew's folder. To have it in your Applications folder:

    ln -s "$(brew --prefix hyper-0x-ade)/libexec/HyperOx.app" ~/Applications/HyperOx.app

## Updates and removal

On Linux, update with `brew upgrade`; the app does not update itself. On macOS
the app can update itself, and Homebrew then still shows the older version
until the next `brew upgrade`.

`brew uninstall hyper-0x-ade` leaves h0x-core, settings and sessions in place.
