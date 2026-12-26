---
title: "MyLaps data protocols"
description: "How gun starts and transponder passings travel from the MyLaps ProChip Smart Decoder to Timing & Scoring and on to FinishLynx, and why FinishLynx's AMB and MYLAPS X2 devices cannot read the decoder's P3, from tests with decoder software 3.5.0, FinishLynx 13.10 and the latest Timing & Scoring."
---

# MyLaps data protocols

Gun starts and transponder passings travel from the **MyLaps ProChip Smart Decoder** (below, "the box") to MyLaps **Timing & Scoring (T&S)**, and from T&S to FinishLynx. We captured and decoded that traffic on our timing LAN. This page records what we found, so that the next person does not have to capture it again.

Two connections carry the timing data today, and we tested a third that FinishLynx offers:

| Connection | From | To | Status |
| --- | --- | --- | --- |
| **Exporter** | T&S | FinishLynx, TCP 3097 | Fully decoded |
| **Decoder** | MyLaps ProChip Smart Decoder | T&S, TCP 3009; or any client, TCP 5403 | Partly decoded; the T&S session is encrypted |
| **AMB text** | A decoder | FinishLynx's **AMB** and **MYLAPS X2** LapTime devices, TCP 5100 | Decoded; our box does not speak it |

The exporter was decoded from a capture of the latest release of MyLaps Timing & Scoring as of December 2026; its version number was not recorded. The decoder was examined with a capture on the T&S computer and with direct `nc` connections to the box. The AMB and MYLAPS X2 devices of FinishLynx 13.10 were pointed at a test server that posed as a decoder, and every byte was recorded. Each statement below was observed in those tests unless it says otherwise.

## Key findings

- **The exporter is the only source we can read that has both the gun start and the passings.** A receiver that talks to the box directly gets passings only.
- **The box's open P3 port (TCP 5403) gives passings but no gun start.** The box registered the gun on its display, but sent only status messages on that connection.
- **T&S talks to the box over an encrypted session (TCP 3009).** We can see the timing and size of each message, but not its content.
- **Passing times from the box are local time, not UTC.**
- **FinishLynx cannot read P3.** Its AMB and MYLAPS X2 LapTime devices both speak an older AMB text protocol on TCP 5100. Sent P3 and text over the same connection, they showed only the text passings. Our box does not accept connections on 5100, so FinishLynx cannot connect to it directly.
- **Passings can arrive out of order.** When two transponders crossed together, the later one arrived first. Always sort by time.

## Exporter: T&S to FinishLynx

### Connection

- T&S is the TCP **client**; FinishLynx, the receiver, listens on port **3097**. Any program that listens on that port and answers the same way receives the same data.
- Messages are ASCII: `<sender>@<command>@<field>@...@$`. T&S adds CR LF after the `$`; FinishLynx does not.
- One TCP packet can hold more than one message, so a receiver must split on `$`, not on packets.
- The sender name is the T&S location name (`Untitled Location` in our capture).

### Conversation

| From | Message |
| --- | --- |
| T&S | `Untitled Location@Pong@$` |
| Receiver | `FinishLynx@AckPong@$FinishLynx@Ping@$` |
| T&S | `Untitled Location@AckPing@$` |
| T&S | `Untitled Location@Marker@2026-12-02 20:57:51.926\|gun\|Gunshot@1@$` |
| Receiver | `FinishLynx@AckMarker@1@$` |
| T&S | `Untitled Location@Store@<record>@<record>@2@$` |
| Receiver | `FinishLynx@AckStore@2@$` |

- **`Marker`** carries `time|type|description`. A gun start has type `gun`.
- **`Store`** carries one or more passing records.
- The last field of `Marker` and `Store` is a sequence number shared by both. The receiver echoes it in its `Ack`.

### Passing record

Each record is 39 characters at fixed positions, for example `TL9306020:57:59.457 1 0442344BD261202A9`:

| Offset | Length | Example | Meaning |
| --- | --- | --- | --- |
| 0 | 7 | `TL93060` | Transponder code, without the `-` the box uses |
| 7 | 12 | `20:57:59.457` | Local time of the passing |
| 19 | 8 | ` 1 04423` | Unknown. Possibly a loop number (`1`), hit count (`04`) and signal (`423`) |
| 27 | 4 | `44BD` | Hex counter, up by 1 per passing |
| 31 | 6 | `261202` | Date, YYMMDD |
| 37 | 2 | `A9` | Checksum: sum of the first 37 bytes, modulo 256, in hex |

## Decoder: the MyLaps ProChip Smart Decoder

We tested one MyLaps ProChip Smart Decoder, software 3.5.0. It reports its model as `apex_lite` in its session with T&S, and as `APEXL` in discovery. Other decoders or software versions may behave differently.

### Ports

| Port | Direction | Use |
| --- | --- | --- |
| UDP 8001 | T&S broadcasts; the box replies | Discovery, text |
| UDP 5403 | T&S broadcasts from port 5303; the box replies to 5303 | Discovery, binary (P3) |
| TCP 3009 | T&S connects to the box | The T&S session, encrypted |
| TCP 5403 | Any client connects to the box | Passings and status (P3), not encrypted |

T&S broadcasts discovery to the subnet broadcast address, then again to `255.255.255.255` 3–4 seconds later, about every 19 seconds, even while a session is open. On a network that blocks broadcasts, T&S will not find the box.

### Discovery on UDP 8001

T&S sends the 5 characters `0 1 A`. The box replies with 132 bytes of ASCII text containing, in this order:

- the device ID, for example `0A1B2C`
- `0` (unknown)
- the IP address, netmask and gateway
- the name, for example `Device-0A1B2C`, then a zero byte
- `8 V1.22 FULL V3.00 V0.01` (versions; exact meaning unknown)
- the MAC address, `2 1` (unknown), and the MAC address again
- the model, `APEXL`, then a zero byte

It is a quick way to find a box whose address is unknown.

### The T&S session on TCP 3009

The box speaks first with two plain-text lines:

```
Box: hello;;;<12 hex digits>;Device-<ID>;3.5.0;apex_lite;<MAC>;protToolkitDevice;0.3
T&S: hello;ok;;;;Timing and Scoring;protToolkitDevice;0.2
```

Every line after that is base64 of encrypted data: always a multiple of 16 bytes, with repeated 16-byte blocks, which suggests a 128-bit block cipher (possibly AES) in ECB mode. The box sends 80 bytes and T&S replies with 16, probably a key exchange.

From message sizes and the order of actions we could still tell what was happening (sizes after base64 decoding; meanings are probable, not certain):

| From the box | Reply from T&S | Probable meaning |
| --- | --- | --- |
| 32 | 16 | Heartbeat, about every 6 s |
| 64 | 16 | Gun start |
| 64 | 32 | One passing |
| 112 | 32 | Two passings |
| 336 or 352 | 16 or 32 | Part of a data file |

Loading all data files moved about 1.75 MB in 23 seconds.

### P3 message format

The box uses P3 for the discovery on UDP 5403 and for the data on TCP 5403. Messages are binary, and numbers are little-endian:

| Offset | Length | Meaning |
| --- | --- | --- |
| 0 | 1 | Start, `8E` |
| 1 | 1 | Version: `02` from the box, `00` in the T&S discovery request |
| 2 | 2 | Length of the whole message |
| 4 | 2 | CRC |
| 6 | 2 | Flags, `0000` |
| 8 | 2 | Type: `0001` passing, `0002` status, `0016` network settings |
| 10 | | Fields: 1-byte ID, 1-byte length, value |
| last | 1 | End, `8F` |

Field `81` is the device ID in every message from the box. P3 may escape `8D`/`8E`/`8F` inside data with `8D`; we never saw it, so use the length field rather than scanning for `8F`.

**The CRC is not standard CRC-16/CCITT-FALSE**, although it uses the same polynomial (`1021`) and start value (`FFFF`). It covers the whole message, start and end bytes included, with the CRC field set to zero, and each byte is shifted into the low end of the register:

```
crc = FFFF
for each byte:
    crc = (crc << 8 | byte) xor table[crc >> 8]   (16 bits; index uses the old crc)
```

