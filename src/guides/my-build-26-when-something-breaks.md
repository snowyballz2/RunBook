---
title: When Something Breaks
subtitle: Symptom-first ladders for a house that is already built — what to check, in what order, before touching anything
collection: My Build
order: 26
accent: spruce
search: true
---

The build pages say how to stand each piece up. They do not say what to do six months later when a tile goes red, and they should not — a build page is a build. This page is for the later day: find what you *see* in the headings below, run its ladder top to bottom, and stop at the first step that fixes it. Every ladder here was added the day this house actually needed it.

> [!NOTE]
> Two habits before any ladder. Uptime Kuma at `https://status.kuzco.org` tells you *what* is down, so start there rather than guessing. And the Maintenance page's rule holds: snapshot before any change that is more than a restart.

## Host

### Everything is down, and Task History shows a run of "Bulk start VMs and Containers" lines minutes apart
Each **Bulk start VMs and Containers** line is one boot — starting every guest is the last step of booting — so a run of them minutes apart is the host rebooting over and over, and the red CT start errors beside them are starts cut off by the next reboot, not failed containers. Seen here on 2026-10-14: fifteen boots in forty-two minutes, five of them dead within a second. And again on 2026-10-24, still on wall power: resets at 03:55, 03:58 and 13:04, the last one silencing every Kuma monitor for four minutes and taking the house's DNS with it. Step 3's classifier then showed the whole history: not one clean shutdown since the build weeks in August — single cuts on Sep 3, 21, 24 and 30, Oct 7, 18, 21 and 22, and three storms, Oct 12, 14 and 17, the last of them nineteen boots in half an hour that nobody noticed. One boot's last line was *Startup finished* — cut in the same breath as it finished booting. The UPS outlets are the next move, before any more diagnosis. In **pve → Shell**:

1. List the boots — one row each, with its first and last timestamp; a row lasting seconds died while still booting:

```bash
journalctl --list-boots | tail -15
```

2. Read how the previous boot ended:

```bash
journalctl -b -1 -n 40 --no-pager
```

3. Classify every boot at once — one line per boot, its last journal entry. A line ending in `Journal stopped` was a clean shutdown or reboot; anything else is a boot that was cut:

```bash
journalctl --list-boots | grep -E '^ *-?[0-9]+ ' | awk '{print $1}' | while read -r b; do printf '%4s  ' "$b"; journalctl -q -b "$b" -n 1 -o short --no-pager; done
```

4. If the previous boot ends in ordinary startup or running lines with no shutdown request, the power was cut or the hardware reset itself — software never ends a journal mid-sentence — so carry on at step 6.
5. If it ends with `upsmon`, `Forced shutdown` or `Reached target Power-Off`, something asked for the shutdown — NUT, when the UPS reports low battery on line power, or a person — and NUT's own reason is in its log:

```bash
journalctl -b -1 -u nut-monitor --no-pager | tail -20
```

6. Find out whether the whole house flickered — the router's uptime on its status page, the GS308EPP's uptime, a stove clock, or a gap across every camera's recordings at once.
7. If the house flickered, the server is riding unprotected power, or a UPS whose battery can no longer carry it — move it to the UPS's battery-side outlets, and run the UPS page if it is not done.
8. If nothing else reset, the fault is the server's own power feed or something inside the box — work down the list in the next entry.

> [!NOTE]
> The BIOS's **Restore AC Power Loss → Power On** is what brings the host back after every cut; it is doing its job, not causing the loop. And the containers were never the problem: once the reboots stop, the last boot's Bulk start finishes on its own, and every guest shows running within a few minutes.

### The server resets by itself and nothing else in the house does
A hard reset with no shutdown in the journal is power or hardware, so the suspects are the feed into the box and the box itself — cheapest test first, and only one change at a time, so the cure names the cause. First, the one piece of software evidence that exists: every boot's kernel errors in one list, where machine-check (`mce`), thermal, or NVIDIA `Xid` lines before a reset point at the CPU, the cooling, or the card:

```bash
journalctl -t kernel -p err --no-pager | grep -v 'orphan cleanup' | tail -40
```

The `grep` drops the nightly backup's own lines, one per container at 02:30, which are harmless and would otherwise fill the whole list. On 2026-11-22 they were all the unfiltered list showed: the last was at 02:37, and the cut came at 06:19 with nothing logged in between.

What a clean list looks like, as seen here on 2026-11-22 — the same three lines at the start of every boot, and nothing else:

- **`SGX disabled or unsupported by BIOS`** — a CPU feature this build does not use.
- **`tpm_crb … [Firmware Bug]: ACPI region does not cover the entire command/response buffer`**, twice — a known quirk in how the board describes its security chip. The kernel works around it.
- **A line with nothing after `kernel:`** — an empty message, logged once per boot.

A list holding only these means the processor, the cooling and the card logged no complaint before any cut, which points away from all three and toward power.

