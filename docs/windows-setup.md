# Windows app setup

This document covers installing the Muse Windows app when the app
does not appear in the Microsoft Store for your region. The install
needs two temporary changes: a VPN connection through UrbanVPN, and
a Windows region change in Settings. Both changes revert after the
install. Read the cautions first, because the region change affects
more than the Store.

## When you need this

Use this procedure only when the Muse app is missing from the
Microsoft Store, or the Store shows the app as unavailable in your
region. If the app installs normally, skip this document entirely.
No VPN and no region change are needed for ordinary use after the
install.

## Cautions before you start

- Changing the Windows region changes Store catalog, currency
  display, and some content availability while the region stays
  changed. Change the region back after the install.
- A VPN routes your traffic through another network. Use the VPN
  only for the install window, and disconnect the VPN when the
  install finishes.
- Sign in with your own account only. The install never needs
  another person's credentials, and no step in this document asks
  for a password anywhere except the app's own sign-in screen and
  the Microsoft Store sign-in screen.
- If your machine is managed by an employer or a school, region and
  VPN changes may be blocked by policy. Stop and ask the
  administrator instead of working around the policy.

## Procedure

1. Install UrbanVPN from the Microsoft Store or the UrbanVPN site,
   then open UrbanVPN and connect to a region where the Muse app
   is available, such as the United States.
2. Open Windows Settings, go to Time and language, then Language
   and region. Under Region, set Country or region to the same
   region you connected to in UrbanVPN.
3. Close the Microsoft Store fully if the Store is open, then open
   the Microsoft Store again. The Store reads the region at launch,
   so a Store window opened before the region change still shows
   the old catalog.
4. Search the Microsoft Store for the Muse app and install the
   app. Wait for the install to finish before disconnecting
   anything.
5. Open the Muse app and sign in with your account. Complete any
   pairing step the app shows, so the Windows machine pairs with
   your agent workspace.
6. Verify the app works: send a short message and confirm the
   agent answers. Verification happens before you revert anything,
   because a failed sign-in is easier to fix while the install
   region is still set.
7. Revert both changes. Disconnect UrbanVPN. Open Settings, go to
   Time and language, then Language and region, and set Country or
   region back to your own region.
8. Open the Muse app once more after reverting, and confirm the
   app still opens and stays signed in. The app keeps working
   after the region reverts; the region change gates the Store
   install, not daily use.

## If the app still does not appear

- Confirm the UrbanVPN connection is active and the connected
  region matches the Settings region. A mismatch between the VPN
  region and the Settings region is the common failure.
- Restart the Microsoft Store, or sign out of the Store and sign
  back in, so the Store refreshes the catalog for the new region.
- Restart Windows once, then repeat the Store search with the VPN
  connected and the region set.
- If the app still does not appear, revert the region and
  disconnect the VPN, and use the web app until the Windows app
  reaches your region. Do not install the app from third-party
  download sites; an unofficial installer is a security risk the
  workspace process never needs.

## Record the install

After the install, record three facts in your master index or the
owning topic file: the machine name, the install date, and that
the region and VPN changes were reverted. The record answers the
later question of how this machine got the app, and the record
keeps the temporary changes from becoming permanent by neglect.
