---
title: Automations
subtitle: My Build — wiring the house to act on its own, starting with the leak that pays for everything
collection: My Build
order: 22
accent: emerald
---

The infrastructure is finished, and this is where the house starts doing things on its own. An automation is one sentence — *when* something happens, *then* do something — and this page builds a stack of them on the devices already onboarded — the dozen Third Reality leak sensors and the Aqara valve from the Zigbee mesh, the three Aqara U400 locks commissioned over Matter, and the Reolink doorbell and camera through Frigate — plus the ecobee thermostats it onboards itself (the Lutron Caséta lights already came online on the Home Assistant page), and the Google/Nest speakers for announcements, which join later on the Voice page. The showpiece is the first one — a leak trips, the main water shuts off, and you find out loudly — and it is the automation that earns every other page in this build.

> [!WARNING]
> Build the **water-leak** automation first, the day the valve is paired, before any convenience rule. It is the one that pays for the whole build. Everything else can wait. The valve-close and the critical iPhone push work the moment you save it; the spoken announcement depends on Piper text-to-speech and a Cast speaker, which you set up later on the Voice page of this build — until then that one step quietly does nothing, so build the rule now anyway.

## Learn the editor

### Open the automation editor
1. In Home Assistant at the pinned address, go to **Settings → Automations & scenes**.
2. Click **Create automation** (lower right).
3. Click **Create new automation**.

An empty automation is three sections that read like the sentence they are: **When** (the trigger — the event that starts things), **And if** (optional conditions — extra tests that must also be true), and **Then do** (the actions). Build visually if you like; this page shows each finished rule as text, which is what the top-right menu's **Edit in YAML** displays.

Finishing any rule is the same two clicks:
1. Click **Save**.
2. Name it in the dialog that appears — that name becomes the YAML's `alias`.
3. Click **Save** again.

> [!INPUT] ha-ip | Home Assistant IP | 192.168.1.51

> [!DETAILS] The three parts, a little deeper
> **Triggers** are events, and any one of several fires the rule. **Conditions** are gates checked *after* a trigger fires (only when home, only after dark); no conditions means the actions always run — which matters enormously for the leak rule below. **Actions** run in order: close a valve, lock a deadbolt, set a thermostat, push your phone, speak on a speaker. The **For** field on a state trigger is the quiet hero — the state must *hold* for the whole duration before the trigger fires, so a "door closed for 5 minutes" resets the moment someone reopens it.

## The one that matters

### Water leak — shut off the main and shout
The twelve **Third Reality 3RWS18BZ** leak sensors and the **Aqara Valve Controller T1** came online through Zigbee2MQTT, so they already exist as entities. This rule wires them together: any sensor goes wet, the valve closes the quarter-turn lever main, and you find out on every channel at once.

1. Open **Settings → Devices & services → Entities**.
2. Substitute your real `binary_sensor.*_leak` names — list **all twelve**.

```yaml
alias: Water leak — shut off the main and alert
triggers:
  - trigger: event
    event_type: state_changed
conditions:
  - condition: template
    value_template: >-
      {{ trigger.event.data.new_state is not none
         and trigger.event.data.new_state.state == 'on'
         and trigger.event.data.new_state.attributes.device_class == 'moisture'
         and (trigger.event.data.old_state is none or trigger.event.data.old_state.state != 'on') }}
actions:
  - action: switch.turn_off
    target: { entity_id: switch.main_water }
  - action: notify.mobile_app_naps_phone
    data:
      title: "💧 Water leak"
      message: "Leak at {{ trigger.event.data.new_state.name }} — main water shut off."
      data:
        push:
          interruption-level: critical
          sound: { name: default, critical: 1, volume: 1.0 }
  - action: tts.speak
    target: { entity_id: tts.piper }
    data:
      media_player_entity_id: media_player.kitchen_speaker
      message: "Water leak detected at {{ trigger.event.data.new_state.name }}. The main water has been shut off."
mode: parallel
```

Why it works, top to bottom:

- **The trigger** — watches every state change in the house.
- **The condition** — keeps only a **moisture**-class sensor turning `on` (wet), so all twelve leak sensors, and any you pair later, are covered without naming one.
- **The sensor's name, `trigger.event.data.new_state.name`** — carries *which* sensor into the alert, so the push and the spoken line both name the actual location.
- **The mode, `mode: parallel`** — lets two rooms alert at once.
- **The valve, first** — it closes before any notification, because the point is to stop water, not to ask permission.
- **The two alerts** — then fire in parallel: a **critical** push that reaches your iPhone wherever you are, and a `tts.speak` on a Google/Nest speaker so anyone home hears it out loud.
- **The voice** — the speech uses the **local Piper** TTS (text-to-speech) engine — installed as an app on the Home Assistant VM on the Voice page — rather than a cloud voice, so it still talks during the internet outage a burst pipe might cause.

> [!NOTE]
> The `notify.mobile_app_naps_phone` action exists only after the Home Assistant companion app — the one you installed and signed in on the Matter Locks page of this build — has been **opened on the iPhone and granted notification permission**. Two entity names then follow from the phone's name:
>
> - **The notify target, `notify.mobile_app_naps_phone`** — the app surfaces as `notify.mobile_app_` plus the phone's name, lower-cased and underscored. This build's phone is named *naps phone*, so that is its target.
> - **The presence tracker, `device_tracker.naps_phone`** — follows the same name.
>
> Read the exact target under **Settings → Tools → Actions** by typing `notify.mobile_app`; if yours differs, substitute it in every rule on this page. Without that permission the entity does not exist and will not autocomplete in the editor — and if you paste the YAML anyway, Home Assistant saves it but the notify step errors when it runs. Grant it before building this rule, since every automation on this page leans on it.

> [!NOTE]
> The spoken `tts.speak` step needs two things this build sets up later, on the Voice page:
>
> - **The Piper text-to-speech engine** — becomes the `tts.piper` entity.
> - **A Google/Nest Cast speaker** — added to Home Assistant as a `media_player.*` entity. Your Google/Nest speakers are not in Home Assistant just because they are on the network — the Voice page adds them through **Settings → Devices & services → Add integration → Google Cast** so they surface as `media_player.*` targets. A HomePod cannot be a target — Home Assistant cannot push audio to it.
>
> Until both exist, that one action fails silently while the valve-close and the critical push — the parts that actually matter — work from the moment you save. Build the rule the day the valve is paired; the spoken line starts working once you finish the Voice page.

> [!WARNING]
> **No presence, time, or guest-mode condition — on purpose.** The rule's only condition is the moisture filter above. A leak at 3 a.m. with everyone home, a leak while you are away, a leak during any "guest mode" — every one of them needs the water off. A safety action must never be suppressed by presence, time, or a toggle. Drive the valve straight off the raw sensors and resist the urge to be clever.

> [!DETAILS] The critical iOS notification recipe
> A plain notify respects silent mode, Focus, and Do Not Disturb — exactly the modes your phone is in at 3 a.m., which is exactly when a leak cannot wait. The iOS companion app honours a small `push` override that bypasses all of it, and it is the block any safety alert on this build should reuse:
>
> ```yaml
> data:
>   push:
>     interruption-level: critical
>     sound:
>       name: default
>       critical: 1
>       volume: 1.0
> ```
>
> `interruption-level: critical` pierces Focus and silent mode; `critical: 1` on the sound forces it to play at the `volume` you set regardless of the ringer switch. iOS asks permission to deliver critical alerts when the companion app first requests notification access — if you declined it there, the alert that matters most arrives silently, with no second prompt.
>
> If that happened, fix it:
>
> 1. Go to **Settings → Apps → Home Assistant → Notifications → Critical Alerts** on the iPhone.
>
> Reserve this for things that genuinely cannot wait — leak, smoke, a security trip — and your critical alerts stay credible.

