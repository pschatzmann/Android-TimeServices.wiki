A short guide to the app, tab by tab. The five tabs are along the bottom of the screen.

## First start

- Allow the permissions when asked: **Location** (phone GNSS time), **Nearby devices / Bluetooth** (the Bluetooth time service) and **Notifications** (status and error alerts). The app also works without them; the matching sources simply stay idle. Details: [Permissions](Permissions).
- Out of the box the app polls two public NTP servers. When it has a reliable time, the bar at the top shows the stratum and reference, for example **S2 NTP**.
- To give the time to other devices, switch a server on in the **Publish** tab.
- The app cannot set the phone's own clock; see [Important limits](Important-Limits).

## Clock

<table>
<tr>
<td width="290"><img src="images/manual-clock.png" width="270" alt="Clock tab"></td>
<td valign="top">

The current time and how good it is.

- **Top card:** a status chip (stratum and reference, or *not synchronised*), the date, the time with milliseconds, and the scale in use. The buttons switch between **Local**, **UTC**, **TAI** and **GPS** ([see below](#time-scales)). The speaker button adds a tick sound at every second.
- **Local time zone:** zone name, UTC offset, whether daylight saving is active, the values the Bluetooth time service publishes, and the next clock change. *Change zone* picks another zone.
- **Synchronisation quality:** *Offset vs system* (how far the phone's clock is from true time), *Drift* (how fast that changes), *Root dispersion* (the error bar) and *Root delay* (network round trip). Each has a one-line explanation on screen.

</td>
</tr>
</table>

### Time scales

![The Clock screen with the TAI scale selected](images/time-scales.png)

*The clock card with the **TAI** scale selected: the label under the time reads "TAI (+37s)".*

The Clock screen can show the same instant on four scales:

| Scale | What it is | Offset from UTC |
|---|---|---|
| **Local** | UTC plus your time zone and daylight saving | zone-dependent |
| **UTC** | Civil time. Kept close to the Earth's rotation by occasionally inserting a leap second, so it is not perfectly continuous | 0 |
| **TAI** | International Atomic Time: a pure count of atomic-clock seconds with no leap seconds | currently +37 s |
| **GPS** | The time scale broadcast by the GPS satellites. It equalled UTC on 6 January 1980 and has never had a leap second added | currently +18 s (always 19 s behind TAI) |

Notes:

- The **GPS** button is a time scale, not a time source. It has nothing to do with the phone's GNSS receiver, although the receiver reports GPS time internally and the app converts it to UTC by subtracting the 18 s (the optional raw GNSS clock does this).
- The 37 s and 18 s offsets are fixed values in the app. They have not changed since 2017; if a leap second is ever added, both would be one second off until the app is updated.
- Most users want **Local** or **UTC**. TAI and GPS time are mainly useful for engineers and scientists working with satellite or astronomy timing.

## Sources

<table>
<tr>
<td width="290"><img src="images/manual-sources.png" width="270" alt="Sources tab"></td>
<td valign="top">

Where the time comes from. Each card is one source: the phone's GNSS receiver, every NTP server, and a Bluetooth LE peer (off by default).

- **Status:** *locked* (in use), *candidate*, *outlier* (too far from the others, ignored), *standby* (switched off, or its network or Bluetooth is off) and *error*.
- **Offset, delay, jitter:** how far the source says the phone's clock is off, the round-trip time, and how much the readings vary.
- **Tap a card** to expand it: reach register, stratum, poll interval, last response, the host or peer address, and a **weight** slider that sets the source's share in the combined estimate. The GNSS card also shows satellites, fix accuracy and the status of the optional raw GNSS clock.
- **NTP packet analyser** (bottom of the tab): query any server over UDP and see the four timestamps and the raw packet.

</td>
</tr>
</table>

## Publish

<table>
<tr>
<td width="290"><img src="images/manual-publish.png" width="270" alt="Publish tab"></td>
<td valign="top">

Gives the time to other devices.

- **NTP server:** the switch starts it on UDP port 12123 by default. The card shows which time source is published, the stratum, packets served and dropped, and the last client. Android cannot use port 123 without root, so clients must use the phone's IP address and this port. **Send test query to myself** checks that it answers.
- **Bluetooth Current Time Service:** the switch makes the phone a time peripheral for nearby devices. It shows connected devices, subscribers, the notification interval and a preview of the time packet.
- Servers keep running when you leave the app, with a notification. They stop by themselves when the network or Bluetooth goes away and start again when it returns.

</td>
</tr>
</table>

## Metrics

<table>
<tr>
<td width="290"><img src="images/manual-metrics.png" width="270" alt="Metrics tab"></td>
<td valign="top">

How the estimate behaves over time. Choose a window of **1, 5 or 15 minutes**.

- **Fused offset and drift:** the combined offset in milliseconds and its rate of change in ppb (parts per billion). Large values right after start-up are the first correction.
- **Per-source offset:** NTP in cyan, GNSS dashed in amber, Bluetooth in purple. Sources that agree are combined; one far from the rest is ignored.
- **Transport delay:** round-trip time to each source. Lower and steadier is better.

Each chart has a value scale and a short explanation underneath.

</td>
</tr>
</table>

## Settings

<table>
<tr>
<td width="290"><img src="images/manual-settings.png" width="270" alt="Settings tab"></td>
<td valign="top">

Every section has a short explanation on screen.

- **NTP time servers:** add, edit, switch off or remove servers; quick-add buttons for common public ones.
- **Publishing time source:** publish the combined time, the phone's own clock, or a single source.
- **Phone NTP server:** port (1024 or higher), stratum, reference ID, leap indicator, rate limit and allowed subnets.
- **Bluetooth Current Time Service:** advertising and notification intervals.
- **Clock disciplining:** how readings are combined (weighted mean, median, PLL/FLL), time constant, maximum slew and holdover.
- **Satellite time (GNSS):** the optional raw GNSS clock for a more precise offset on phones that support it.
- **Background operation** and **Language** (the phone's language by default; English, German, French, Spanish, Simplified and Traditional Chinese).

**Save** is only active when something has changed. **Reset defaults** asks for confirmation first.

</td>
</tr>
</table>

## If something does not work

- **A server shows "waiting for network" or "waiting for Bluetooth":** that is normal while the Wi-Fi, mobile data or Bluetooth is off; it resumes by itself.
- **Other devices cannot reach the NTP server:** use the phone's IP address and the port shown on the Publish tab (not 123), and make sure both are on the same network.
- **A source stays in *standby* or *error*:** check its permission (location or Bluetooth) and the network. The GNSS source needs a sky view and does not work indoors.
- **Problems raise a notification** that clears itself when fixed.