1. Note what else was running on the server's circuit during each episode — an air conditioner, dryer, vacuum, microwave or space heater cycling on the same circuit sags the voltage enough to drop a power supply while the router on another circuit never notices.
2. Shut the server down cleanly first — the UPS page's *Move the plugs with the server off* steps, starting from the **Shutdown** button on the pve node — then move its plug to the UPS's battery-side outlets, or to a different circuit; the UPS rides through sags even before the UPS page configures it.
3. If it still resets, unplug the case's **RESET SW** lead from the motherboard's front-panel header — a reset switch or its lead pinched during the cooling work shorts at random and produces exactly this.
4. If it still resets, reseat the 24-pin, the CPU 8-pin, and both GPU power cables at both ends.
5. If it still resets, shut the Frigate container down for a day — **102 (frigate) → Shutdown** — and run without it. The card is the largest swing in the box's power draw, so a day without a reset points at the supply under GPU load; a reset anyway clears the card and lets the supply be judged on its own.
6. Check the cooling is alive — the AIO pump's RPM and the CPU temperature in BIOS at POST, or from the host:

```bash
cat /sys/class/thermal/thermal_zone*/type /sys/class/thermal/thermal_zone*/temp
```

7. Check the card the same way:

```bash
nvidia-smi --query-gpu=temperature.gpu,power.draw --format=csv
```

8. Still resetting with clean temperatures and cables: the power supply is next, and a memory test overnight after that.

> [!NOTE]
> A thermal trip usually announces itself with a **CPU Over Temperature Error** at the next POST, and a kernel panic hangs rather than reboots, so a machine that silently resets and comes straight back is almost always power — the wall, the supply, or a short — before it is anything else.

### The server will not power off: Shutdown was clicked, the web UI is gone, but the fans keep spinning and the Q-code reads 05
Seen here on 2026-10-24, the first deliberate shutdown this box ever had, before the move to the UPS outlets. Proxmox stopped every guest by 14:32, halted, and asked the firmware to power off; ten minutes later the fans were still turning and the board's Q-code showed `05`, the code these ASUS boards display when they believe they are in the soft-off state. The operating system was gone — nothing answered on the network — so it was the board, not Proxmox, that failed to finish.

1. Confirm the operating system is gone, from the Mac in Terminal:

```bash
ping -c 3 192.168.1.50
```

2. If it answers, the shutdown is still running — the NAS share is let go only after the TrueNAS VM that serves it has stopped, and that wait has a timeout of a few minutes — so wait, then ping again.
3. If nothing answers, hold the power button until the fans stop. Every guest is already down and the host's disk is idle; nothing is at risk.
4. Plug the install-day monitor and keyboard back into the box, on the same ports as then. This board has no remote console: the BIOS exists only on a screen attached to it.
5. Once the box is up again, send it straight into the BIOS from **pve → Shell**, which spares you catching the **Del** key at the logo. It is a one-time request, not a setting: the firmware clears it the moment it honours it, and every boot after you press **F10** is a normal one:

```bash
systemctl reboot --firmware-setup
```

6. Open **Advanced → APM Configuration**.
7. Set **Power On By PCI-E** → **Disabled** and **Power On By RTC** → **Disabled** — a wake source can re-power the board the instant it switches off.
8. Set **ErP Ready** → **Enable(S5)** — the full power-down, which also rules those wakes out; **Restore AC Power Loss** stays **Power On** and still brings the box back after an outage.
9. Press **F10** to save, let it boot, and rehearse: click **Shutdown** on the pve node again. Fans off within a few minutes means it is fixed.
10. If it still will not power off, the board or the supply is ignoring the off signal — the same suspects as the resets entry above, and a supply swap answers both at once.

> [!NOTE]
> This does not undo the UPS page's automatic shutdown. In an outage NUT halts the operating system — the part that protects the data — and the UPS then cuts its own outlets, so a board that would not switch off is switched off for it, and Restore AC Power Loss boots it when the mains return. The quirk costs you only on a manual shutdown, where holding the button is the cut.

### The server is off and the power button does nothing, while small lights on the case stay lit
Seen here on 2026-11-22, with the server on the UPS's battery outlets: the box was found off, the power button did nothing, and the headphone light and the network port's light were still on. Pulling the plug and putting it back started it on the third try.

1. Look at the UPS's display. If it is dark or reads on battery, the house power is out and nothing below applies — the UPS page covers what happens next.
2. Pull the server's power cord out of the back of the box.
3. Wait for the case's small lights to go out, then count a full minute more.
4. Push the cord back in. The box starts by itself, without the power button.
5. If it stays dark, repeat steps 2 to 4 with a longer wait.
6. Once it is up, list the boots in **pve → Shell**. The last row is the boot now running:

```bash
journalctl --list-boots | tail -8
```

7. Going up from the last row, find the first boot that ran for more than a few minutes. That is the one that ended with the box off, and the number at the start of its row is what the next commands need. A row above the last that lasted only seconds is a failed start from the re-plugging — on 2026-11-22 one sat in between, so the number was `-2`.
8. Read how that boot ended. The commands below are written for `-1`; change it if your number was different:

```bash
journalctl -b -1 -n 25 --no-pager
```

9. If it ends with `upsmon`, `Forced shutdown` or `Reached target Power-Off`, the UPS ordered a shutdown, and its reason is in this log:

```bash
journalctl -b -1 -u nut-monitor --no-pager | tail -20
```

10. If it ends in ordinary running lines with no shutdown request, the power was cut from under it — carry on at step 3 of *The server resets by itself and nothing else in the house does*, above.

> [!NOTE]
> What the lights mean: the power supply has two outputs, a small one that is always on while it is plugged in, and the main one that runs the computer. Lit lights on a dead box mean the small one is alive, so the outlet and the UPS are delivering power, and the main one is off and locked. A supply locks itself off when it senses a fault — too much current, a short, a wrong voltage, or its own overheating — and stays locked, ignoring the power button, until it has been without mains long enough to drain. A quick unplug is too short, which is why the first two tries did nothing. The board stuck in its soft-off state, the *will not power off* entry above, looks the same from outside and clears the same way.
>
> What the journal showed for 2026-11-22: the boot ended at 06:19:07 on ordinary running lines with no shutdown request, so it was a cut, and the box then sat off for seven hours. On the second re-plug it started, died one second into its boot log, and restarted by itself with nobody touching it. The boot list also held four more cuts on Nov 14, between 19:25 and 19:40, all on the UPS's battery outlets. That leaves two suspects: a UPS that drops its outlets for a moment, or the power supply. The test that separates them is the UPS page's plug-pull drill — a server that dies when the UPS's wall plug is pulled names the UPS, and one that rides through names the supply. The drill had passed once, on Oct 24, so it was run as three pulls, half a minute each, a minute apart.
>
> The result, 2026-11-22: the server rode through all three. That clears the UPS, and the cuts on its battery outlets had already cleared the house circuit, so the fault is inside the box. The way it failed narrows it further. A shorted reset lead restarts the board; it does not leave it off with a dead power button. A box that stays off until the mains are pulled is a power supply that has locked itself, either on its own fault or on a short in something it feeds. So the supply and its cables now come ahead of the reset lead.
>
> The kernel's error list for every boot was clean as well: nothing but the three start-up lines described under *The server resets by itself*. The decision, 2026-11-22: replace the supply, a Toughpower Grand RGB 850W from the 2017 build. Two rules for the swap. None of the old modular cables are reused, because the supply end of a modular cable is wired differently from one model to the next and a wrong one can destroy a drive. And the card gets two separate cables, one per plug, in place of the single cable with a pigtail it has run on. Whether the cuts stop goes here once the new supply has run for a month.
>
> The same reading found the UPS watcher not running: `nut-monitor` was failing at start with `Unable to use old-style MONITOR line without a username`. It did not cause the cuts, but with it down nothing would have shut the server down on a flat battery. It had been failing since Oct 24 and was fixed on Nov 22 with a new password of letters and numbers only. The UPS page's *Start it and prove it* step now checks for it.

## Names

### A service loads by address but not by its kuzco.org name
Seen here after the host's reboot storm, with every guest running again, before the Reverse Proxy page's public record existed. The `kuzco.org` names are answered by AdGuard, so this is the chain from the Mac to AdGuard breaking somewhere — and two lookups find where. On the Mac, in Terminal:

1. Ask the way the house normally asks, through the router:

```bash
nslookup home.kuzco.org
```

2. Ask AdGuard directly:

```bash
nslookup home.kuzco.org 192.168.1.53
```

3. If the first says `No answer` or `NXDOMAIN` and the second answers `192.168.1.54`, AdGuard is fine and the router stopped asking it — carry on at step 5.
4. If the second fails too, AdGuard's service did not survive the restart even though its container runs — in **Proxmox → 103 (adguard) → Console**:

```bash
systemctl restart AdGuardHome
```

5. Check the router's setting survived, at `http://192.168.1.1` → **Advanced → Network Settings → Network Connections → Broadband Connection (Ethernet) → Settings**: **IPv4 DNS Address 1** should still read `192.168.1.53`.
6. If it changed, set it back and click **Apply**.
7. If it is unchanged, restart the router — pull its power for ten seconds; the house loses internet for about two minutes.
8. Repeat step 1 — `192.168.1.54` means the chain is whole again.

> [!NOTE]
> Why the router drifts: with AdGuard dark for an hour, the CR1000A either fell back to Verizon's resolvers and stayed there, or cached the "no such name" answer a public resolver gave it and kept serving that after AdGuard returned. A restart clears both — and so does waiting: here the name came back on its own within a day, once the cached answer expired. If the Mac's own cache is the last thing holding a stale answer, flush it with `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`.