> [!TIP]
> The T1 clamps onto the quarter-turn **lever** main. Test with a real clean-water trip on a sensor and confirm the valve rotates the lever **fully closed** — not just that the entity flips to `closed`. The Third Reality 3RSP019BZ smart plugs near the sensor clusters and the valve are what keep the Zigbee mesh reaching them; a leak alert that cannot hop back to the ZBT-2 coordinator is worthless.

### Carbon monoxide or smoke — the other alarm that cannot wait
The two **Sensereo MSC-1** alarms — **Furnace Alarm** at the furnace, **Kitchen Alarm** near the gas range — were commissioned over Thread on the Matter Locks page. Each sounds on its own regardless of this rule; what the rule adds is the same reach the leak rule has — a critical push and a spoken line — and one action the alarm itself cannot take: switching the furnace off, since the furnace is the most likely source of carbon monoxide in this house. The rule keys on the sensor *class*, as the leak rule does, so it covers both alarms, both hazards, and any alarm you add later, without naming one.

1. Open **Settings → Automations & scenes**.
2. Click **Create automation**, then **Create new automation**.
3. Open the ⋮ menu at the top right and choose **Edit in YAML**.
4. Paste the rule and **Save**:

```yaml
alias: Carbon monoxide or smoke — alert everyone
triggers:
  - trigger: event
    event_type: state_changed
conditions:
  - condition: template
    value_template: >-
      {{ trigger.event.data.new_state is not none
         and trigger.event.data.new_state.state == 'on'
         and trigger.event.data.new_state.attributes.device_class in ['carbon_monoxide', 'smoke']
         and (trigger.event.data.old_state is none or trigger.event.data.old_state.state != 'on') }}
actions:
  - if:
      - condition: template
        value_template: "{{ trigger.event.data.new_state.attributes.device_class == 'carbon_monoxide' }}"
    then:
      - action: climate.set_hvac_mode
        target: { entity_id: climate.downstairs }
        data: { hvac_mode: "off" }
  - action: notify.mobile_app_naps_phone
    data:
      title: "🚨 {{ 'Carbon monoxide' if trigger.event.data.new_state.attributes.device_class == 'carbon_monoxide' else 'Smoke' }}"
      message: "{{ trigger.event.data.new_state.name }} is alarming. Get everyone outside."
      data:
        push:
          interruption-level: critical
          sound: { name: default, critical: 1, volume: 1.0 }
  - action: tts.speak
    target: { entity_id: tts.piper }
    data:
      media_player_entity_id: media_player.kitchen_speaker
      message: "{{ 'Carbon monoxide' if trigger.event.data.new_state.attributes.device_class == 'carbon_monoxide' else 'Smoke' }} detected at {{ trigger.event.data.new_state.name }}. Get everyone outside."
mode: parallel
```

Why it works, part by part:

- **The trigger and condition** — the leak rule's shape: every state change in the house, kept only when a sensor of class `carbon_monoxide` or `smoke` turns `on`. Each Sensereo exposes one of each — `binary_sensor.furnace_alarm_smoke` and `binary_sensor.furnace_alarm_carbon_monoxide`, named after the device — alongside **Battery alert**, **Hardware fault**, **End of service** and **Muted** binary sensors, a **Sensitivity** select and a **Self-test** button.
- **The furnace, first, and only for CO** — the thermostat goes to `off`, which stops the burner; a smoke alarm leaves the heating alone. Turning it back on is a deliberate act for after the house has been checked, not an automation.
- **The two alerts** — the critical push pierces silent mode and Focus like the leak rule's, and the spoken line goes out on the kitchen speaker through the local Piper voice.
- **No presence, time, or guest-mode condition** — a safety rule, with the same reasoning as the leak rule's warning above.

The Sensereo shows the CO level as a number on its own screen, and may hand that number to Home Assistant as well — the reason it was chosen over a plain alarm, since a furnace that begins leaking drifts from zero over weeks, long before any alarm would sound. Whether the number reaches Home Assistant is the one thing two owners report differently: one sees a ppm sensor per unit, the other reports that the unit sends no value at rest, so no sensor appears and the reading lives only on the screen and in Apple Home. Look before building the second rule:

5. Open **Settings → Devices & services → Entities** and search `carbon monoxide`. Beside each unit's **Carbon monoxide** binary sensor, look for a **Carbon monoxide** *sensor* with a ppm value — `sensor.furnace_alarm_carbon_monoxide` and `sensor.kitchen_alarm_carbon_monoxide`. If neither exists, the number stays on the units' screens and the rest of this step is skipped; if they do, carry on.
6. Create a second automation the same way and paste:

```yaml
alias: Carbon monoxide — creeping level
triggers:
  - trigger: numeric_state
    entity_id:
      - sensor.furnace_alarm_carbon_monoxide
      - sensor.kitchen_alarm_carbon_monoxide
    above: 25
    for: "00:10:00"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "CO rising"
      message: "{{ trigger.to_state.name }} has read over 25 ppm for ten minutes — {{ trigger.to_state.state }} ppm now. Check the furnace and ventilate."
mode: parallel
```

7. On the **Kitchen Alarm** device page, set its **Sensitivity** select, `select.kitchen_alarm_sensitivity`, to **Low** — the maker's own advice for a kitchen, where the smoke sensor would otherwise read a seared steak as a fire; the CO side is unaffected.

> [!NOTE]
> Why 25 ppm for ten minutes: the alarm itself cannot sound below 30 ppm by design, and a healthy house reads 0. A sustained reading in the twenties is a furnace or range worth looking at that week, not a reason to leave the house — so this one is an ordinary push, no siren, no critical override. Both alarms also carry a **Self-test** button on their device pages, `button.furnace_alarm_self_test` and `button.kitchen_alarm_self_test`, which sounds the siren; the Maintenance page's monthly pass presses it. Two identical units paired without names come up as *Sensereo MS1 Smoke Alarm* with `_2` on the second one's entities, which is why the Matter Locks page has you name them at pairing.
The leak rule has one silent failure mode: a sensor whose battery died months ago reports nothing, so a real leak never trips it and the valve never closes. The rule looks fine in the list and protects nothing. The fix is a once-a-morning sweep that watches the watchers — every battery entity in the house, with no per-device setup, so the twelve sensors, the valve, and the three locks are all covered, plus anything you add next year.

```yaml
alias: Low battery sweep
triggers:
  - trigger: time
    at: "09:00:00"
conditions:
  - condition: template
    value_template: >-
      {{ states.sensor
         | selectattr('attributes.device_class', 'eq', 'battery')
         | selectattr('state', 'is_number')
         | map(attribute='state') | map('float')
         | select('lt', 20) | list | count > 0 }}
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "🔋 Low battery"
      message: >-
        {% set low = namespace(names=[]) %}
        {% for s in states.sensor
           | selectattr('attributes.device_class', 'eq', 'battery')
           | selectattr('state', 'is_number') %}
        {% if s.state | float < 20 %}
        {% set low.names = low.names + [s.name] %}
        {% endif %}
        {% endfor %}
        {{ low.names | join(', ') }}
```

It walks every sensor with a `battery` device class, keeps the ones under 20%, and only notifies if the list is non-empty — naming each low device so you know which coin cell to buy. The `float` conversions are load-bearing: an entity's state is always text in a template, and comparing text against the number 20 throws a template error instead of filtering. An ordinary push is right here; it is a chore reminder, not an emergency.

> [!TIP]
> A dead battery on a convenience sensor is an annoyance; a dead battery on a leak sensor quietly switches off the most important automation you own. Give the **leak sensors specifically** more runway: clone the sweep as a second automation whose templates list just the twelve leak-sensor battery entities (swap the `device_class` filter for their `entity_id`s) with the threshold raised to 40, so the warning on those arrives with months to spare.

