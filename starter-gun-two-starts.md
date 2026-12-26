---
layout: diagram
title: "Starter gun: two starts with MyLaps and EncRadio"
description: "How one starter pistol feeds the starter horns, both EncRadios, and the MyLaps decoder, including the connector at each joint."
---

# Starter gun: two starts with MyLaps and EncRadio

One pistol feeds the starter horn, FinishLynx, and MyLaps from the same shot. At each start end, a breakout cable splits the pistol's 4-pin output into a 3.5 mm audio plug for that end's starter horn and a 3-pin timing contact. That contact splits again: one branch drives the Microgate EncRadio 10 at that end, which FinishLynx hears by radio, and the other branch runs to a switch at the timing desk. The switch selects which start's cable reaches the MyLaps decoder through the [XLR to D-sub 15 adapter]({{ '/mylaps-xlr-db15-wiring.html' | relative_url }}).

Only the pistol moves between start ends. Each start end keeps its own breakout cable, plugged into its starter horn and its splitter, and its own EncRadio and cable to the desk.

## Signal path

```mermaid
flowchart LR
  gun["Starter pistol"]

  subgraph ends["Each start end"]
    breakout["4-pin breakout"] --> speaker["Starter horn\n3.5 mm"]
    breakout --> jack["3-pin female splitter"]
    jack --> radio["EncRadio 10\ngreen and black bananas"]
    jack --> run["Timing cable to the desk"]
  end

  gun -.->|"Into the end in use"| breakout
  radio -.->|"Radio"| lynx["FinishLynx"]
  run --> switch["Switch\nselects this start"]
  switch --> adapter["XLR to DB-15 adapter"]
  adapter --> decoder["MyLaps decoder"]
```

Solid lines are cables that stay connected. The dotted line from the pistol is the only connection the starter moves. The dotted line from the EncRadio is its radio link to FinishLynx. The other start end is a second copy of the start-end block, with everything in it left connected. The switch chooses which desk cable reaches MyLaps.

## Connections

Both start ends use the same breakout, splitter, and EncRadio connectors. The cables from the two ends into the switch are not the same.

| Segment | Connectors |
| --- | --- |
| Pistol to the breakout | 4-pin male XLR on the pistol, into the breakout's 4-pin female XLR at the end in use |
| Breakout, audio branch | 3.5 mm audio plug, left in that end's starter horn |
| Breakout, timing branch | 3-pin male XLR, left in that end's splitter |
| Splitter, each end | 3-pin female XLR splitter |
| Splitter to the local split | 3-pin male XLR |
| Split to the EncRadio | 3-pin female XLR to green and black bananas, into a Microgate EncRadio 10 |
| Far start to the switch | 3-pin female-to-male XLR, run around the rink |
| Near start to the switch | 3-pin male XLR |
| Switch | One male XLR and two female XLR jacks. The start cables land on the female jacks. The male XLR feeds MyLaps. |
| Switch to the decoder | The switch's male XLR into the adapter's 3-pin female XLR. The adapter's D-sub 15 plugs into the MyLaps decoder. |

On the bananas, green is the start signal and black is ground, the same contact the adapter carries to the decoder. The far-start run is on the order of 300 ft, made by joining 100 ft XLR cables.

## At the meet

1. Plug the pistol into the 4-pin female of the breakout cable at the start end in use.
2. Set the switch to that end.
3. Fire a test shot. FinishLynx and MyLaps should each record one start. The electrical checks for the adapter are on the [XLR to D-sub 15]({{ '/mylaps-xlr-db15-wiring.html' | relative_url }}) page.
