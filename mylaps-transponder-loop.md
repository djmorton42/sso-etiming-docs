---
title: "Transponder loop installation"
description: "Cut the finish-line detection loop into the ice so an ankle transponder crosses its center as the blade reaches the finish line."
---

# Transponder loop installation

The decoder records a lap when the transponder passes the midpoint between the two sides of the loop. The transponder is on the ankle, behind the tip of the blade, so the loop center sits before the finish line, on the side the skater approaches from. With the midpoint about 8 in before the leading edge, the blade tip reaching that edge and the ankle reaching the midpoint happen together.

The same loop is used for a temporary installation and a permanent one. For a meet, the wires leave the ice by coming up and over the boards. A permanent installation brings them through the boards instead. In both cases they stay 2 ft apart until they meet at the receiver box. MYLAPS describes the detection loop in the [ProChip Timing System manual](https://mylaps.my.salesforce.com/sfc/p/#D0000000oHhG/a/2p000000YC2W/WhzoyNQsbEc5CjMZXS5E_TwEsDQ6UjMtAnVOpVmYNPg). The installation chapter starts on page 9.

## Placement

The leading edge is the edge of the finish line the skater reaches first. The 20 in and 4 in offsets place the loop center about 8 in before that edge, approximately the distance from the tip of the blade to the ankle transponder. The wire the skater reaches first sits 20 in before the leading edge. The other wire sits 4 in past the leading edge. The channels are 24 in apart. Blade length varies, so those two offsets only approximate the match between the blade tip and the ankle.

![Plan of the finish straight. The solid line of dots is the finish line. The green dash is the loop center, 8 inches before that line. The loop wires are 24 inches apart, 20 inches before the finish line and 4 inches past it. The loop continues 12 inches past the infield end of the finish line, then leaves the ice over the boards or through them, still 24 inches apart, to the receiver box.](mylaps-transponder-loop.svg)

| Measurement | Distance |
| --- | --- |
| Between the two wires | 2 ft (24 in) |
| Wire before the leading edge, reached first | 20 in |
| Wire past the leading edge | 4 in |
| Loop center, before the leading edge | 8 in |
| Past the infield end of the finish line | 1 ft (12 in) |
| Each channel | at least 1 in deep, and as deep as the ice allows. The width is the cutter: 1/4 in with the router bit, or 1/8 in with the saw. |

The rink diagram below is the same layout. Read its figures: the 4 in gap and the 20 in gap are drawn the same size.

![Rink plan with the finish-line loop at the top of the straight. The loop is marked 24 inches wide, 20 inches and 4 inches from the finish line, and 12 inches past the end of the finish line. Skating direction is to the left.](mylaps-transponder-loop-overview.png)

The ProChip manual gives the detection loop a width of 60 cm (2 ft). Its ice-skating sport setting is listed at 50 cm (about 20 in), with the transponder strapped to the ankle. This installation uses the 2 ft width on the club diagram. The 20 in figure there is the distance from the leading edge back to the wire the skater reaches first.

The length of the loop, from the boards to the infield end, should stay within the manual's range of 2–12 m (about 6.5–36 ft).

## Cutting the channels

Cut the channels with a router and a 1/4 in spiral upcut bit, or with a circular saw and a 1/8 in kerf blade. Guide the tool with a long metal straightedge, the same way the start and finish lines are cut.

1. Cut two channels parallel to the finish line, from the boards to 1 ft past the infield end of the finish line.
2. Place one channel 20 in before the leading edge, and the other 4 in past it.
3. Join the infield ends with a channel perpendicular to those two. That cross channel closes the loop.
4. Cut each channel at least 1 in deep, and deeper when the ice allows. The wire should sit as deep as possible.

## Running the wire

Use a loop wire that is already the length of this installation. A wire that is too long or too short can be resized: cut it to length, solder the joint, and cover the solder with heat-shrink.

1. Lay the loop wire in the channels so the two legs run from the cross channel up to the boards.
2. Fill the channels with snow or water and let them refreeze before racing. MYLAPS asks for that fill at least 12 hours before the event, so cut the loop as early as the ice is available. The wire has to stay buried; a loose loop is a hazard and will be pulled out.
3. At the boards, take the wires off the ice in one of these ways. Nothing else in the run changes.
   - **Temporary:** bring both legs up and over the boards. Tape them to the boards, or protect them another way, so a crash into a mat cannot yank the wire out of the ice.
   - **Permanent:** bring both legs through the boards.
4. On the dry side of the boards, keep the two legs 2 ft apart until they enter the receiver box. The box is about 2 in square; it is the loop's connection box. Closing the gap earlier collapses the loop. The drawing shows the wires coming up over the boards; a permanent install passes them through the boards at the same spacing.
5. Run the supplied coax from the receiver box to the decoder. The manual specifies 75 ohm double-shielded coax, up to 100 m (330 ft). Leave spare coax uncoiled. A transponder can be read from the coax itself, so keep the coax at least 1 m (about 3 ft) from where skaters pass. Keep other cables about 5 m (about 15 ft) from the loop when the building allows it.
6. Use the connectors supplied with the loop. MYLAPS intends those connectors for an installation of up to about two days. A loop that stays in longer is soldered, as the manual describes.

Cooling pipes and other metal under the ice weaken the field. Confirm a chip still reads at ankle height after the loop is frozen in. [Venue notes]({{ '/venue-notes.html' | relative_url }}) record rinks where the loop has read on only part of its length.

## Checks

Check the loop with a multimeter before connecting the decoder. These are the ProChip figures from the MYLAPS decoder manual.

| Measurement | Expected reading |
| --- | --- |
| Yellow coax disconnected. Measure between the two loop wires. | about **220 ohms** |
| Yellow coax connected. Measure between the center pin and the outside of the BNC connector, and wait about 30 seconds for the reading to settle. | about **150 kilohms** |

The manual's loop check is made with the loop wires separated from the connection box. A loop far from 220 ohms should be replaced. A coax far from 150 kilohms should be replaced. Other MYLAPS decoder types use different figures (about 470 ohms for the loop and about 100 kilohms for the coax).

Connect the loop and turn the decoder on before relying on it. Repeat the noise and passing checks at the start of the meet.

1. In Timing & Scoring, read the background noise. The decoder reports it about every 5 seconds. MYLAPS expects a level from 0 to 40. A higher level points to interference or a damaged loop. Above about 70, treat the installation as faulty. A passing is reliable when the transponder reads at least 60 above the noise.
2. Skate or carry a transponder the full length of the loop: at the boards, at the infield end, and through the middle. A good loop shows a strength of at least 100, with that strength staying within about 10 from one part of the loop to another, and a hit rate of at least 10. Slower passes produce more hits. A loop that reads on only one half has to be fixed before racing.
3. At the midpoint, hold a transponder up and lower it until the decoder beeps. It needs to read at ankle height.
4. Sight the channels against the finish line. The center between the wires is about 8 in before the leading edge, on the side the skater approaches from.