### Uptime Kuma says Proxy · home.kuzco.org is down with getaddrinfo ENOTFOUND, then up again twenty minutes later, and every other monitor stays green
Seen here the week the Uptime Kuma page was finished: the ntfy alerts flapped several times a day, the monitor's history showed red stretches of twenty-odd minutes about every three quarters of an hour, and its 24-hour uptime read 80 percent. Nothing was wrong with the proxy. `getaddrinfo ENOTFOUND` is Kuma reporting that its container asked for the name and was told *no such name* — an answer, not a timeout — so the check never reached the proxy at all. Every other monitor watches an address, which is why only this one moves.

> [!NOTE]
> Kuma's container inherits the host's resolver, the router — the Uptime Kuma page left its DNS field blank on purpose — so this monitor asks the router, and the router asks AdGuard. AdGuard cannot answer "no such name" for a name it rewrites. A public resolver could, because until that day `home.kuzco.org` existed nowhere outside AdGuard, and Cloudflare's answer for a name it does not hold carries a 30-minute negative TTL (Time To Live — how long a resolver may repeat an answer). A router that asked anyone but AdGuard, even once — a second DNS address, or Verizon's resolvers while AdGuard was slow for a moment — gets that empty answer and repeats it for up to half an hour, which is exactly the shape of each red stretch. Every device that resolves through the router and is not on the tailnet loses the house names for the same minutes; tailnet devices ask AdGuard directly and never notice.

> [!DETAILS] What a watch from the Mac caught, 2026-10-24
> A script on the Mac asked the router and AdGuard for `home.kuzco.org` every fifteen seconds. At 10:01:56 the router answered with an empty `NOERROR` — no address — while AdGuard answered `192.168.1.54` in the same second. Asked for a made-up kuzco.org name at that moment, the router returned Cloudflare's record for the zone instead of AdGuard's rewrite: it was talking to a public resolver. Thirty seconds later new names were answered by AdGuard again, but the empty answer for `home.kuzco.org` stayed for 1,806 seconds — the zone's 30-minute negative TTL to the second — and Kuma was red for the whole stretch. So the router reaches past AdGuard for a few seconds roughly once an hour, then faithfully repeats whatever it was told during those seconds for half an hour. Checked the same morning: Verizon's own resolvers, `71.242.0.12` and `71.252.0.12`, pass answers that point at private addresses, and so does this router with the AdGuard page's rebind exception in place.

1. While the monitor is red, on the Mac in Terminal, ask the router:

```bash
nslookup home.kuzco.org 192.168.1.1
```

2. Ask AdGuard:

```bash
nslookup home.kuzco.org 192.168.1.53
```

3. If the first says `No answer` or `NXDOMAIN` and the second answers `192.168.1.54`, AdGuard is fine and the router is the hop that is lying — carry on at step 4. If the second fails too, run the ladder above this one instead.
4. In AdGuard at `http://192.168.1.53`, open **Query Log** and type `home.kuzco.org` into the search field at the top. Scroll to the minutes the alert names: a gap with no entries means the router stopped asking AdGuard for that stretch; entries answering `192.168.1.54` straight through it mean the router had the right answer and served a cached public one instead. Either way the router is the fault — this is only to know it, not to fix it.
5. Ask a public resolver directly — this is the answer the router falls back on:

```bash
nslookup home.kuzco.org 1.1.1.1
```

6. If it answers `192.168.1.54`, the Reverse Proxy page's public wildcard record is in place and the router is being told the right thing when it slips — carry on at step 8.
7. If it says `No answer` or `NXDOMAIN`, the record is missing: add it with the Reverse Proxy page's *Publish the same answer in public DNS* steps. The flapping ends within half an hour, as the cached empty answers expire — this was the fix on this build.
8. At `http://192.168.1.1`, go to **Advanced → Network Settings → Network Connections → Broadband Connection (Ethernet) → Settings** and read **IPv4 DNS Address 2** — it should hold `94.140.14.14`, AdGuard's own public resolver. A different resolver there may strip answers that point at private addresses; set it back and click **Apply**.
9. In Cloudflare, on **DNS → Records**, check the `*` record's proxy status reads **DNS only** — proxied, it answers with Cloudflare's own addresses instead of the proxy's.

## Cameras

### Every camera says "No frames have been received"
One camera failing is that camera. All of them at once — the Wi-Fi doorbell included, so the switch is not it — is one of the two things every stream shares inside the Frigate container: the go2rtc restreamer, or the 1080 Ti that decodes every stream. In **Proxmox → 102 (frigate) → Console**, logged in as `root`:

1. Check the GPU is still usable inside the container:

```bash
nvidia-smi
```

2. If it errors — `Driver/library version mismatch`, or `couldn't communicate with the NVIDIA driver` — the container's driver no longer matches the host's kernel module; a host or container update since the last reboot does this. Run the driver fix under *Lend the GPU into the container* on the Cameras page, then come back to step 6.
3. If it prints the card, check the two services:

