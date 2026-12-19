# Troubleshooting

Each entry lists the symptom, the likely causes and what to try, in order. If you're mid-switchover and stuck, [roll back](04-cutover.md#48-if-something-goes-wrong-roll-back) first and troubleshoot calmly afterwards.

## Firmware setup or boot menu won't open

- Use a **wired** USB keyboard plugged straight into the board, not through a hub.
- Start tapping the key the moment power connects; the window is short. **Esc** opens firmware setup and **F11** the boot menu.
- Unplug the power completely, wait ten seconds, and try again. A cold start gives the cleanest chance.

## The USB drive doesn't boot

- Check you downloaded the **vga** image, not dvd, serial or nano.
- Rewrite the drive with balenaEtcher, using the unpacked `.img` file, not the `.bz2`. Copying the file onto the drive doesn't work.
- Try the other USB port, or another USB drive.
- In firmware setup, check **Security → Secure Boot**. If it is enabled, disable it: OPNsense's boot loader isn't signed for Secure Boot.
- Use **Save & Exit → Boot Override** in firmware setup instead of F11, and pick the **UEFI** entry for the drive.

## The installer doesn't see the SSD

- Power off and unplug. Reseat the SATA Y-cable at both ends, or try its other drive connector.
- Check the SSD appears under **Chipset → PCH-IO Configuration → SATA Configuration** in firmware setup. If that page shows both ports as `Empty`, OPNsense can't see the drive either.
- Test the SSD in another computer, or try another one.

## It boots ZimaOS instead of OPNsense

**While starting the installer (step 2.5):** you picked `UEFI OS`, or pressed **Esc** in the F11 menu, which boots the default entry. Restart, tap **F11**, and pick the line that starts with `UEFI:` and shows your USB drive's name. See [step 2.5](02-install.md#25-boot-the-installer).