### Two more guards for the leak net
A sensor that drops off the Zigbee mesh reads `unavailable`, not "low battery" — the sweep above never sees it, and the leak rule silently loses a room. This rule catches any moisture sensor that has been unreachable for an hour, by device class, so it covers all twelve without naming them:

```yaml
alias: Leak sensor offline
triggers:
  - trigger: template
    value_template: >-
      {{ states.binary_sensor | selectattr('attributes.device_class', 'eq', 'moisture')
         | selectattr('state', 'eq', 'unavailable') | list | count > 0 }}
    for: "01:00:00"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "Leak sensor offline"
      message: >-
        {{ states.binary_sensor | selectattr('attributes.device_class', 'eq', 'moisture')
           | selectattr('state', 'eq', 'unavailable') | map(attribute='name') | join(', ') }} — the leak rule cannot see it.
mode: single
```

A motorised valve that never moves can seize, and the first time it is asked to close for real is the wrong time to find out. Once a month, at a quiet hour, close and reopen it:

```yaml
alias: Exercise the water valve monthly
triggers:
  - trigger: time
    at: "10:00:00"
conditions:
  - condition: template
    value_template: "{{ now().day == 1 }}"
  - condition: state
    entity_id: switch.main_water
    state: "on"
actions:
  - action: switch.turn_off
    target: { entity_id: switch.main_water }
  - delay: "00:00:30"
  - action: switch.turn_on
    target: { entity_id: switch.main_water }
  - action: notify.mobile_app_naps_phone
    data:
      message: "Main water valve exercised — closed and reopened. If the pressure seems off today, check the valve."
mode: single
```

## Doors and presence

### Auto-lock the U400s and notify on unlock
The three **Aqara U400** deadbolts were commissioned directly into Home Assistant over Matter (per the Matter Locks page), so each surfaces as a `lock.*` entity. None of the three doors has a contact sensor — the build's only one is on the sliding glass door, which has no lock to drive — so these rules trigger off the lock's *own* reported state instead of an external sensor. Three patterns per lock.

First, auto-lock a few minutes after the lock is opened — trigger on the lock holding `unlocked` for a few minutes, then re-lock it. This stands in for a door-closed sensor: if the deadbolt is left open, it secures itself.

```yaml
alias: Auto-lock any door
triggers:
  - trigger: state
    entity_id:
      - lock.front_door
      - lock.carport_door
      - lock.basement_door
    to: "unlocked"
    for: "00:05:00"
actions:
  - action: lock.lock
    target:
      entity_id: "{{ trigger.entity_id }}"
mode: parallel
```

Second, notify the moment a lock goes to `unlocked`, so an unexpected unlock reaches your phone right away:

```yaml
alias: Door unlocked
triggers:
  - trigger: state
    entity_id:
      - lock.front_door
      - lock.carport_door
      - lock.basement_door
    to: "unlocked"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      message: "{{ trigger.to_state.name }} unlocked."
mode: parallel
```

Third, a longer left-unlocked reminder — the same `unlocked` trigger held for, say, ten minutes, paired with a push so you get nudged (or just let the auto-lock above handle it silently). Pick whichever fits each door:

```yaml
alias: Door left unlocked
triggers:
  - trigger: state
    entity_id:
      - lock.front_door
      - lock.carport_door
      - lock.basement_door
    to: "unlocked"
    for: "00:10:00"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      message: "{{ trigger.to_state.name }} has been unlocked for 10 minutes."
mode: parallel
```

All three doors sit in every trigger, and `trigger.entity_id` and `trigger.to_state.name` let one rule serve whichever door fired — `mode: parallel` lets two doors run their own timers at the same time.

> [!TIP]
> If you later add a door/window **contact sensor** and pair it (the same way you joined the leak sensors), you can swap the auto-lock trigger to fire on the *door* closing and holding (`binary_sensor.front_door_contact` reading `off` `for: "00:05:00"`) for a more natural "lock after the door is shut" behaviour. An Aqara contact on the **Zigbee** mesh is the safe choice, since Zigbee already has mains-powered routers here; IKEA's **MYGGBETT** at $8 is the cheaper option, now that the Thread mesh has routers of its own. The build's one MYGGBETT watches the sliding door, not a locked one, so the lock-state version above is the default.

### Watch the locks the way the storm taught
A power blip has a lock-specific aftermath this build has now lived through: Home Assistant comes back, the Matter subscription does not, and a lock sits there showing **connected** while commands time out — invisible until someone tries the door from an airport. Two watchdogs cover both shapes of the failure.

The restart watchdog fires whenever Home Assistant starts — which is exactly when subscriptions go stale — and lands the nudge when a thirty-second check is actually worth doing:

```yaml
alias: Restart watchdog — check the locks
triggers:
  - trigger: homeassistant
    event: start
actions:
  - delay: "00:03:00"
  - action: notify.mobile_app_naps_phone
    data:
      title: Home Assistant restarted
      message: >-
        If this follows a power blip, open each lock in the app and confirm a
        live status — a stale lock still shows connected but times out.
        Fix: Settings → Devices & Services → Matter → Reload.
mode: single
```

The offline watchdog covers the honest failure, where a lock drops off outright:

```yaml
alias: Lock offline for 10 minutes
triggers:
  - trigger: state
    entity_id:
      - lock.front_door
      - lock.carport_door
      - lock.basement_door
    to: unavailable
    for: "00:10:00"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "Lock offline: {{ trigger.to_state.attributes.friendly_name }}"
      message: Unavailable for 10 minutes. Matter → Reload usually revives it; the keypad works regardless.
mode: parallel
```

`mode: parallel` lets two doors alert independently instead of the second swallowing the first. The honest limit, stated plainly: the offline watchdog cannot see the connected-but-stale mode — that entity never reads unavailable — which is why the restart watchdog exists; power events are that mode's known trigger. The outage itself already has a voice from the UPS & Safe Shutdown page; these two cover its aftermath. And through all of it, the keypads never depended on Home Assistant — the codes live in the locks.

### Know within seconds when Frigate dies
Frigate's own docs make this one easy: the broker publishes `offline` on `frigate/available` automatically — an MQTT last-will — the instant Frigate disconnects unexpectedly, while a deliberate stop or restart publishes `stopped`. So the rule keys on the topic itself, cannot mistake a Save & Restart for a crash, and fires faster than any monitor's polling interval:

```yaml
alias: Frigate went down
triggers:
  - trigger: mqtt
    topic: frigate/available
    payload: "offline"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "📹 Frigate crashed"
      message: >-
        Frigate dropped off MQTT at {{ now().strftime('%H:%M') }} and is restarting itself.
        If this repeats, check journalctl -u frigate for oom-kill — the When Something Breaks page has the ladder.
mode: queued
```

This build learned the need the hard way: Frigate was being killed and restarted every three days for two weeks, and nothing said a word.

### Give the power outage a voice
The UPS & Safe Shutdown page taught NUT to shut the server down cleanly; this tells your phone the moment the house loses power, and again when it comes back.

1. Open **Settings → Devices & services → NUT** and find the **Status Data** entity — its ID should read `sensor.cyberpower_status_data`; if yours differs, use that name below.
2. Paste the rule:

```yaml
alias: Power — on battery and restored
triggers:
  - trigger: template
    value_template: "{{ 'OB' in states('sensor.cyberpower_status_data') }}"
    id: on_battery
  - trigger: template
    value_template: "{{ 'OL' in states('sensor.cyberpower_status_data') }}"
    id: restored
actions:
  - choose:
      - conditions: "{{ trigger.id == 'on_battery' }}"
        sequence:
          - action: notify.mobile_app_naps_phone
            data:
              title: "⚡ Power out"
              message: "The UPS is on battery. NUT shuts the server down cleanly if it runs low."
              data:
                push:
                  interruption-level: time-sensitive
      - conditions: "{{ trigger.id == 'restored' }}"
        sequence:
          - action: notify.mobile_app_naps_phone
            data:
              message: "Power restored — the UPS is back on line power."
mode: queued
```