```bash
systemctl status go2rtc frigate --no-pager
```

4. If both are `active`, read what ffmpeg is complaining about — in this install Frigate's own output goes to a file, not to the journal, so `journalctl` shows only starts, stops and OOM kills:

```bash
tail -n 40 /dev/shm/logs/frigate/current
```

5. Read the restreamer's log the same way:

```bash
tail -n 15 /dev/shm/logs/go2rtc/current
```

> [!WARNING]
> go2rtc's log prints every stream URL with the camera password in clear — `url=rtsp://admin:PASSWORD@192.168.1.73:554/…`. Blank the password before that log goes anywhere: a forum post, a screenshot, a chat. If it has already gone out, *Change the EmpireTech camera password* on the Maintenance page is the fix.

> [!NOTE]
> Reading the two logs — what each line points at:
>
> - **`cuInit(0) failed`, with a working step 1** — the next entry on this page.
> - **Any other `cuda` or `hwaccel` line** — the driver (step 2).
> - **`Connection refused` on `127.0.0.1:8554`** — go2rtc (step 6).
> - **`i/o timeout`, in the go2rtc log** — that camera is unreachable — its cable, PoE port or the switch.
>
> A camera that is reachable but whose stream never starts is a password question: log in to its web UI with the password from the config, and a rejected login is the answer.

6. Restart both services — go2rtc is its own service in this install, and the config editor's Save & Restart never touches it:

```bash
systemctl restart go2rtc frigate
```

### The Frigate log says `cuInit(0) failed -> CUDA_ERROR_UNKNOWN` while `nvidia-smi` works
Seen here after the first host reboot since the container was built. `nvidia-smi` needs two device nodes; CUDA needs a third, `/dev/nvidia-uvm`, which nothing recreated at boot — so every decoder and the detector failed, ffmpeg crash-looped every second, nothing recorded for sixteen days, and the loop's leak had the OOM killer restarting Frigate every three days. In the **Proxmox node Shell**:

1. Check for the node:

```bash
ls -l /dev/nvidia-uvm*
```

2. If it is missing, load the module:

```bash
modprobe nvidia_uvm
```

3. Create the nodes:

```bash
nvidia-modprobe -c0 -u
```

4. Check the container config carries them:

```bash
grep nvidia-uvm /etc/pve/lxc/102.conf
```

5. If nothing prints, add them on the next free `devN` numbers:

```bash
pct set 102 -protection 0 && pct set 102 -dev3 /dev/nvidia-uvm,gid=44 -dev4 /dev/nvidia-uvm-tools,gid=44 && pct set 102 -protection 1
```

6. Reboot the container:

```bash
pct reboot 102
```

7. Make it permanent — the *Make the CUDA device node exist at every boot* step on the GPU Sharing & HBA Passthrough page, if it was never done.
8. Prove it a minute later, in the container's console: `nvidia-smi` shows hundreds of MiB in use, and the last lines of `/dev/shm/logs/frigate/current` show the model loaded with no `cuInit` errors.

> [!NOTE]
> How you hear about the next one: the *Frigate went down* rule on the Automations page pushes within seconds of any crash, and the *Frigate frames* monitor on the Uptime Kuma page goes red when frames stop while the page stays up. To see the history, in the container's console:
>
> ```bash
> journalctl -u frigate --no-pager | grep -i "oom\|Failed with result"
> ```
>
> If `oom-kill` keeps appearing with CUDA healthy, the container's 4 GB cap is genuinely too small — raise it in Proxmox under **102 → Resources → Memory** to 8 GB.

### A camera's recordings show dark bands scrolling up the picture
Seen here on 2026-12-21 on the kitchen turret: bands scrolled up the recorded events while the live view looked clean. Scrolling bands are a light pulsing faster than the eye can see, caught by the camera's shutter. They are not a recording fault — Frigate saves the camera's main stream untouched, so live and recorded are the same video, and live looked clean only because other lights were on when it was checked.

1. In **Frigate → Review**, click the event's thumbnail to open the full recording. Bands seen only in the small clip that plays on hover are that preview's heavy compression, and nothing is wrong.
2. In the **camera's own web UI**, open **Camera → Image → Customized Scene**, pick the profile the camera runs, and confirm **Exposure → Anti-flicker** reads **60Hz**. The kitchen turret runs **Day** around the clock.
3. Open the camera's live view in **Frigate**.
4. Turn the room's lights off.
5. Turn on one light or group at a time, at full brightness, and watch for ten seconds.
6. For a light on a dimmer, lower it to its usual level, then its lowest, and watch at each.

