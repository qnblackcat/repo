# AirPodsMismatchCaseBattery

Shows the **AirPods Pro 2 charging case battery** (even with the lid closed) for a set whose earbuds and case do not match, so iOS reports **"Mismatch"** or **"Setup Incomplete"** and hides the case percentage.

- The "AirPods Case" entry appears in the **Battery widget**, with the lid open or closed, and follows charging state changes within a second or so.
- The **Settings > Bluetooth > AirPods** page shows the case battery again while an earbud is out of the case.
- Works for sets where one earbud was replaced, or the case and earbuds were bought separately. A genuine matched set does not need it.

## Why this tweak exists

**Symptom:** after you buy used AirPods from someone else, or pair the case with a different single earbud, you may get an **"AirPods Mismatch"** or **"AirPods Setup Incomplete"** error when pairing with your iPhone. From then on the AirPods stop reporting their battery to the iPhone, and the case percentage no longer shows in the widget or in Settings.

**What is going on:** the case constantly broadcasts its own battery level over Bluetooth, locked with a key that only the original set of earbuds and case share. The iPhone unlocks it with that key, which is why a genuine set shows the case percentage even with the lid closed.

With a mismatched set the iPhone still has the key and still receives the broadcast, but cannot tell that the broadcast comes from your case (the case changes its Bluetooth address every ~15-20 minutes), so it throws the data away.

**What the tweak does:** it tells the iPhone which case the broadcast belongs to. The iPhone then unlocks and shows the percentage as it normally would. The percentage always comes from the case's own broadcast; the tweak never makes up a value.

The full reverse-engineering notes (call paths, logs, dead ends) are in [assets/RESEARCH.md](assets/RESEARCH.md).

## Compatibility and testing

The tweak works best on **iOS 16.3.1 and 17.1.1**, the builds it was written against. Other iOS versions have **not been confirmed on a real device**: the tweak looks for the `bluetoothd` functions it needs and hooks nothing if it cannot identify them with certainty, so an untested version will most likely just do nothing, but it may not work as described.

It has only been tested with **AirPods Pro 2 (Lightning case)**. The USB-C case and other AirPods models are untested.

If something does not work, please open an issue and attach the `bluetoothd` binary of your device in `/usr/sbin/bluetoothd`.