`table` is the usual lookup table for polynomial `1021`. This matched every passing, status and discovery message we checked.

Example, a status message (device ID changed): `8E 02 1F 00 E5 EA 00 00 02 00 01 02 0D 00 07 02 0F 00 06 01 01 0A 01 00 81 04 2C 1B 0A 00 8F`

### Discovery on UDP 5403 (P3)

The request contains empty fields, and the box replies with the values filled in. IPv4 addresses are in reverse byte order, except in field `85`.

| Field | In the request | In the reply |
| --- | --- | --- |
| `05` | Empty | The address of the T&S computer; possibly the DNS or NTP server, which was the same computer |
| `06` | Empty | `00` (unknown) |
| `08` | Empty | IP address of the box |
| `09` | Empty | Netmask |
| `0A` | Empty | Gateway |
| `0E` | Empty | Not in the reply |
| `85` | IP address of T&S, then 4 zero bytes | The same value |
| `81` | Not in the request | Device ID, 4 bytes |

### Data on TCP 5403 (P3)

A client connects and the box starts sending immediately. The client sends nothing: no login, no requests, no acknowledgements.

**Passing (`0001`)**

| Field | Length | Example | Meaning |
| --- | --- | --- | --- |
| `01` | 4 | 220671 | Passing number, up by 1 per passing |
| `03` | 4 | 116275602 | Transponder number |
| `0A` | 8 | `TN-12306` | Transponder code, ASCII (the exporter drops the `-`) |
| `05` | 2 | 182 | Probably signal strength |
| `06` | 2 | 13 | Probably hit count |
| `04` | 8 | 2026-12-24 12:17:58.111489 | Microseconds since 1970-01-01, **local time** |
| `08` | 2 | 0 | Probably flags |
| `81` | 4 | | Device ID |

**Status (`0002`)** repeats continuously, with or without passings. The interval was not measured.

| Field | Length | Values | Meaning |
| --- | --- | --- | --- |
| `01` | 2 | 7 to 13 | Probably background noise |
| `07` | 2 | 15, 16 | Probably temperature in °C |
| `06` | 1 | 1 | Unknown, possibly GPS status |
| `0A` | 1 | 0 | Unknown, possibly the number of satellites |
| `81` | 4 | | Device ID |

**No gun start.** We fired the gun several times. The box's display showed it, but only status messages arrived. We did not try to request gun starts: **do not send unknown commands to the box**, as some may change settings or erase passings.

## FinishLynx AMB and MYLAPS X2 devices: not P3

FinishLynx's LapTime options include two device types that connect to a decoder directly: **AMB** and **MYLAPS X2**. Both default to TCP port **5100**. We wanted to know whether either could read our box's P3 stream, so that FinishLynx could get passings without T&S.

### How we tested

- `nc -vz <box> 5100` failed: the box does not accept connections on 5100.
- With the device's port set to 5403 and pointed at the box, FinishLynx showed **Not Loaded**.
- We then ran a test server on a Mac on the timing LAN, listening on 5100, and set each device type to **Network (connect)** to that address with **Sync Source** set to **External**. FinishLynx must be restarted after the device settings change, or the device stays Not Loaded.

### The AMB text protocol

Both device types use the same protocol. It is an AMB text protocol from before P3. It has no single official name; open-source projects call it "AMBrc", "RC-4 text", "P98" or "P9.8", and some decoder menus reportedly call it "Enhanced". FinishLynx is the TCP **client**; the decoder listens.

**From the decoder to FinishLynx.** Each line is ASCII: byte `01` (SOH), then tab-separated fields, each followed by a tab, then `x` and the checksum as 4 uppercase hex digits, then CR LF.

```
<01>#<TAB>decoder<TAB>sequence<TAB>noise<TAB>0<TAB>x<CRC><CR><LF>
<01>@<TAB>decoder<TAB>sequence<TAB>transponder<TAB>seconds<TAB>hits<TAB>strength<TAB>status<TAB>x<CRC><CR><LF>
```

