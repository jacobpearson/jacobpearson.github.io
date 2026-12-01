---
layout: post
title: "Fixing crackling headphones on the Elgato Wave Neo"
date: 2026-12-01
category: How-to
lede: >-
  Audio through my Elgato Wave Neo's headphone port kept crackling
  after a few minutes. Two rounds with AI traced it to Windows USB
  power saving and Wave Link's driver load. This is how I found it,
  and the fix.
read_time: 7
image: /assets/images/og/elgato-wave-neo-crackling.jpg
image_alt: "Black and silver headphones resting on a studio microphone"
image_credit: "Photo by Will Francis on Unsplash"
tags: [How-to, Windows, Elgato, Audio, Working with AI]
toc:
  - { id: "round-one", title: "Round one: Gemini" }
  - { id: "round-two", title: "Round two: the actual cause" }
  - { id: "round-three", title: "Round three: it came back" }
  - { id: "how-to-fix-it", title: "How to fix it" }
  - { id: "working-with-ai", title: "Working through it with AI" }
---

If audio through your Elgato Wave Neo's headphone port starts crackling and
dropping out after a few minutes, check two things: Windows turning off power
to USB devices, and how much time your CPU spends on driver interrupts with
Wave Link running. Fixing those fixed it for me. It also came back once, after
I changed power settings trying to get my screen to sleep.

This is the long way round: what I tried, how I found the actual cause, and
the steps to fix it.

**My setup**

- Elgato Wave Neo microphone, with headphones plugged into its headphone port
- Elgato Wave Link 3.5.0 (build 3.5.0.5259) for mixing. The Wave Neo plays no
  audio without it running
- A Dell OptiPlex 7050 with a 4-core Intel i5-7500, running Windows 11. It's
  old, but solid.
- Apple Music for most of what I listen to.

**The symptom**

Music played fine for a few minutes, then started dropping and crackling.

## Round one: working through it with Gemini
{: id="round-one"}

I started by talking it through with Gemini. Over the conversation we changed
four things:

1. **Lowered the streaming quality in Apple Music.** Lossless and
   high-resolution streams are heavier to decode and push through.
2. **Changed the playback quality on the Wave Neo** in Windows sound settings.
3. **Moved the microphone to a USB-C port.**
4. **Stopped Windows powering down USB devices** in the power settings.

After the USB power change, the crackling stopped. Most of these were settings
I didn't know existed.

What I didn't have at that point was any measurement. Each change was a
reasonable guess, and I couldn't tell which one actually mattered.

## Round two: finding the actual cause
{: id="round-two"}

The real cause turned up by accident. Later I asked Claude to work out why my
PC felt sluggish. It had access to my machine through PowerShell, so it could
measure instead of guess.

One of the things it checked was **DPC time**. A DPC (deferred procedure call)
is work a driver hands to the CPU after an interrupt. When a driver spends too
long there, everything else on that core waits, including the audio buffer.
Real-time audio is one of the first things to break, as crackles and dropouts.

This PowerShell command shows DPC time for each core, sampled over about 10
seconds:

```powershell
$c = Get-Counter '\Processor(*)\% DPC Time' -SampleInterval 2 -MaxSamples 5
$c.CounterSamples | Group-Object InstanceName | ForEach-Object {
  $avg = ($_.Group | Measure-Object CookedValue -Average).Average
  "{0}: {1:N1}%" -f $_.Name, $avg
}
```

On a healthy machine sitting idle, these numbers should be close to zero. Two
of my four cores were spending 20 to 24% of their time on DPCs.

**The test:** I quit Wave Link and ran it again.

| | Wave Link running | Wave Link closed |
| --- | --- | --- |
| DPC time on the two busy cores | 20 to 24% | Under 1% |
| Total CPU at idle | 34.6% | 16.9% |

Wave Link was the source. On a 4-core CPU, losing a fifth of two cores to one
driver leaves little headroom for audio. My guess is this is why moving ports
and stopping USB power-down helped: each one took a bit of pressure off a
system that was already close to the edge.

## Round three: it came back
{: id="round-three"}

A few times recently I'd come into the office to find my screen fully on and
still logged in. So I went into the power settings to get the screen to
sleep, and tried a few changes with no luck. Soon after, the crackling came
back. I remembered the first fix was something USB-related in power
management, but not what, so I asked Claude to check what had changed without
touching anything yet.

It found three problems:

- **USB selective suspend was back on** in my Balanced power plan. This lets
  Windows suspend USB devices it thinks are idle.
- **"Allow the computer to turn off this device to save power" was ticked
  again** for the Wave Neo and for the USB root hub it plugs into.
- **Wave Link had been running for about a day**, and one core was spending
  **49.5%** of its time on DPCs. That's double what we measured the first time.

Somewhere in my attempts to get the screen to sleep, the USB settings had gone
back to their defaults. The settings sit close together in Power Options, and
it's easy to undo one fix while chasing another.

