---
icon: space-station-moon-construction
---

# Orbital Stations

## <mark style="color:yellow;">Orbital Station</mark> <a href="#orbital-station" id="orbital-station"></a>

The **Orbital Station** is an optional branch of **BossCraft's Space Program's** journey. You can travel directly between Earth and the Moon without completing Station content, or establish a station first for construction, processing, EVA, and cooperative play.

![A player performing an EVA above an orbital Station with a visible safety tether](https://kernel-person.github.io/cosmonautics-docs/images/station-eva.jpg)

_Station EVA with solar power, the planet display, and a visible harness tether._

Start with the interactive lesson:

```
/cosmo tutorial space-station
```

## <mark style="color:yellow;">Founding and Arrival</mark> <a href="#founding-and-arrival" id="founding-and-arrival"></a>

A founding rocket carries the first station into orbit with its construction cargo. A station begins with a canonical shell, a docking route, and clear-sky blue solar panels. Passenger capsules approach in stages before docking with the station.

Use <mark style="color:$warning;">**`/cosmo ship guide`**</mark> for voyage guidance and <mark style="color:$success;">**`/cosmo ship status`**</mark> for the current ship state. <mark style="color:$primary;">**`/cosmo ship travel <destination>`**</mark> begins a supported voyage when its requirements are satisfied.

## <mark style="color:yellow;">**Power and Processing**</mark> <a href="#power-and-processing" id="power-and-processing"></a>

Station machines depend on nearby solar-panel capacity. The tutorial demonstrates the number of panels required as each machine is introduced.

* Break suitable asteroids manually to recover materials.
* Process Blue Ice through the Electric Furnace into Packed Ice and Ice.
* Use the Electric Brewing Stand to turn Ice and empty bottles into Hydrogen and Oxygen.
* Build an Asteroid Collector Controller above its Observer to automate collection.
* Collectors extend an articulated arm, retrieve a target fragment, and eject recovered resources behind the controller.

#### Hydrogen and Oxygen <a href="#hydrogen-and-oxygen" id="hydrogen-and-oxygen"></a>

Use a normal brewing stand recognized by the Station, with sufficient clear-sky blue solar panels connected to the Station's shared power supply. With default settings, **four panels fully power one brewer when no other machines are drawing power**. The battery shown in its fuel slot is a protected power display; leave the physical fuel slot empty, and do not insert or try to take a battery item.

Put **1 Ice** in the top ingredient slot and **1 empty glass bottle in each of the three bottom slots**. After about 20 seconds at full power, the batch produces **2 Hydrogen bottles + 1 Oxygen bottle**. Reduced Station power slows processing, and insufficient power pauses progress.

Hydrogen fuels [Lunar Rovers](lunar-rovers.md) and is an ingredient in **Lunar Alloy refining**. The same powered stand combines **1 Lunar Scrap + 3 Hydrogen bottles → 3 Lunar Alloy Solution bottles**. Put Scrap in the top slot and Hydrogen in all three bottom slots. Ordinary potion brewing remains available; follow each recipe's inputs.

## <mark style="color:yellow;">Defense Machines</mark> <a href="#defense-machines" id="defense-machines"></a>

The guided lesson demonstrates the Station's Copper Cannon and Missile Turret after the core processing systems. Treat these as operator-controlled station equipment and follow their in-game prompts for valid use.

## <mark style="color:yellow;">Access and Return</mark> <a href="#access-and-return" id="access-and-return"></a>

The Station Controller previews ownership and visitor access settings. When you are ready to leave, board the docked passenger capsule for the Earth-return sequence.

## <mark style="color:yellow;">EVA Safety</mark> <a href="#eva-safety" id="eva-safety"></a>

Station space is zero gravity. Use movement input for RCS corrections and hold Shift for a forward burst. An EVA Harness can tether you to a nearby solid surface.

{% hint style="warning" icon="radiation" %}
### Prepare before going outside&#x20;

Wear a complete sealed suit and carry **Oxygen Canisters** before entering vacuum.&#x20;

Use <mark style="color:$warning;">**`/cosmo status`**</mark> to check your equipment and oxygen state.
{% endhint %}



<figure><img src="../../.gitbook/assets/768x768_new_icon (3).png" alt="" width="188"><figcaption></figcaption></figure>