> [!NOTE]
> What it was here: the kitchen's under-cabinet strips and the tray ceiling's strip, both LED and both usually on. The 60Hz setting was already in place and did not cancel them, because it only matches lights that pulse in step with the mains, and strip dimmers often pulse at a rate of their own. A longer fixed shutter on the camera was tried first, since it averages the pulsing out: **Mode → Manual** with **Shutter** at 1/60 s washed the picture out, because it was tried in a kitchen full of daylight. A fixed slow shutter can only suit the hours after dark, so the same test is repeated then.
>
> The plan, decided 2026-12-21: the camera keeps automatic exposure in its Day profile and gets the slow shutter in its Night profile, and Home Assistant switches between them at sunset and sunrise. The strips themselves are deliberately not the trigger — left on by accident in daylight, they would switch the camera to the slow shutter and wash the picture out. The camera's switch command was proven from the Mac the same day, and the steps are on the Cameras page's turret tuning and the Automations page's *Switch the kitchen camera's profile with the sun*. Whether the 1/60 s shutter clears the bands after dark goes here once it has been seen.

## Home Assistant

### Home Assistant is unreachable and its console says "You are in rescue mode"
Seen here after the host's reboot storm: fifteen hard resets caught the VM mid-boot, and Home Assistant OS stopped at its rescue shell — **Press Enter for maintenance (or press Control-D to continue)** at the bottom of **Proxmox → 101 (haos) → Console**. Two different things put it there, and one command tells them apart. Home Assistant OS keeps two copies of itself, slot A and slot B, and its bootloader gives each three tries; a boot only counts as good once the system finishes starting, so a run of power cuts mid-boot exhausts both slots and the bootloader falls through to rescue with nothing actually broken. The other cause is the data partition failing its filesystem check, which after power cuts is the one that needs a repair.

1. In **Proxmox → 101 (haos) → Snapshots**, click **Take Snapshot**, name it `pre-fsck`, and leave **Include RAM** unticked — the way back if a repair makes things worse.
2. In the console, press **Enter** — the rescue shell opens as root with no password.
3. List what failed:

```bash
systemctl list-units --state=failed --no-pager
```

4. If it says `0 loaded units listed`, nothing is broken and the boot counter is the cause. Rescue mode leaves the message bus and RAUC stopped — `rauc status` answers `Could not connect` until they run — so start them:

```bash
systemctl start dbus.socket rauc
```

5. Confirm the signature — `rauc status` prints `No bootable slot found in ORDER 'A B'`, the booted slot named under **Booted from**, and `boot status: bad` on both:

```bash
rauc status
```

6. Mark the booted slot good, which resets its tries — the other slot staying bad does not matter; it is the inactive copy:

```bash
rauc status mark-good
```

7. Reboot the VM — it boots normally:

```bash
systemctl reboot
```

8. If step 3 listed a unit, read its error:

```bash
journalctl -xb -p err --no-pager | tail -30
```

9. If it names `hassos-data` or `/mnt/data`, stop the journal, which keeps that partition busy:

```bash
systemctl stop systemd-journald
```

10. Unmount the partition:

```bash
umount -A /dev/disk/by-label/hassos-data
```

11. Repair it — `-y` answers every repair prompt yes:

```bash
fsck.ext4 -f -y /dev/disk/by-label/hassos-data
```

12. Run the same command again until it ends without listing errors.
13. Reboot the VM:

```bash
systemctl reboot
```

14. If the failed unit named something else, or the repair ends with errors every time, the partition is beyond repair — restore the VM from the newest nightly archive on the Proxmox Backups page, or build a fresh VM and restore Home Assistant's own backup from the TrueNAS share.
15. A few days later, with Home Assistant behaving, go back to **Proxmox → 101 (haos) → Snapshots** and delete `pre-fsck` — the way back is no longer needed, the snapshot keeps taking thin-pool space for every write the VM makes, and until it is gone every nightly backup log prints `snapshots found (not included into backup)` for this VM.

> [!NOTE]
> The unit names in step 8 read like `Failed to start File System Check on /dev/disk/by-label/hassos-data` or `Failed to start Grow File System on /mnt/data`. If step 10 refuses because the partition is busy, the journal is still running — repeat step 9.

> [!DETAILS] Why it waits for you, and what prevents it
> The two slots exist so a failed operating-system update can fall back to the previous version. An attempt only counts as good once the system finishes starting, so a hard reset mid-boot looks exactly like a broken OS, and after both slots fail three times the safe behaviour is to stop and wait for a person rather than loop forever; the counters never reset themselves. One power cut costs nothing — it took fifteen in an hour on unprotected power to exhaust them. The prevention is the UPS page: on the battery-side outlets the server rides through sags and flickers, and NUT turns a real outage into one clean shutdown and one clean boot. Proxmox shows a VM in rescue mode as *running*, so after any outage the UPS page's prove-the-return list — lock a door, unlock it — is what catches this. The two harmless lines every HAOS boot logs at error level — a timezone event source it cannot create, and `snd_hda_intel … no codecs found` — are not the cause of anything.

## Locks

### A lock shows connected, reports a stale state, and times out on lock and unlock
Seen here after a storm outage: Home Assistant came back, the Matter subscription did not. The keypad never depended on Home Assistant — the codes live in the lock — so nobody is locked out while you work through this.

