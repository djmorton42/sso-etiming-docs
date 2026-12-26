---
title: "FinishLynx remote control: what we learned"
description: "How the FinishLynx remote-control protocol behaves on our equipment, and how to use it to open a race, locate times in the image, and export the camera images."
---

# FinishLynx remote control: what we learned

FinishLynx can be driven over TCP with its **remote-control protocol**: open an event, move the hash line, read image details, and export a camera's image. Together these let another program export a race's finish image and find the pixel column of any time in it, for example to draw its own lines and labels.

This page records how the protocol behaves in practice. Several points differ from what the protocol document suggests. Everything here was confirmed on our FinishLynx in December 2026 unless it says otherwise.

## Before you start

- **Use a FinishLynx that is not scoring or capturing.** Remote commands open events and change the zoom and hash line in the FinishLynx you connect to.
- **Turn on remote control** in that FinishLynx, over TCP, and note its port. Connect to it on the same computer (`127.0.0.1`) or over the network.
- **Know its folders.** You need the full path of each event's `.evn`, and the **output folder** (where FinishLynx writes `.lif` files), because exported images go there.
- **Opening an event does not lock it.** The files can be opened where they are, without copying them first.

## Packets

- A command is ASCII `Name=Value;` pairs, for example `Command=ImageGetInfo;Window=1;Options=;`
- **End each command with CR alone (`0x0D`), not CR LF.** The protocol document says a packet ends with CR LF, and that an empty line repeats the last command. FinishLynx runs the command at the CR, then reads the LF as an empty line and **runs the command a second time**. With CR alone, each command runs once.
- FinishLynx **echoes** the command, then sends one reply line: `Reply=Ok;…`, `Reply=Error;` or `Reply=Unknown;`. There are no error details.
- The echo and reply come together, **when the command has finished**. Exporting a wide camera image took over a second.
- **Replies have no request id.** To match a reply to its command, take only the `Reply=` line that comes **after the echo** of the command you sent. Anything before the echo is left over from an earlier command. This matters most if anything ever sends CR LF: the repeated command's reply arrives just before the next command's echo, and looks like the reply to that command.
- The protocol document mentions XOFF/XON to stop the echo. Its example stops all output, replies included. We keep the echo on, since it's the only way to match replies.

## Values and paths

- **Don't quote paths.** `File="C:\…\M 1000 Semi 38D (38D-1-1).evn";` made FinishLynx show "error opening file": it treats the quotes as part of the name. Unquoted paths with spaces and parentheses work. The protocol allows quoted values, so quote only a value that contains `;`.
- **`EventOpen` needs a full path.** A file name alone replies `Error`: FinishLynx doesn't look for it in its events folder.
- **`ImageExport` needs a name only.** It writes `<name>.jpg` to FinishLynx's output folder. A full path replies `Error`, even to a writable folder.

## Exporting a race's image and finding times in it

| Step | Command | Reply and notes |
| --- | --- | --- |
| Open the race | `Command=EventOpen;File=C:\…\Events\M 1000 Semi 38D (38D-1-1).evn;` | `Ok` once the event and its images are loaded. |
| Count the cameras | `Command=ImageGetInfo;Window=n;Options=;` for n = 1, 2, … | `Ok` for each camera's window. A window that doesn't exist replies **`Unknown`**. |
| Native zoom | `Command=ImageDraw;Window=w;Zoom=100%;` | At 100%, one pixel column is one captured frame. |
| Image details | `Command=ImageGetInfo;Window=w;Options=;` | An empty `Options` returns every value: `ImageSize`, `Orientation`, `Rate`, `FirstTime`, `LastTime`, `Hash`, `Time`, and more. |
| Place a time | `Command=ImageDraw;Window=w;HashTime=1:45.121;` | Moves the hash line to the frame nearest that time. |
| Read its column | `Command=ImageGetInfo;Window=w;Options=96;` | `Hash=x,y`, with x the column, and `Time`, the frame's time. `Options` is a bit mask: 32 = Hash, 64 = Time. |
| Export the image | `Command=ImageExport;Window=w;Area=0a,0a,-1a,-1a;File=race38D-cam1;` | Writes `race38D-cam1.jpg`, the whole image at the current zoom, to the output folder. |

Repeat the last four steps for each window. A full `ImageGetInfo` reply looks like:

```
Reply=Ok;Orientation=Right;Zoom=200%;ImageSize=5867,1279;Origin=2553,330;WindowSize=728,447;Hash=3060,694;Time=3:01.7886;Rate=1000;FirstTime=2:46.8726;LastTime=3:16.5986;
```

## What we confirmed

- **The hash column matches the exported image.** At 100% zoom the JPEG is exactly `ImageSize`, and its column x is the `Hash=x` column, for cameras facing either way. Lines drawn there were on the skaters on both cameras.
- **`HashTime` is accurate to one frame.** `2:46.9000` placed the hash at the frame at `2:46.9006`, at 1000 fps.
- **Time to column is not linear.** Our cameras use auto-capture, so stretches without motion are cut out of the image. Only FinishLynx knows where a time falls, so ask with `HashTime` for every time you need.
- **A time in a capture gap** lands on the nearest frame. You can spot this when the returned `Time` is more than a frame or two from the time you asked for.
- **Orientation:** with `Orientation=Right`, later times are further **left** in the image.
- **`Hash` is in image coordinates** at the current zoom, not window coordinates.
- **`Ok` doesn't prove the result is right.** An export with the hash at a time outside `FirstTime`–`LastTime` still replies `Ok`. Check times against that range, and check the JPEG's size.
- **The exported JPEG has no overlays**: no hash line and no labels.

## Sending commands by hand

Any raw TCP client works if it can send CR alone. Telnet and PuTTY in their usual modes send CR LF, so every command would run twice. On a Windows computer without other tools, PowerShell can send one command and print the reply:

```powershell
$c = [System.Net.Sockets.TcpClient]::new('127.0.0.1', 7001)
$s = $c.GetStream()
$b = [Text.Encoding]::ASCII.GetBytes("Command=ImageGetInfo;Window=1;Options=;`r")
$s.Write($b, 0, $b.Length)
Start-Sleep -Seconds 2
$buf = New-Object byte[] 65536
[Text.Encoding]::ASCII.GetString($buf, 0, $s.Read($buf, 0, $buf.Length))
$c.Close()
```

Change the port to the one set in FinishLynx.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Connection refused | FinishLynx isn't running, remote control is off, or the port is different. |
| FinishLynx shows "error opening file" | The path was quoted, or isn't a full path. |
| `EventOpen` replies `Error` | Only a file name was sent, or the `.evn` isn't at that path. |
| `ImageExport` replies `Error` | A path was sent instead of a name. |
| `Unknown` to a command that works when sent alone | A late reply from an earlier command was read as this one's. Usually commands are ending with CR LF and running twice. |
| An exported image can't be found | It's in FinishLynx's output folder, not the folder you expected. |
