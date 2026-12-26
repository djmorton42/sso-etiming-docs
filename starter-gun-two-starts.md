---
layout: diagram
title: "Starter gun: two starts with MyLaps and EncRadio"
description: "How one starter pistol feeds the speaker, both EncRadios, and the MyLaps decoder, including the connector at each joint."
---

# Starter gun: two starts with MyLaps and EncRadio

One pistol feeds the speaker, FinishLynx, and MyLaps from the same shot. The breakout cable splits the pistol's 4-pin output into a 3.5 mm audio plug for the speaker and a 3-pin timing contact. At the start end in use, that contact splits again: one branch drives the Microgate EncRadio 10 at that end, which FinishLynx hears by radio, and the other branch runs to a switch at the timing desk. The switch selects which start's cable reaches the MyLaps decoder through the [XLR to D-sub 15 adapter]({{ '/mylaps-xlr-db15-wiring.html' | relative_url }}).

The portable kit moves with the starter. Each start end keeps its own jack, EncRadio, and cable to the desk.

## Signal path

```mermaid
flowchart LR
  subgraph kit["Portable kit"]
    gun["Starter pistol"] --> breakout["4-pin breakout"]
    breakout --> speaker["3.5 mm speaker"]
    breakout --> plug["3-pin timing plug"]
  end

  subgraph ends["Each start end"]
    jack["3-pin female start jack"] --> radio["EncRadio 10\ngreen and black bananas"]
    jack --> run["Timing cable to the desk"]
  end

  plug -.->|"Into the end in use"| jack
  radio -.->|"Radio"| lynx["FinishLynx"]
  run --> switch["Switch\nselects this start"]
  switch --> adapter["XLR to DB-15 adapter"]
  adapter --> decoder["MyLaps decoder"]
```

Solid lines are cables. The dotted line from the timing plug is the connection the starter moves. The dotted line from the EncRadio is its radio link to FinishLynx. The other start end is a second copy of the start-end block: its EncRadio stays connected, and the switch chooses which desk cable reaches MyLaps.

## Connections

Both start ends use the same jack, split, and EncRadio connectors. The cables from the two ends into the switch are not the same.

| Segment | Connectors |
| --- | --- |
| Pistol to the breakout | 4-pin male XLR on the pistol, into a 4-pin female XLR |
| Breakout, audio branch | 3.5 mm audio plug, for the speaker |
| Breakout, timing branch | 3-pin male XLR |
| Start jack, each end | 3-pin female XLR splitter. The timing plug mates here. |
| Jack to the local split | 3-pin male XLR |
| Split to the EncRadio | 3-pin female XLR to green and black bananas, into a Microgate EncRadio 10 |
| Far start to the switch | 3-pin female-to-male XLR, run around the rink |
| Near start to the switch | 3-pin male XLR |
| Switch | One male XLR and two female XLR jacks. The start cables land on the female jacks. The male XLR feeds MyLaps. |
| Switch to the decoder | The switch's male XLR into the adapter's 3-pin female XLR. The adapter's D-sub 15 plugs into the MyLaps decoder. |

On the bananas, green is the start signal and black is ground, the same contact the adapter carries to the decoder. The far-start run is on the order of 300 ft, made by joining 100 ft XLR cables.

## At the meet

1. Plug the breakout's 4-pin female onto the pistol, and plug the 3.5 mm into the speaker.
2. Plug the 3-pin male timing plug into the female splitter at the start end in use.
3. Set the switch to that end.
4. Fire a test shot. FinishLynx and MyLaps should each record one start. The electrical checks for the adapter are on the [XLR to D-sub 15]({{ '/mylaps-xlr-db15-wiring.html' | relative_url }}) page.
