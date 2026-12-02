---
title: "Transponder loop installation"
description: "Cut the finish-line detection loop into the ice so an ankle transponder crosses its center as the blade reaches the finish line."
---

# Transponder loop installation

The decoder records a lap when the transponder passes the midpoint between the two sides of the loop. The transponder is on the ankle, behind the tip of the blade, so the loop is shifted toward the final turn. With the midpoint about 8 in before the leading edge of the finish line, the blade tip reaching that edge and the ankle reaching the midpoint happen together.

This page is the temporary installation used at a meet. The wires leave the ice at the boards and meet at the receiver box. MYLAPS describes the detection loop in the [ProChip Timing System manual](https://mylaps.my.salesforce.com/sfc/p/#D0000000oHhG/a/2p000000YC2W/WhzoyNQsbEc5CjMZXS5E_TwEsDQ6UjMtAnVOpVmYNPg). The installation chapter starts on page 9.

## Placement

The leading edge is the edge of the finish line the skater reaches first. The 20 in and 4 in offsets place the loop center about 8 in before that edge, approximately the distance from the tip of the blade to the ankle transponder. The wire nearer the final turn, the one the skater reaches first, sits 20 in before the leading edge. The wire nearer the first turn sits 4 in past it. The channels are 24 in apart. Blade length varies, so those two offsets only approximate the match between the blade tip and the ankle.

![Plan of the finish straight. The loop wires are 24 inches apart, 20 inches before the leading edge and 4 inches past it. The center is 8 inches before the line. The loop continues 12 inches past the infield end of the finish line, then up the boards to the receiver box.](mylaps-transponder-loop.svg)

| Measurement | Distance |
| --- | --- |
| Between the two wires | 2 ft (24 in) |
| Final-turn wire, before the leading edge | 20 in |
| First-turn wire, past the leading edge | 4 in |
| Loop center, before the leading edge | 8 in |
| Past the infield end of the finish line | 1 ft (12 in) |
| Each channel | about 1 in deep and 1/4 in wide |

The rink diagram below is the same layout. Read its figures: the 4 in gap and the 20 in gap are drawn the same size.

![Rink plan with the finish-line loop at the top of the straight. The loop is marked 24 inches wide, 20 inches and 4 inches from the finish line, and 12 inches past the end of the finish line. Skating direction is to the left.](mylaps-transponder-loop-overview.png)

The ProChip manual gives the detection loop a width of 60 cm (2 ft). Its ice-skating sport setting is listed at 50 cm (about 20 in), with the transponder strapped to the ankle. This installation uses the 2 ft width on the club diagram. The 20 in figure there is the final-turn wire's distance from the leading edge.

The length of the loop, from the boards to the infield end, should stay within the manual's range of 2–12 m (about 6.5–36 ft).

## Cutting the channels

Cut the channels the same way as the start and finish lines, with a router and a long metal straightedge.

1. Cut two channels parallel to the finish line, from the boards to 1 ft past the infield end of the finish line.
2. Place the final-turn channel 20 in before the leading edge, and the first-turn channel 4 in past it.
3. Join the infield ends with a channel perpendicular to those two. That cross channel closes the loop.
4. Keep each channel about 1 in deep and 1/4 in wide. The ProChip ice instructions use a slot 2 cm (1 in) deep.

## Running the wire

Use a loop wire that is already the length of this installation. A wire that is too long or too short can be resized: cut it to length, solder the joint, and cover the solder with heat-shrink.

1. Lay the loop wire in the channels so the two legs run from the cross channel up to the boards.
2. Fill the channels with snow or water and let them refreeze before racing. MYLAPS asks for that fill at least 12 hours before the event, so cut the loop as early as the ice is available. The wire has to stay buried; a loose loop is a hazard and will be pulled out.
3. Bring both legs up and over the boards. Tape them to the boards, or protect them another way, so a crash into a mat cannot yank the wire out of the ice.
4. On the dry side of the boards, keep the two legs 2 ft apart until they enter the receiver box. That box is the loop's connection box. Closing the gap earlier collapses the loop.
5. Run the supplied coax from the receiver box to the decoder. The manual specifies 75 ohm double-shielded coax, up to 100 m (330 ft). Leave spare coax uncoiled. A transponder can be read from the coax itself, so keep the coax at least 1 m (about 3 ft) from where skaters pass. Keep other cables about 5 m (about 15 ft) from the loop when the building allows it.
6. Use the connectors supplied with the loop. MYLAPS intends those connectors for an installation of up to about two days. A loop that stays in longer is soldered, as the manual describes.

Cooling pipes and other metal under the ice weaken the field. Confirm a chip still reads at ankle height after the loop is frozen in. [Venue notes]({{ '/venue-notes.html' | relative_url }}) record rinks where the loop has read on only part of its length.

## Checks

Connect the loop and turn the decoder on before relying on it. Repeat the noise and passing checks at the start of the meet.

1. In Timing & Scoring, read the background noise. The decoder reports it about every 5 seconds. MYLAPS expects a level from 0 to 40. A higher level points to interference or a damaged loop. Above about 70, treat the installation as faulty. A passing is reliable when the transponder reads at least 60 above the noise.
2. Skate or carry a transponder the full length of the loop: at the boards, at the infield end, and through the middle. A good loop shows a strength of at least 100, with that strength staying within about 10 from one part of the loop to another, and a hit rate of at least 10. Slower passes produce more hits. A loop that reads on only one half has to be fixed before racing.
3. At the midpoint, hold a transponder up and lower it until the decoder beeps. It needs to read at ankle height.
4. Sight the channels against the finish line. The center between the wires is about 8 in before the leading edge, on the final-turn side.