> [!NOTE]
> A short blip sends both messages a few seconds apart, which is exactly the record you want. If an outage runs long enough for NUT to shut the server down, "restored" never sends — Home Assistant boots back up already on line power, so there is no transition to catch; the restart watchdog above is the nudge that arrives instead.

### Onboard the thermostats
The presence rules below reach for `climate.*` and `light.*` entities. The Caséta `light.*` entities already exist — you added the Lutron Caséta bridge back on the Home Assistant & Zigbee2MQTT page. The one integration still missing is the **ecobee thermostats**, so add it here — **Settings → Devices & services → Add integration → ecobee**, then its dialog field by field:

- **API key** → **leave it blank**. The field still appears, but since Home Assistant 2026.3 no developer key is needed
- **Username / Password** → your ecobee account's — a cloud integration, so the account must actually work
- **6-digit authenticator code** → only if the account has MFA enabled; authenticator-app codes are the only kind the integration supports

Then note the two `climate.*` entity names it creates (the rules below use `climate.downstairs`; substitute your real names). The Caséta dimmers are already `light.*` entities from that earlier step, ready for the presence rules here and the scenes at the end of this page.

### Name the sliding door sensor
The **MYGGBETT** on the sliding glass door is the build's one contact sensor. The three deadbolt doors report through their locks, but the slider has no smart hardware and cannot be locked or closed remotely, so this sensor is the only way Home Assistant knows it is open. Every rule on this page that watches it uses one entity id, `binary_sensor.sliding_door`. Home Assistant named the entity after the device when you paired it — on this build the device is *Sliding Door Alarm*, so the entity came out as `binary_sensor.sliding_door_alarm_door` — so give it the id the rules expect, once:

1. In Home Assistant, go to **Settings → Devices & services** and open the **Entities** tab.
2. Search for `Sliding Door` and click the **Door** entity.
3. Click the gear icon at the top of the dialog.
4. **Entity ID** → `binary_sensor.sliding_door`.
5. Click **Update**.

It reads `on` while the door is open. The rules that watch it sit with the others of their kind further down:

- **Everybody left**, under *Presence* — a push when the house empties with the door open.
- **Goodnight lockdown**, under *The house at night and away* — a push at 10:30 p.m. if it is still open.
- **Away — door or window opened**, in the same section — a critical alert when it opens with nobody home.
- **Door left open**, in the same section — a push once it has stood open ten minutes.
- **Pause HVAC on open window**, the optional rule under *ecobee setback* — turns the downstairs system off while it stands open.

### Presence — everybody left, somebody home
The companion app on each iPhone hands you a **device tracker** for free. So far only one phone has the app — the iPhone from the Matter Locks page.

1. Have the second person install the **Home Assistant companion app** on their iPhone.
2. Have them sign in — ideally as their own user, created under **Settings → People** — and their tracker appears too.
3. Find both trackers under **Entities** (search "tracker"); each reads `home` or `not_home` and is the most reliable presence signal a home network has.

Build two mirror-image rules. Everybody-left triggers when *either* phone leaves, but the **conditions require both** to read `not_home` before acting, so the house only goes to away-mode when it is actually empty:

```yaml
alias: Everybody left
triggers:
  - trigger: state
    entity_id: [device_tracker.naps_phone, device_tracker.partner_iphone]
    to: "not_home"
conditions:
  - condition: state
    entity_id: device_tracker.naps_phone
    state: "not_home"
  - condition: state
    entity_id: device_tracker.partner_iphone
    state: "not_home"
actions:
  - action: light.turn_off
    target: { entity_id: all }
  - action: lock.lock
    target: { entity_id: [lock.carport_door, lock.front_door, lock.basement_door] }
  - action: climate.set_temperature
    target: { entity_id: climate.downstairs }
    data: { temperature: 62 }
  - if:
      - condition: state
        entity_id: binary_sensor.sliding_door
        state: "on"
    then:
      - action: notify.mobile_app_naps_phone
        data:
          message: "Sliding door is open and nobody is home."
```

The last block is the sliding door's. The three deadbolts lock themselves on the line above, but the slider cannot be closed remotely, so the only useful action is to tell you before you are too far away to turn around.

Coming home is the easy half — no conditions needed.

```yaml
alias: Somebody home
triggers:
  - trigger: state
    entity_id: [device_tracker.naps_phone, device_tracker.partner_iphone]
    to: "home"
actions:
  - action: light.turn_on
    target: { entity_id: light.entryway }
  - action: climate.set_temperature
    target: { entity_id: climate.downstairs }
    data: { temperature: 70 }
mode: single
```

> [!NOTE]
> Both numbers are **Fahrenheit** — this install runs US units, so `temperature:` values are °F (a °C-configured install would use 17 and 21; a Celsius value on this one would clamp the thermostat to its floor).

### The house at night and away
Four rules that use the contacts, locks, and presence the pages above already set up. Bedtime locks every door and reports anything still open:

```yaml
alias: Goodnight lockdown
triggers:
  - trigger: time
    at: "22:30:00"
actions:
  - action: lock.lock
    target:
      entity_id: [lock.front_door, lock.carport_door, lock.basement_door]
  - if:
      - condition: state
        entity_id: binary_sensor.sliding_door
        state: "on"
    then:
      - action: notify.mobile_app_naps_phone
        data:
          title: "Still open at bedtime"
          message: "The sliding door is still open."
mode: single
```

With nobody home, any door or window opening — or any lock unlocking — is worth a critical alert, the same interruption level the leak rule uses. Guest mode is the off-switch for the evening a friend is house-sitting:

```yaml
alias: Away — door or window opened
triggers:
  - trigger: state
    entity_id: binary_sensor.sliding_door
    to: "on"
  - trigger: state
    entity_id: [lock.front_door, lock.carport_door, lock.basement_door]
    to: "unlocked"
conditions:
  - condition: state
    entity_id: device_tracker.naps_phone
    state: "not_home"
  - condition: state
    entity_id: device_tracker.partner_iphone
    state: "not_home"
  - condition: state
    entity_id: input_boolean.guest_mode
    state: "off"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "🚨 Nobody home"
      message: "{{ trigger.to_state.name }} — {{ trigger.to_state.state }}."
      data:
        push:
          interruption-level: critical
          sound: { name: default, critical: 1, volume: 1.0 }
mode: parallel
```

A door left open is a quieter problem — conditioned air leaving, or a door nobody remembers opening:

```yaml
alias: Door left open
triggers:
  - trigger: state
    entity_id: binary_sensor.sliding_door
    to: "on"
    for: "00:10:00"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      message: "{{ trigger.to_state.name }} has been open for 10 minutes."
mode: parallel
```

And the doorbell, which the Reolink integration exposes as a visitor sensor, reaches both your phone and the kitchen:

```yaml
alias: Doorbell pressed
triggers:
  - trigger: state
    entity_id: binary_sensor.front_doorbell_visitor
    to: "on"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "🔔 Front door"
      message: "Someone pressed the doorbell."
  - action: tts.speak
    target: { entity_id: tts.piper }
    data:
      media_player_entity_id: media_player.kitchen_speaker
      message: "Someone is at the front door."
mode: single
```

## Comfort and awareness

### ecobee setback and an optional open-window pause
The presence pair above already nudges the **two ecobees** through `climate.set_temperature` on their `climate.*` entities — point them at the upstairs and downstairs entities the ecobee integration created when you added it before the presence rules. That setback alone is the comfort-and-savings win this build ships with.