| Field | Example | Meaning |
| --- | --- | --- |
| `#` / `@` | | `#` status, `@` passing |
| decoder | `20` | Decoder ID. FinishLynx learns it from the first message |
| sequence | `3` | Message number, up by 1 per message, shared by status and passings |
| noise | `13` | Background noise, shown in FinishLynx's status bar |
| transponder | `116275602` | Transponder **number**, not the code such as `TN-12306` |
| seconds | `64.406` | Seconds since the decoder's zero point, 3 decimals |
| hits, strength | `24`, `216` | Shown in FinishLynx's status bar |
| status | `2` | We sent `2`; its meaning is not known |

Lines that FinishLynx accepted:

```
<01>#<TAB>20<TAB>1<TAB>13<TAB>0<TAB>x4049<CR><LF>
<01>@<TAB>20<TAB>9<TAB>103879677<TAB>64.406<TAB>24<TAB>216<TAB>2<TAB>xE74D<CR><LF>
```

**The checksum is the same CRC as P3** (see [CRC](#p3-message-format) above), calculated over the bytes after the SOH up to and including the last tab before the `x`.

**From FinishLynx to the decoder.** Requests are ASCII: byte `01`, comma-separated fields, then CR LF, with no checksum:

```
<01>?,-1,0,37,0,5291893,
<01>?,20,0,37,0,5291893,
<01>?,20,0,5,0,
```

- FinishLynx says nothing until the decoder speaks first.
- The second field is the decoder ID. It is `-1` until FinishLynx has received a message with an ID; after that it uses that ID.
- While the ID is `-1`, FinishLynx sends the `37` request 5 times, about 2 seconds apart. Once it knows the ID, it sends `37` and then `5`, once each.
- FinishLynx sends them when a race is **opened or switched to**, not when it starts. With External sync, a race start sent nothing.
- The meaning of `37` and `5` is not known. They are probably setup, such as clearing the decoder. We sent no replies, and FinishLynx did not seem to need any.

**Times.** FinishLynx shows the decoder's seconds unchanged as the race time: `64.406` appeared as a split of `1:04.406`. With External sync, it therefore expects the decoder to have zeroed its clock at a gun the decoder detected itself.

### P3 is ignored

Over one connection, during one race, we sent:

| Format | Transponder | Noise | Shown by FinishLynx |
| --- | --- | --- | --- |
| P3 status and passings, exactly as our box sends them | `11111111` | 77 | No |
| AMB text status and passings | `22222222` | 55 | Yes |

The result was the same for AMB and for MYLAPS X2. Neither device type reads P3.

### Why the box cannot feed FinishLynx directly

| | FinishLynx AMB / MYLAPS X2 expects | Our box provides |
| --- | --- | --- |
| Port | 5100 | 5403; 5100 does not accept connections |
| Format | AMB text | Binary P3 |
| Times | Seconds since the race start | Microseconds of local time of day |
| Race start | Decoder zeroes its clock at its own gun | No gun on P3 |

Something must translate between them: T&S, as today, or a bridge that reads P3 and writes AMB text. A bridge would still need a gun start from somewhere.

## What this means for meets

- Keep **T&S running and exporting** to FinishLynx on TCP 3097. It is the only readable source of gun starts.
- Leave **broadcast traffic** enabled on the timing LAN so T&S can discover the box.
- Do not set FinishLynx's LapTime device to AMB or MYLAPS X2 for our box. Use the **MYLAPS** device type with the T&S exporter.
- If something reads passings straight from the box on TCP 5403, it must sort by time and treat times as local, and it still needs the gun from elsewhere.

## Still unknown

- Whether T&S and a P3 client can both be connected and both receive every passing.
- Whether the box resends passings that occurred while no client was connected.
- Whether the gun start and passings are timed by the same clock in the box.
- How a client could request gun starts over P3, if at all.
- Whether our box has a menu setting that turns on the AMB text output on 5100.
- What FinishLynx's `37` and `5` requests do, and what it sends to the decoder with **Internal** sync at a race start.
- The meaning of the `status` field and the last `0` of the status line in the AMB text protocol.
- The meaning of the unknown middle 8 characters of the exporter's passing record.