1. Confirm something else live is still updating — a motion or temperature entity. If *everything* is frozen, it is the app's connection, not the lock: pull to refresh.
2. Go to **Settings → Devices & services → Matter → ⋮ → Reload**.
3. Wait thirty seconds, then try the lock.
4. Open the lock's device page and check its battery entity — a dying lock keeps its last-known face while it stops answering.
5. Go to **Settings → Apps → Matter Server → Restart**.
6. Restart Home Assistant from **Settings → System**.
7. Still dead: pull the lock's battery pack, reseat it, and wait for it to re-join.

## Shades

### A shade's Matter add fails after a few minutes
The phone's message is the same whatever went wrong; the reason is in the Matter Server's own log. In **Home Assistant → Settings → Apps → Matter Server**, on the **Log** tab:

1. Type `ommission` in the search box — the attempt's lines appear: the steps it executed, and in red the one that failed, with the reason after `failed with error`.
2. If the red line says `already commissioned into this fabric`, the motor still holds this Home Assistant's credential from an earlier attempt that failed partway. Check **Settings → Devices & services → Matter** first — a shade listed there is already in, and needs no pairing.
3. Otherwise clear the motor's Matter pairings, using the remote — back cover off, the shade's channel showing: **SETTING (P)**, one jog; **UP**, one jog; **SETTING (P)**, red light — wait a minute, and add it again. The limits survive, and so does the remote's own pairing: only the links to controllers are cleared.
4. If the red line names a different step, set the app's **log_level** to `debug` on its **Configuration** tab, restart it from the **Info** tab, add the shade again, and read the same search — the debug lines say what the motor answered.

> [!NOTE]
> The first time this was needed, a search for `rror` came back with nothing while `ommission` found the red lines, so search for that. If the viewer shows `Loading log…` at the top, it is still fetching: wait for the line to go before trusting an empty result.

### One shade answers the handheld remote reliably, the Helix dial only sometimes
A pairing is all or nothing — a shade either holds a channel or it does not — so a shade that answers some presses and misses others is hearing the dial weakly, or being sent moves it cannot place. Every other shade working from the same dial points at this one shade's reception or setup. At the shade:

1. Tap **UP** on the handheld — the shade runs all the way and stops on its own. If each tap moves it about a centimetre, its limits are not saved, and the dial's percentage positions have nothing to measure against while the handheld's plain up and down still work: set them again as on the Automations page, *Start every remote over*, steps 7 to 12.
2. Charge the dial with a plain USB charger and a Type-C cable — SmartWings says not to use a fast-charging PD charger — until its light shows green. A low battery shortens its reach, and the shade with the weakest reception drops out first.
3. Stand beside the shade and use the dial there. Reliable up close and unreliable from its usual spot means range: where the dial lives, or what sits between it and this shade.
4. Look at the motor head: if a thin antenna wire leaves it, it should hang free, not pinned behind the bracket or folded against the metal tube.

> [!NOTE]
> Seen here: one PoE shade, after its remote pairings were started over, answered the dial unreliably while every other shade answered it and the same shade answered the handheld well. Which check fixed it goes here once known.

## Remote access

### The phone reaches home on cellular but not on someone else's Wi-Fi
That Wi-Fi is on `192.168.1.x` too, and a network you are standing in beats the Tailscale subnet route.

1. On the phone, open **Settings → Wi-Fi → (i)** beside the network — an address starting `192.168.1.` confirms it.
2. Open Home Assistant at `https://homeassistant.<tailnet>.ts.net` — the collision-proof address from the Remote Access page.
3. For anything else, turn Wi-Fi off for the visit. The Renumber the LAN page is the permanent fix.

### The Windows PC drops the file share while Tailscale is on, at home
Windows takes the tailnet's `192.168.1.0/24` route ahead of the network it is plugged into, so with Tailscale running, the PC's traffic for the NAS goes into the tunnel, out through the host and back onto the LAN — slower at best, and dead whenever the tunnel hiccups, which drops a copy mid-transfer and leaves the share answering `0x80070035` and **The network path was not found**. The Mac and the iPhone prefer the network they are standing in; Windows does not. A desktop that never leaves the house has no use for the route. In **PowerShell** on the PC:

1. Ask which way the PC sends traffic for the NAS — `InterfaceAlias : Tailscale` confirms it:

```
Test-NetConnection 192.168.1.20 -Port 445
```

2. Stop this PC using the tailnet's route to the LAN — its Tailscale still reaches the tailnet's own `100.x` addresses:

```
& "C:\Program Files\Tailscale\tailscale.exe" set --accept-routes=false
```

3. Repeat step 1 — `InterfaceAlias` now names the PC's own network adapter, and `TcpTestSucceeded` reads `True`.
4. Open the share's drive in **File Explorer**.
5. Only if Windows answers **The local device name is already in use** — the old mapping is stuck; clear it, then map the share again as on the TrueNAS page:

```
net use K: /delete
```