**After installing:** the eMMC is still first in the boot order. In firmware setup, move the SSD to the top of the boot priority list and save. See [step 2.7](02-install.md#27-make-the-ssd-the-first-boot-device).

## Can't reach the web interface

- Check the computer is plugged into the **LAN** port, not WAN.
- Check the computer has an address in the LAN range (`ipconfig` on Windows, `ip addr` on Linux, `ifconfig` on macOS). If it shows `169.254.x.x`, it got no DHCP answer: check the cable and the port.
- Use `https://`, and accept the certificate warning.
- The OPNsense console shows the current LAN address above its menu. Use that one.
- If your old router uses the same range as OPNsense's LAN, see [step 3.1](03-first-configuration.md#31-check-for-an-address-clash-first).
- Turn off the computer's Wi-Fi so it doesn't try to reach the firewall over another network.

## No internet behind the firewall

Work outward from the firewall:

1. **Interfaces → Overview**: does WAN have an address? If not, see the next entry.
2. **Dashboard**: does the gateway show as online? On a WAN set to DHCP, the gateway is learned automatically. On a static WAN, check **Interfaces → WAN** has the upstream gateway selected; one forum report says the setup wizard can leave it unset.
3. From a computer on LAN, `nslookup example.com <LAN address>`. If names don't resolve but `ping 1.1.1.1` works, the problem is DNS: check **Services → Unbound DNS** is enabled.
4. **Firewall → NAT → Source NAT**: leave it in automatic mode unless you know why you changed it.
5. Check the cables aren't swapped. The ports look identical, which is why step 3 suggests labelling them.

## WAN gets no address after the switchover

- Confirm the modem or wall-port cable is in the **WAN** port.
- Power-cycle the modem. Many modems keep the previous router's hardware address for a while.
- If your internet provider registers devices by hardware address, register the ZimaBoard with them.
- From the console, **11) Reload all services**, or reboot the firewall.
- Still nothing? [Roll back](04-cutover.md#48-if-something-goes-wrong-roll-back) and check whether the old router gets an address; if it doesn't either, the problem is upstream.

## Ports drop their link now and then

Symptom: the general log (**System → Log Files → General**, search `igc`) shows a port going *down* and back *up*, with short internet drops to match.

Intel I225 and I226 ports on some Intel N-series mini PCs [drop their link under light traffic](https://computingforgeeks.com/fix-intel-i226-nic-drops-opnsense/), a fault tied to PCIe power saving.

1. Try another cable, and another port on the switch or modem.
2. In firmware setup, look for **ASPM** (PCIe Active State Power Management), usually under the chipset or PCI Express settings, and disable it.
3. Check Zima's site for a newer firmware (BIOS) version.

## VPN tools connect through relays

Peer-to-peer VPN tools such as Tailscale and ZeroTier try to connect devices directly, and fall back to slower relays when the firewall's address translation gets in the way. Your old router may have helped them through UPnP or NAT-PMP, which OPNsense doesn't run by default.

To check, run `tailscale ping <another device>`: `via DERP(...)` means relayed, and `via <address>:<port>` means direct. With ZeroTier, `zerotier-cli peers` shows `RELAY` or `DIRECT`.

Options, from most to least contained:

1. **Endpoint-independent UDP mapping (full-cone NAT).** OPNsense 26.7.2 added this to **Firewall → NAT → Source NAT**. Applied to the device that runs the VPN tool, it usually allows direct connections.
2. **A static-port source NAT rule** for that device only, so its outgoing UDP port isn't rewritten.
3. **The UPnP / NAT-PMP plugin** (`os-upnp`), limited to the specific devices that need it. This lets those devices open ports by themselves, so keep the list short.

After each change, check again whether connections show as direct.

## Game console shows a strict NAT type

Consoles want to be reachable by other players, which a default-deny firewall prevents. The same three options as above apply, limited to the console's address. Give the console a DHCP reservation first so the rule always matches the right device.

## Your own domain won't resolve when it points to a Tailscale or private address

Symptom: a name you use for your own services, such as a free dynamic DNS name pointed at a Tailscale address, works on your phone over mobile data, but on the LAN the browser says the name can't be found (`ERR_NAME_NOT_RESOLVED` in Chrome and Edge). Asking the firewall directly gets an answer with no address in it. On Windows, `nslookup` says `No internal type for both IPv4 and IPv6 Addresses (A+AAAA) records available`.

The cause is Unbound's DNS rebinding protection. It removes answers that point a public name at a private address, and Tailscale's `100.64.0.0/10` range counts as private. Many consumer routers pass DNS through without this check, so it can first appear after the switchover. It can also appear weeks later, the first time a device stops using Tailscale's own DNS and asks the firewall instead.

To confirm, from a computer on LAN:

1. `nslookup <your domain> <LAN address>` returns no address.
2. `nslookup <your domain> 1.1.1.1` returns the Tailscale or private address. If this fails too, the problem is the DNS record itself, not the firewall.

To fix:

1. In **Services → Unbound DNS → Advanced**, add your domain to **Private Domains**, then **Save** and **Apply**. A listed domain covers all its subdomains, so `yourname.duckdns.org` also covers `media.yourname.duckdns.org` and the rest.
2. On the computer, clear the DNS cache (`ipconfig /flushdns` on Windows), then fully quit and reopen the browser. Browsers remember failed lookups for a while.

List only names you control. Never add a shared parent such as `duckdns.org`: that would let anyone's name under it point into your network. Leave the rebind check itself turned on.

Alternative: to have devices at home reach the service directly, even with Tailscale off, add a host override in **Services → Unbound DNS → Overrides** that points the name at the server's LAN address. A host of `*` creates a wildcard entry for the domain. Certificates keep working, because the name doesn't change.

## Locked out, or forgot the password

The console with a keyboard and screen is your way back in, which is why this guide keeps them handy.

- **3) Reset the root password** at the console menu.
- **13) Restore a backup** to return to an earlier configuration.
- **4) Reset to factory defaults** as a last resort. You then repeat step 3, or restore your downloaded backup through the web interface.

## Still stuck

- [OPNsense documentation](https://docs.opnsense.org/)
- [OPNsense forum](https://forum.opnsense.org/)
- [Zima community forum](https://community.zimaspace.com/), for hardware questions

When asking for help, never paste your configuration backup, and check screenshots for public addresses and account details first.