> [!NOTE]
> **Optional.** A money-saving extra is pausing a system when a door is open, so you are not heating the street. The build's one contact sensor is the **MYGGBETT** on the sliding glass door, which is the opening most likely to be left ajar, so point the rule at that. For windows as well, add more contacts — an Aqara contact on the **Zigbee** mesh or another MYGGBETT on Thread, whichever mesh reaches that room — and rename each to something like `binary_sensor.living_room_window`. Trigger on it holding open and turn the mode off:
>
> ```yaml
> alias: Pause HVAC on open window
> triggers:
>   - trigger: state
>     entity_id: binary_sensor.sliding_door
>     to: "on"
>     for: "00:02:00"
> actions:
>   - action: climate.set_hvac_mode
>     target: { entity_id: climate.downstairs }
>     data: { hvac_mode: "off" }
> ```
>
> A contact sensor reads `on` when open — that is what the trigger matches. Pair it with the mirror automation — door closed, set the mode back to `heat` or `cool` — and the two-minute **For** keeps a quick airing-out from cycling the furnace.

### Frigate person alerts
The **Reolink doorbell**, the **RLC-510WA**, and the five **EmpireTech cameras** run through Frigate with detection on the 1080 Ti. The Frigate integration gives you a quick `binary_sensor.*_person_occupancy` per camera, which is fine for switching a porch light — but for a *notification* build the graduate version that triggers on the **`frigate/events`** MQTT (MQ Telemetry Transport) topic. It fires on Frigate's considered judgement rather than its fast first guess, and each event carries its own `id`, which Frigate turns into a permanent snapshot URL — so the push shows the exact frame that fired, not a live view of an empty driveway three seconds later. Frigate already shares Mosquitto with Zigbee2MQTT, so Home Assistant is listening on this topic.

```yaml
triggers:
  - trigger: mqtt
    topic: frigate/events
conditions:
  - condition: template
    value_template: "{{ trigger.payload_json['type'] == 'new' }}"
  - condition: template
    value_template: "{{ trigger.payload_json['after']['label'] == 'person' }}"
actions:
  - action: notify.mobile_app_naps_phone
    data:
      title: "Frigate"
      message: >-
        {{ trigger.payload_json['after']['label'] | title }} seen on
        {{ trigger.payload_json['after']['camera'] }}
      data:
        image: >-
          /api/frigate/notifications/{{ trigger.payload_json['after']['id'] }}/snapshot.jpg
```

The rule, part by part:

- **The first condition** — keeps you to `type: new`, so one person walking through does not notify you for every frame.
- **The second condition** — filters to the label you care about.
- **The `image` line** — the subtle one: the picture is downloaded by **the phone**, not by Home Assistant — so a Frigate address would fail twice on this build (the firewall fence admits only HA and Kuma to port 5000, and a LAN IP is unreachable when you are away). The Frigate integration publishes a notification proxy on Home Assistant itself for exactly this, and the **relative** path above resolves against whatever address the phone reached HA on — which works at home and over the tailnet alike.
- **The same proxy's other files, `/thumbnail.jpg` and `/clip.mp4`** — it also serves these per event id, if you ever want the smaller image or the video in a tap-through.

> [!INPUT] frigate-ip | Frigate container IP | 192.168.1.52

> [!NOTE]
> A doorbell **press** is separate from person detection — intentional, and free of false alarms. But the press entity is **not** created by the go2rtc/Frigate setup from the Cameras page: that gives you a video feed and person detection, not the button's own entity. To get the press entity you must add the **Reolink Home Assistant integration** — the extra connection the Cameras page flagged as a possible dropout risk, so add it carefully and watch the Frigate logs after:
>
> 1. Go to **Settings → Devices & services → Add integration → Reolink**.
> 2. Fill in its dialog: **Host** → `192.168.1.70`, the doorbell's **Username**, and its **Password**.
>
> Once it is in, the ring surfaces as a **"Visitor" binary sensor**, and the trigger is the same shape as everything else on this page:
>
> - **The press entity, `binary_sensor.front_doorbell_visitor`** — something like that; the integration exposes the press this way, not as an `event` entity. Confirm the exact entity name under **Entities** before you reference it.
> - **The trigger, `trigger: state`** — on that sensor, with `to: "on"`.
>
> If a press ever lands seconds late, know the delivery ladder: the integration prefers TCP push, then ONVIF push, then long polling, then plain 5-second polling — and Reolink hardware cannot push ONVIF events to an HTTPS address, one more reason HA stays plain HTTP inside the LAN. Many people wire both: soft awareness on approach, the full announcement on the actual ring. The speaker-on-doorbell announcement is the worked example in the next callout below — reuse that pattern with this trigger.

> [!DETAILS] Make a speaker greet a visitor
> The same trigger can drive an announcement alongside the push. Home Assistant can only push audio to a media player it controls, which on this build means a **Google/Nest (Cast)** speaker added via **Settings → Devices & services → Add integration → Google Cast** so it surfaces as a `media_player.*` entity — the HomePod mini cannot be a target. This relies on the same Piper engine and Cast speaker the leak rule's spoken line does, both set up on the Voice page later in this build. Set the volume first as a kindness to a late-night visitor, then speak with the local Piper voice so it still announces if the internet is down:
>
> ```yaml
> actions:
>   - action: media_player.volume_set
>     target: { entity_id: media_player.kitchen_speaker }
>     data: { volume_level: 0.4 }
>   - action: tts.speak
>     target: { entity_id: tts.piper }
>     data:
>       media_player_entity_id: media_player.kitchen_speaker
>       message: "Someone is at the front door."
> ```
>
> Prefer a simple ding over a spoken line? Swap the `tts.speak` action for `media_player.play_media`, pointing `media_content_id` at a sound file you dropped in Home Assistant's `config/media` folder:
>
> ```yaml
>   - action: media_player.play_media
>     target: { entity_id: media_player.kitchen_speaker }
>     data:
>       media_content_id: media-source://media_source/local/doorbell.mp3
>       media_content_type: music
> ```

### Switch the kitchen camera's profile with the sun
The kitchen's LED strips put dark bands scrolling up the kitchen turret's evening recordings. The Cameras page gives that camera a Night profile with a slow shutter that clears them, and this rule moves the camera onto it at sunset and back to Day at sunrise. The sun is the trigger on purpose, not the strips: strips left on by accident in daylight would switch the camera to the slow shutter and wash the picture out.

The camera takes the switch as a web command, proven here from the Mac on 2026-12-21. This firmware wants the newer form of it: a mode number and the profile's name. Three things have to be in place first, all on the Cameras page:

- **CGI** is on for the kitchen turret, under **Network Settings → Basic Services**.
- **The Night profile** holds the slow shutter.
- **Time Plan Settings** on the camera stay on Day.

Home Assistant sends web commands from its `configuration.yaml` file, which this build has not touched until now. Install the editor for it, in **Home Assistant**:

1. Go to **Settings → Apps → Install app**.
2. Open **File editor** and click **Install**.
3. On its **Info** tab, click **Start**.
4. Click **Open Web UI**.

Give Home Assistant the camera's password, in the **File editor**:

5. Click the folder icon at the top left and open `secrets.yaml`.
6. Add this line at the end, swapping `TURRET-PASS` for the turrets' shared admin password and keeping the quotes:

```yaml
turret_password: 'TURRET-PASS'
```

7. Click the save icon.

Define the two commands:

8. Click the folder icon and open `configuration.yaml`.
9. Add this block at the end:

```yaml
rest_command:
  kitchen_turret_night:
    url: "http://192.168.1.76/cgi-bin/configManager.cgi?action=setConfig&VideoInMode[0].Mode=4&VideoInMode[0].ConfigEx=Night"
    authentication: digest
    username: admin
    password: !secret turret_password
    skip_url_encoding: true
  kitchen_turret_day:
    url: "http://192.168.1.76/cgi-bin/configManager.cgi?action=setConfig&VideoInMode[0].Mode=3&VideoInMode[0].ConfigEx=Day"
    authentication: digest
    username: admin
    password: !secret turret_password
    skip_url_encoding: true
```