The cabling was fine. The Wave Neo was plugged straight into a port on the
PC, not through a hub.

## How to fix it
{: id="how-to-fix-it"}

Quitting Wave Link isn't an option for me: without it running, the Wave Neo
plays no audio. So the fix is to give USB audio as much headroom as possible,
and keep Wave Link's load in check.

**Step 1: Turn off USB selective suspend**

Go to **Control Panel → Power Options → Change plan settings** for your active
plan, then **Change advanced power settings → USB settings → USB selective
suspend setting**, and set it to **Disabled**.

<figure class="article-figure article-figure--screenshot">
  <img src="/assets/images/elgato-wave-neo-usb-selective-suspend.webp"
       alt="USB selective suspend set to Disabled in Power Options">
</figure>

Or from PowerShell, for the active plan:

```powershell
$usb = '2a737441-1930-4402-8d77-b2bebba308a3'
$suspend = '48e6b7a6-50f5-4782-a5d4-53bb8f07e226'
powercfg /setacvalueindex SCHEME_CURRENT $usb $suspend 0
powercfg /setdcvalueindex SCHEME_CURRENT $usb $suspend 0
powercfg /setactive SCHEME_CURRENT
```

This setting is per power plan. If you switch plans, set it again.

**Step 2: Stop Windows turning off the Wave Neo and its USB hub**

Open **Device Manager**. The setting isn't on the Wave Neo's audio entry. Look
under **Human Interface Devices** for a **USB Input Device** whose General tab
shows **Location: Elgato Wave Neo**. Open its **Properties**, click **Change
settings** to get admin access, then open **Power Management** and untick
**Allow the computer to turn off this device to save power**.

<figure class="article-figure article-figure--screenshot">
  <img src="/assets/images/elgato-wave-neo-device-power-management.webp"
       alt="Power Management tab with the power-saving option unticked">
</figure>

Do the same for the **USB Root Hub (USB 3.0)** under **Universal Serial Bus
controllers** that the Wave Neo plugs into.

If you'd rather script it, this needs an admin PowerShell window. It finds the
Wave Neo by its USB ID (`VID_0FD9&PID_0098`) and its parent hub, then switches
power-down off for both:

```powershell
$id  = 'USB\VID_0FD9&PID_0098'
$neo = Get-PnpDevice -PresentOnly |
  Where-Object InstanceId -like "$id\*"
$hub = (Get-PnpDeviceProperty -InstanceId $neo.InstanceId |
  Where-Object KeyName -eq 'DEVPKEY_Device_Parent').Data
Get-CimInstance -Namespace root\wmi MSPower_DeviceEnable |
  Where-Object { $_.InstanceName -like "$id*" -or
                 $_.InstanceName -like "$hub*" } |
  Set-CimInstance -Property @{ Enable = $false }
```

**Step 3: Restart Wave Link when the crackling starts**

Mine had been running for a day, and one core was at 49.5%. After a restart,
the same core was at 18%.

To check your own numbers, run the DPC command from round two. Anything that
sits well above a few percent at idle is worth looking at.

**Step 4: Keep Wave Link up to date**

A DPC problem in an audio app is the kind of thing that gets fixed in updates.
I'm on 3.5.0 (build 3.5.0.5259), so that's my next thing to check.

**Step 5: Re-check after changing power settings**

My USB settings went back to their defaults while I was changing the screen's
sleep settings. If the crackling comes back after you've been in Power
Options, check steps 1 and 2 first.

**Optional: the round-one changes**

Lowering streaming quality, lowering the Wave Neo's playback quality and
changing ports all reduce the load a little. I can't say how much each one
helped, because I didn't measure them at the time.

## What I took from working through it with AI
{: id="working-with-ai"}

**Guessing and measuring are different jobs.** Gemini helped me find settings
I didn't know existed, and one of them fixed the problem. But it was talking,
not looking, so every suggestion was a plausible guess. Claude could run
commands on the machine, so it could measure DPC time, close Wave Link and
measure again. That before-and-after test is what turned a guess into a cause.

**Check the claims, not just the conclusion.** In the first diagnosis Claude
also flagged a few other audio programs as likely culprits. I knew two of them
weren't running and pushed back. It checked again and agreed it had overstated
them. The Wave Link test explained the load on its own.

**Ask for a look before a change.** When it came back, I asked Claude to check
without changing anything. That's how I found my screen-sleep tinkering had
undone the USB fix.

**Write it down.** I'd forgotten half of this between rounds. That's the real
point of this article. Hopefully this saves someone else, and future me, the
same hunt. If you've hit this with other Elgato gear,
[drop me a note](/contact).

What I'd really like is an alternative to Wave Link that uses significantly
fewer resources. I've seen alternative products built for Linux, where there
is no Wave Link version available. That might be my next project.
