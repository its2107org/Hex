# Hex for the owner's iPhone

Our own copy of the iPhone app from [Hex](https://github.com/anomalyco/hex) (MIT licence), built for the owner's TestFlight.

- `ios/`, `app/AppIcon.icon` and `tests/fixtures/…` are copied unchanged from the original's `dev` branch. Don't edit them here: the daily update overwrites them.
- `scripts/prepare.sh` swaps in the owner's Apple team and identifiers at build time.
- **2. Daily update** copies the original each morning and, if the iPhone app changed, builds and sends it to TestFlight.
- **3. Build Hex** also runs on the 1st of each month so the TestFlight copy never expires.
- **1. Set up with Apple**: identifiers, certificates, testers.

Source: https://github.com/anomalyco/hex
Our copy builds automatically; see the Actions tab.

## Our fixes
Small scripts in `patches/` that edit the freshly copied original on every build, so the daily update never loses them. Each one finds its place by looking for a line rather than an exact copy, so it keeps working when the original changes nearby. If it can't find its place at all, the build stops rather than ship without the fix.
- 01: the keyboard no longer stays stuck on "Open Hex to download English" after Hex has the speech files.
- 02: the keyboard's dark background matches the iOS panel around it (22, 22, 24).