10. Click the save icon.
11. Go to **Settings → Tools → YAML** and click **Check configuration**. It must come back valid before the next step.
12. Go to **Settings → System**, click the power icon at the top right, then **Restart Home Assistant**, then **Restart**.

Prove both commands before automating them, with the kitchen turret's live view open in Frigate:

13. Go to **Settings → Tools → Actions**.
14. Type `rest_command.kitchen_turret_night` and click **Perform action**. The picture changes to the Night profile within a few seconds — washed out by day, clean of bands after dark.
15. Type `rest_command.kitchen_turret_day` and click **Perform action**. The picture returns to normal.

Then the rule, pasted through **Edit in YAML** like the others on this page:

```yaml
alias: Kitchen camera — night profile with the sun
triggers:
  - trigger: sun
    event: sunset
    id: night
  - trigger: sun
    event: sunrise
    id: day
  - trigger: homeassistant
    event: start
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: night
        sequence:
          - action: rest_command.kitchen_turret_night
      - conditions:
          - condition: trigger
            id: day
        sequence:
          - action: rest_command.kitchen_turret_day
    default:
      - if:
          - condition: state
            entity_id: sun.sun
            state: below_horizon
        then:
          - action: rest_command.kitchen_turret_night
        else:
          - action: rest_command.kitchen_turret_day
mode: single
```

What each part is for:

- **`authentication: digest`** — the login style these cameras use. Without it the camera refuses the command.
- **`skip_url_encoding: true`** — sends the square brackets in the address as they are, which is how the camera expects them.
- **The two mode numbers** — mode 4 with Night is what switched this camera to Night, and mode 3 with Day is what put it back the way it was found. The camera answered `OK` to both.
- **The start trigger** — if the server is down at sunset or sunrise, Home Assistant sets the right profile when it comes back, by where the sun is.
- **The single quotes in `secrets.yaml`** — they let the password hold any character except a single quote of its own.

> [!NOTE]
> If the kitchen is still bright enough at sunset to wash out, give the sunset trigger an `offset`, the way the shades rule below does: `offset: "00:20:00"` switches twenty minutes after sunset.

## Motorized shades

Every shade in this build is a **SmartWings** — most **PoE** (wired), a few **battery**. Both are Matter under the hood, so Home Assistant sees one uniform set of `cover` entities: identical open/close/set-position controls whether the motor is wired or battery.

### Two SmartWings flavours, one control surface — and nothing to lock down
Unlike a camera — which must be an IP device and usually drags a cloud along — a shade sends only tiny commands, so it rides **Matter**, which is local by design: Home Assistant drives it directly with no cloud to phone home to and nothing to isolate. SmartWings sells that Matter in two forms you mix freely:

- **PoE "Matter over Ethernet"** — the pick for most windows. Power *and* Matter control down one Cat6 run, no batteries. It is a wired IP device on your flat LAN.
- **Battery "Matter over Thread"** — for the few windows where pulling a cable is not worth it. Same Matter, carried wirelessly over the Thread mesh.

Either way, every motor commissions into the *same* Home Assistant Matter controller and lands as an identical `cover` entity, so a mixed PoE-and-battery fleet is one set of shades in HA.

> [!NOTE]
> **The PoE Matter shades are the exception to the camera lockdown rule.** They *are* IP devices on your flat LAN, but Matter is local — Home Assistant drives them with no cloud, so they need no internet lockdown. Belt-and-suspenders, you *can* give one a static IP with a blank gateway and it keeps working; optional, not required. Do keep them on the **same flat subnet** as Home Assistant — Matter over Ethernet finds its controller by mDNS, which does not cross subnets.

> [!NOTE]
> **The battery (Thread) shades ride the Thread mesh, not the wired LAN** — so they lean on **Home Assistant's own OpenThread Border Router** (the second ZBT-2 you stood up on the Matter Locks page), the same one carrying the locks. A battery Matter shade is a low-power *sleepy end-device* that does not repeat the mesh, and a single border router does not blanket a house — so keep the battery shades within solid range of the radio, or add a mains-powered Thread router near a far one. A HomePod added later becomes a second border router and helps. Most of your shades are PoE (wired, no Thread), so the Thread footprint stays light.

### Split the PoE shades and cameras across the two switches
PoE shades and PoE cameras both pull from the switch, so divide them by what each needs:

- **PoE cameras → the managed 8-port GS308EPP**, whose per-port PoE control lets you power-cycle a frozen camera from software (or from an HA automation).
- **PoE shades → the 24-port VIMIN VM-GS2420P** (26 ports: 24 PoE + 2 gigabit uplinks — the router feeds one uplink, the GS308EPP hangs off the other). Its **320 W** budget is almost entirely the shades', since the cameras sit on the other switch. Each shade is one port plus one Cat6 run to the window, punched down on the patch panel and patched across.

A motor draws almost nothing idle and only a modest amount while moving, so 320 W covers a whole house of shades. The one time you near the budget is a scene that moves *every* shade at once — with many shades, stagger the close-all below into small groups a second apart so the motors never all peak together.

### Run one Cat6 to each PoE shade
Every PoE shade needs its **own Cat6 run** back to the switch.

1. Join the motor's short **7.5-inch (19 cm) Ethernet pigtail** to the in-wall cable with a **Cat6A inline coupler**.
2. Plan the **cable exit before the drywall closes**: **inside-mount** shades bring it out at the **head jamb**, **outside-mount** shades out the **rear of the motor cover**.
3. Give each shade a dedicated run (a dual shade needs two); two motors *can* share one run through an Ethernet splitter, but a run per shade is cleaner.
4. Terminate every run on the 48-port patch panel.
5. Patch each one across to the 24-port switch.

> [!NOTE]
> The motor is **802.3af/at** and draws about **5 W** (120–150 µA idle) over runs up to **100 m (328 ft)**, which is why a whole house of them barely dents the 320 W budget. SmartWings ships a full PoE wiring guide with the shades; this matches it.

### Onboard the shades
Both kinds land as `cover.*` entities, commissioned straight into Home Assistant's Matter controller — no Apple Home, no vendor app. The remote is untouched by any of it: its pairing lives in the motor on SmartWings' own radio, pairing mode is not a reset, and afterwards the remote and Home Assistant drive the same motor side by side, with a move from the remote showing in Home Assistant a moment later. A motor only advertises itself for pairing while it is in **pairing mode**: a shade that has been running from its remote is silent, and Home Assistant's search finds nothing until the motor is woken. At the shade first:

1. For a PoE shade, patch its run across to the 24-port switch and watch the motor's light — ten green flashes mean the switch is talking to it, and that is the network side done before any pairing.
2. Set the shade's upper and lower limits with the remote, if that is not done yet — SmartWings' rule is limits first, then smart pairing; red and green flashing alternately means they are missing.
3. Put the motor into pairing mode using the remote, which also clears any Matter pairing the motor already holds — its links to controllers such as Home Assistant, never its pairing with the remote itself, which stays — with the remote's back cover off and the shade's channel showing, press **SETTING (P)**: the motor jogs once.
4. Press **UP**: it jogs once.
5. Press **SETTING (P)** again: the red light comes on. Give the motor a minute or two before the phone starts looking.

> [!NOTE]
> Holding the motor head's **P** button for six seconds — on a PoE motor it sits beside the USB-C socket — and releasing after the **second** jog opens the same window without clearing anything, and is fine for a shade fresh from the box. It is the wrong tool after an add that failed partway: a failed attempt can leave this Home Assistant's own credential on the motor, and every later try then ends with `already commissioned into this fabric` in the Matter Server's log, however the phone words it. The remote sequence above clears that, with the limits and the remote's own pairing intact — SmartWings calls it the Matter pairing reset. Released after the first jog, the P button has done nothing at all, which is the other way an add searches for a few minutes and then fails.