> [!NOTE]
> Seen here: a copy from the PC to the `files` share dropped partway, TrueNAS and its disks stayed up, and the PC could not reconnect — `Test-NetConnection` failed both ping and port 445 through the **Tailscale** interface, and at the next sign-in Windows could not restore drive `K:` either.

### Every site fails while Tailscale is on, and works the moment it is off
Not an internet problem — a DNS one, and a designed cost. The tailnet's DNS override sends every lookup from your phone and Mac to AdGuard at home, so when the house is unreachable — the server down, the home internet down, or the tunnel itself broken — those two devices have no DNS at all while everyone else's internet is fine. Tailscale off means the carrier's DNS, which is why everything returns at once.

1. Turn Tailscale off on the device.
2. Test whether the house itself is reachable — on cellular, with Tailscale back on for the test, browse to the host's tailnet address, `https://100.x.y.z:8006`, the one recorded on the Remote Access page; an address needs no DNS.
3. If it loads, the house is up and the fault is on the phone's side — carry on at step 5.
4. If it does not load, the house is down: at home, check the host's power light and the UPS display, and the UPS page's return-from-outage list; away, there is nothing to do until someone at home can.
5. Open the Tailscale app's **Warnings** screen — a **MagicSock function not running** warning means the app's own networking has stopped, a known client bug that a VPN toggle does not clear.
6. On the Mac, quit Tailscale from the menu bar and relaunch it from Applications.
7. On the iPhone, restart the phone.
8. Update the Tailscale app on both if an update is waiting.
9. Turn Tailscale back on once the house answers.

> [!NOTE]
> The way to never have this again is the Remote Access page's **split DNS** alternative: scope AdGuard to `kuzco.org` instead of overriding every lookup, so a down house costs the phone only your own names, not the internet. The trade is losing AdGuard's ad-blocking away from home.

### The Mac cannot reach home while the phone can
1. Menu bar → Tailscale: confirm it shows connected; if not, click **Connect**.
2. Read the signed-in account at the top of that menu. If it is the passkey admin, sign out and sign in with the Apple ID — the passkey is a browser-only login, and a client signed in as a removed user dies alone while every other device works.
3. In the Mac app's settings, confirm **Use Tailscale DNS settings** is on.

## Valheim

### Nobody can join the Valheim server
Three things can be wrong, in this order: the server itself, the path in, or the game version. In **Proxmox → 109 (valheim) → Console**:

1. Check the server is running:

```bash
docker ps --format '{{.Names}} {{.Status}}'
```

2. If `valheim-server` is missing or not `Up`, read its last lines — an update in progress says so, a crash shows the reason:

```bash
docker logs --tail 30 valheim-server
```

3. Start it if it is stopped:

```bash
docker start valheim-server
```

4. From a PC at home, join `192.168.1.62:2456` through **Join IP** — if that fails too, the problem is the server, not the path in, and the log above is where it shows.
5. For a Tailscale share, print the container's own view of the tailnet — it should show itself online, and the friend's Tailscale app should list `valheim` without a warning:

```bash
tailscale status
```

6. For a port-forward, compare the address friends are using with the current one:

```bash
curl -4 https://ifconfig.me
```

> [!NOTE]
> Reading the results: a share the friend no longer sees was revoked, or its invite link went unused for 30 days — share it again from the Machines page. A public address that moved is the usual port-forward failure; the Renumber the LAN page is the other one, since the router rule still points at the old container address afterwards. A join screen that says the version is incompatible means the game patched before the server did — with nobody connected the server updates itself within fifteen minutes, and `docker restart valheim-server` makes it check at once.

## Not a fault
Gauges that look wrong by design — check the list before debugging:

- **Proxmox shows the TrueNAS VM at 100% memory, or a hair over.** ZFS caches with every byte it is given, and with ballooning off Proxmox only sees the host side. The real picture is TrueNAS's **Dashboard → Memory** widget: Free, ZFS Cache, Services.
- **A pre-created proxy host answers 502.** "Not built yet," not "broken" — the Reverse Proxy page creates all eight hosts before their services exist.
- **Homepage's Nginx Proxy Manager tile opens port 81.** On purpose: 80 is the proxy's public side, 81 is its admin UI.
- **A Matter lock's Manage access dialog lists more users than you created.** Re-running a setup script stacks credentials; the Matter Locks page's broom script clears the guest slots.
- **The kernel log shows `EXT4-fs (dm-NN): write access unavailable, skipping orphan cleanup` at the backup job's minutes.** That is vzdump mounting each container's snapshot read-only to archive it — one line per container, nightly — and not a disk problem.
- **A container's Console shows `[EOF - dtach terminating]` and goes blank.** The container the console was attached to stopped or restarted — its Shutdown button, a reboot — and the session ended with it. Once the container shows running again, open **Console** afresh.

> [!NOTE]
> When a new failure teaches something, it goes here under its symptom — the build pages stay a build.