Then, within a few minutes, in the **Home Assistant companion app**:

1. Go to **Settings → Devices & services → Matter**.
2. Tap **Add device**.
3. Choose **"No, it's new."**
4. Scan the shade's QR pairing code — on the bottom bar, or on top of the valance (**More options…** takes a typed code instead).
5. Confirm **Add to Home Assistant**.
6. Give each PoE shade a **DHCP reservation** so its address never moves — on the router at `http://192.168.1.1`: **Advanced → Network Settings → IPv4 Address Distribution → Connection List**, find the shade's row, click its pencil, tick **Static IP**, and click **Apply**. Keep the address it already has: this router only reserves addresses inside its pool.

> [!NOTE]
> A PoE shade lands as a single `cover` entity — the battery ones add a battery sensor, the wired ones do not. If the add ends in **Accessory Not Found** with the motor's red light still on, SmartWings' PoE guide says to move the shade to a different port on the switch and try again.

> [!NOTE]
> **Add integration → Matter** is only the one-time server setup, done back on the Matter Locks page — it dead-ends on an already-configured integration. A **PoE (Ethernet) shade** joins over the wired LAN; a **battery (Thread) shade** joins over Home Assistant's OpenThread Border Router — the phone's Bluetooth does the handshake and hands over the Thread credentials, exactly like the locks. That means the phone must hold this network's credentials: the Matter Locks page's **Send credentials** step. A phone that commissioned the locks already has them.

### Pair or unpair a shade and a remote channel
The remote's pairings are a separate layer from Matter, kept in the motor, and one move does both jobs: on a channel that already drives the motor it removes the motor from that channel, and on a channel that does not it adds it. From the motor maker's remote guide:

1. Press any button to wake the remote, then within ten seconds press **‹** or **›** until the channel you want shows.
2. Press and hold the motor head's **P** button for about two seconds, until the motor jogs **once** — the short hold, which is the remote's pairing mode, not the six-second Matter one.
3. Within ten seconds, press and hold **STOP** for two seconds — the motor jogs **twice**, and the channel now drives the motor if it did not, or no longer does if it did.

The **Helix dial remote** pairs the same way: its **CHANNEL** button steps through its eight channels in place of **‹** **›**, then the same **P** hold and **STOP** hold — from SmartWings' Helix programming manual. Like the handheld's, its channel **0** drives every shade paired to any of its numbered channels, **1** to **8** — channel **8** is an ordinary channel — and only shades paired to that remote answer it. Whatever the remote, one motor holds at most **ten** channels in all, handheld and dial together, by SmartWings' own figure.

A motor on several channels is removed one channel at a time — the remote guide has no clear-every-channel sequence — and Home Assistant keeps the shade throughout, its Matter pairing and the limits untouched; only the fourteen-second factory reset below takes both kinds of pairing at once. Channel **0** on the fifteen-channel remote is the all-shades channel and is not a pairing of its own. To hand a channel's pairing to a second remote, with the first remote on that channel: press its **SETTING (P)** once, the motor jogs; press it again, the motor jogs; then press **SETTING (P)** on the new remote on the channel you want, and the motor jogs twice.

> [!NOTE]
> The motor head's one button does four things by hold time, each confirmed by jogs: about two seconds and one jog is pairing mode for the remote; six seconds and two jogs is Matter pairing mode; ten seconds and three jogs is sleep mode, which the same two-second hold wakes it from; and fourteen seconds and four jogs is the factory reset, which wipes every pairing, remote and Matter alike, and the limits with them — after it, the limits come first again, then the remote, then Matter.

### Start every remote over
Every shade arrived paired to its own remote, and the remotes have since collected pairings at random. With all of them staying in use on a new plan, the clean start is the factory reset, once per shade: it clears every remote at once, where undoing the pairings channel by channel would mean fifteen channels on every remote and a trip to a motor head for each stray. It also clears the limits and the Matter pairing, so the shade leaves Home Assistant first and comes back under its old entity ID. Write the plan down first — which channels, on which remotes, handheld and Helix dial alike, each shade answers, at most ten per shade — then take one shade all the way through before the next, so the rest of the house keeps its shades in Home Assistant meanwhile.

In Home Assistant:

1. Note the shade's entity ID, such as `cover.living_room_left` — it comes back under the same one.
2. Go to **Settings → Connectivity → Matter** and select **Devices** — Home Assistant's current location for Matter devices; on a version whose Settings has no **Connectivity**, it is **Settings → Devices & services → Matter**.
3. Select the shade.
4. Open the **⋮** menu and select **Delete**.

At the shade:

5. Hold the motor head's **P** button for fourteen seconds, until the motor jogs **four** times and its light turns red.
6. Do the move above on the first channel the shade should answer.
7. Tap **UP**. If the shade goes down, hold **UP** + **DOWN** together for two seconds, until it jogs once.
8. Bring the shade to its top stop, stopping before it goes past, and hold **UP** + **STOP**, letting go at the **second** jog, about two seconds in.
9. Bring it to its bottom stop and hold **DOWN** + **STOP**, again letting go at the **second** jog.
10. Tap **UP** once — the shade runs all the way up and stops on its own at the top limit.
11. Only if each tap moves it just a centimetre or so — a limit did not save. Bring the shade to that stop again and repeat its step, 8 or 9, pressing both buttons at the same moment and letting go at the second jog. If holding **UP** + **DOWN** reverses the shade rather than switching anything, no limit saved at all: put the direction right as at step 7, then redo steps 8 and 9.
12. Only if taps still move it a centimetre, yet holding **UP** or **DOWN** runs it to each limit and it stops there by itself — the limits are saved and the motor is in step mode. Hold **UP** + **DOWN** for about five seconds, until it jogs once, then within four seconds press **STOP** — one jog, and a single tap now runs it end to end.
13. Do the move above once for every other channel the shade should answer, on any remote, and tap **UP** and **DOWN** on each to check.

Back in Home Assistant:

14. Add the shade as in *Onboard the shades* above — its remote is paired again, so the remote sequence opens pairing mode as before.
15. Open the new shade's entity, select **⚙ Settings**, set **Entity ID** to the one noted at step 1, and select **Update** — the group and the automations find it again.

> [!NOTE]
> Holding **UP** or **DOWN** for more than three seconds runs the shade on its own — press **STOP** near the spot, then tap to fine-tune before setting a limit. Until both limits are saved, a tap moves the shade only a little, which is how the fine-tuning works. A limit hold kept going to about five seconds jogs **once** instead of twice: that opens the motor's limit adjusting, where taps also inch, and the two-second hold at the chosen spot is what saves. **UP** + **DOWN** means two different things by timing — two seconds before the limits exist reverses the direction (step 7), five seconds after switches step mode on or off (step 12). The reset leaves the PoE shade's DHCP reservation alone, since the router holds that against the motor's network hardware, not its pairings. Seen here on the first reset: after the bottom limit, every tap still moved the shade about a centimetre, and UP + DOWN then reversed it — the limits had not saved. The steps come from the motor maker's remote guide — *Initial Setup Programming*, *Adjusting Limits* and *Tilt Mode*.

### Group them and drive them as one
Make one group so PoE-vs-battery stops mattering, then automate the group.

1. Go to **Settings → Devices & services → Helpers → Create helper → Group → Cover group**.
2. Add every shade entity.
3. Name it `cover.all_shades`.

Now a single rule closes the whole house at sunset:

```yaml
alias: Shades — close at sunset
triggers:
  - trigger: sun
    event: sunset
    offset: "-00:15:00"
actions:
  - action: cover.close_cover
    target:
      entity_id: cover.all_shades
```

The morning open waits for both daylight and a civilised hour, so a June sunrise never opens the house at five:

```yaml
alias: Shades — open in the morning
triggers:
  - trigger: sun
    event: sunrise
    offset: "00:30:00"
  - trigger: time
    at: "07:30:00"
conditions:
  - condition: time
    after: "07:00:00"
  - condition: state
    entity_id: sun.sun
    state: above_horizon
actions:
  - action: cover.open_cover
    target:
      entity_id: cover.all_shades
mode: single
```

Following the sun through the day needs a second group — only the windows that take direct sun:

1. Go to **Settings → Devices & services → Helpers → Create helper → Group → Cover group**.
2. Add only the shades on windows that get direct sun.
3. Name it `cover.sun_facing_shades`.

This rule checks the sun's position every ten minutes, lowers those shades to 30% while the sun is in the window, and opens them again once it has moved on:

```yaml
alias: Shades — follow the sun
triggers:
  - trigger: time_pattern
    minutes: "/10"
conditions:
  - condition: state
    entity_id: sun.sun
    state: above_horizon
  - condition: state
    entity_id: input_boolean.guest_mode
    state: "off"
actions:
  - choose:
      - conditions:
          - condition: numeric_state
            entity_id: sun.sun
            attribute: azimuth
            above: 150
            below: 270
          - condition: numeric_state
            entity_id: sun.sun
            attribute: elevation
            above: 10
            below: 45
        sequence:
          - action: cover.set_cover_position
            target:
              entity_id: cover.sun_facing_shades
            data:
              position: 30
    default:
      - action: cover.open_cover
        target:
          entity_id: cover.sun_facing_shades
mode: single
```

> [!NOTE]
> Two numbers are yours to set. **Azimuth** is the sun's compass bearing: `150`–`270` covers south through west, where afternoon glare lives; east-facing windows want roughly `60`–`120`, south alone `150`–`210`. **Elevation** is the sun's height: below `10°` it is behind trees and neighbours, above `45°` it is too high to reach far into a room. The rule re-asserts the daytime position every ten minutes, so a shade lowered by hand during the day comes back up — flip **Guest mode** on for the afternoon and the rule stands down, the same off-switch as the rest of the house.

When a fixed clock beats the sun — school mornings, a set bedtime — swap the sun trigger for a time trigger with a weekday condition:

```yaml
alias: Shades — close at bedtime on school nights
triggers:
  - trigger: time
    at: "21:30:00"
conditions:
  - condition: time
    weekday:
      - sun
      - mon
      - tue
      - wed
      - thu
actions:
  - action: cover.close_cover
    target:
      entity_id: cover.all_shades
mode: single
```

> [!TIP]
> Drive shades with **`cover.set_cover_position`** (0–100) rather than the vendor app — one action covers every shade, PoE or battery, in the house. If a close-all ever browns a motor out on the PoE budget, split `cover.all_shades` into two smaller groups and close them a second apart.

## Make it yours

### Scenes — set the room, not the devices
A **scene** is a saved room state — these lights at these brightnesses, the Lutron Caseta dimmers just so — that any automation can recall by name.

1. Go to **Settings → Automations & scenes**.
2. Click the scenes view's **Add scene** button (lower right) to open the editor.
3. Add the devices.
4. Set them how "movie night" should look.
5. Save.

Then any automation's **Then do** can activate the scene with the `scene.turn_on` action — so a single trigger paints a whole room instead of switching one light.

> [!WARNING]
> The scene editor is **live**: while you edit, it actually drives the real devices to the scene's states so you can see what you are building, and restores them when you leave. Do not panic when the room changes around you — that is the editor showing its work, not an automation firing.

### Let Home Assistant read the household calendar
The `Household` calendar lives on Nextcloud (the Nextcloud page built it). Home Assistant reads it over CalDAV — once — so it can sit on the dashboard and steer automations:

1. In Nextcloud at `https://cloud.kuzco.org`, open **Settings → Security → Devices & sessions**, name a new entry `Home Assistant`, and click **Create new app password**. Copy it.
2. In Home Assistant, go to **Settings → Devices & services → Add integration → CalDAV**.
3. **URL** → `https://cloud.kuzco.org/remote.php/dav`.
4. **Username** → your Nextcloud username; **Password** → the app password; leave **Verify SSL** on.
5. **Submit**.

Every calendar the account can see becomes a `calendar.*` entity — `Household` among them — usable on the card below and as an automation condition (a "no school today" check, for one).

### Put the house on a dashboard
Automations run themselves; the things a person *chooses* — a scene, a script, the shades, a lock, Guest mode — need a page anyone in the house can tap. That is a Home Assistant dashboard, not Homepage: Homepage's **Controls** tile simply opens it. Build it once, from scratch:

1. Go to **Settings → Dashboards**.
2. Click **Add dashboard**.
3. Choose **New dashboard from scratch**.
4. **Title** → `House`; pick an icon; leave **Admin only** off; keep **Show in sidebar** on.
5. Click **Create**.
6. Open **House** from the sidebar.
7. Click the pencil (**Edit dashboard**), then add a view with **View type** → **Sections**, and **Save**.

Now fill the empty section — one **Tile** card per control, each with the feature that gives it a real button:

8. Click **Add card** → **Tile** → the *Movie night* script from the Voice page → add the **Button** feature, so the tile runs it on one tap.
9. Repeat for every scene from the section above — **Tile** → the scene → **Button**.
10. **Tile** → `cover.all_shades` → features **Cover open/close** and **Cover position**.
11. **Tile** → each of `lock.front_door`, `lock.carport_door`, `lock.basement_door` → feature **Lock commands**.
12. **Tile** → `climate.downstairs` → feature **Target temperature**.
13. **Tile** → the *Guest mode* toggle → feature **Toggle**.
14. **Create section** for the cameras, then **Add card** → **Picture entity** → one per Frigate camera.
15. **Add card** → **Calendar** → the `Household` calendar entity from the note below.
16. **Save**.

Give the wall display its own login, so its default page never drags the phones along:

17. **Settings → People → Users → Add user** — name `Tablet`, not an administrator, a password only the tablet knows.
18. Sign the tablet in as that user, open **User profile → General → Dashboard**, and choose **House**.
19. On an iPad, pin the companion app in place with **Guided Access** (Settings → Accessibility) so the page cannot wander.

> [!NOTE]
> [!NOTE]
> A default dashboard is per *user*, not per device — Home Assistant's docs warn that a phone and a tablet on the same login revert to one default together, which is why the tablet gets its own. The phones keep the Overview for the full house; the tablet wakes up on House.

### Test without waiting for real events
Two tools live in each automation's three-dot menu. **Run actions** executes the Then-do half immediately, skipping triggers and conditions — the fast way to confirm the valve, the critical push, and the spoken line all fire. **Traces** keeps a step-by-step record of the last few runs, drawn as a graph showing exactly which path ran and where it stopped; the first time a rule "didn't work," the trace almost always shows it worked precisely as written, just not as intended.

> [!WARNING]
> **Run actions** on the leak rule will physically close the main water valve — that is the point of the test, but do it on purpose, not by accident, and re-open the valve afterward.

### An off-switch for exceptions, never for safety
The house acting on its own is great until the evening it should not. Make a toggle for that.

1. Go to **Settings → Devices & services → Helpers → Create helper → Toggle**.
2. Name it "Guest mode".
3. Add a **State** condition to the **Frigate person alert and the doorbell announcement** requiring Guest mode be off — visitor alerts hush while guests come and go.

> [!WARNING]
> Gate convenience behind Guest mode freely — but **never** the leak valve, the auto-lock, or any safety action. Same rule, one last time so it sticks: a safety automation answers to the raw sensor and nothing else.
