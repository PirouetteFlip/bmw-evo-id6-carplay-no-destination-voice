한국어: [README.md](README.md)

# BMW EVO ID6 CarPlay: Voice Guidance Without a Destination

PirouetteFlip · License [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (credit the author, noncommercial use only, share under the same license)

## What does this fix?

On BMW cars with EVO iDrive 6, when you use CarPlay navigation **without a destination** (free driving, called "안심주행" in Korean navigation apps), voice prompts such as speed camera alerts are silent. As soon as you set a destination, the voice comes back. It happens with every app (Tmap, Naver Map, Apple Maps, and so on).

With this patch, **CarPlay voice prompts play even without a destination.** Music, phone calls and the built-in navigation keep working normally.

Many users have applied it to their own cars, either by hand or with programs built from this method, and confirmed that it works without problems.

## Why was there no sound?

The head unit has a rule: "only send CarPlay voice prompts to the speakers while CarPlay is guiding a route." Free driving is not route guidance, so even though the iPhone sends the voice prompt, the head unit never connects it to the speakers.

## How is it fixed?

In the head unit's `Connectivity` file, **only that one check is removed.** The change is a single instruction (4 bytes).

- Inside a function called `handleAltAudioUpdate`, there is a "skip if not guiding a route" instruction (`beq`).
- Replace it with "do nothing" (`NOP`, bytes `00 00 a0 e1`), and the voice prompt is connected whether or not a route is active.

**The file location and the byte position differ between cars (firmware versions).** Don't reuse someone else's position. Find this function and its `beq` in your own car's file and change it there. How to find it is in [More details](#more-details) below.

## Before you start

- This replaces an executable on the head unit. **Always keep a backup of the original**, and work with the car parked.
- You do this at your own risk.
- You need SSH access to the head unit. (How to enable SSH is not covered here.)
- A firmware update or coding that replaces the file removes the patch; just apply it again.

## Steps (summary)

1. Connect to the head unit over SSH and find where your car's `Connectivity` file is. (Author's car: `/opt/conn/bin/Connectivity`)

   Method 1. Check the path of the running program
   ```
   pidin arg | grep -i connectivity
   ```
   Method 2. Search for the file
   ```
   find /opt /fs -name 'Connectivity*' 2>/dev/null
   ```
2. Copy the original out as a backup.
   - **Via USB**: copy it to a USB stick plugged into the car. (`cp <path to Connectivity> /fs/usb0/`)
   - **If a computer is connected to the car**: transfer it straight to the computer over SSH (an SFTP program such as WinSCP or FileZilla, or `scp`).
3. In the file, find the `beq` instruction inside the `handleAltAudioUpdate` function and change it to `00 00 a0 e1` (NOP).
4. Put the modified file back into the car the same way (USB or computer) and replace the original. The location of this file is normally **read-only** (writing is blocked), so you briefly allow writing and then lock it again:<br>
   1\) **Allow writing**: `mount -uw /fs/sda0`<br>
   2\) **Replace**: rename the original to `Connectivity.orig` in the same folder, then put the modified file in as `Connectivity`. Set its permissions to match the original (`chmod 775`).<br>
   3\) **Back to read-only**: `mount -ur /fs/sda0`

   `/fs/sda0` is where this file lives on the author's car. The exact commands are in step 4 of "Patching directly in the car" under [More details](#more-details).
5. Reboot the head unit, start CarPlay navigation without a destination, and check that the voice prompts play.

## Undo

As when replacing, allow writing (`mount -uw /fs/sda0`), rename `Connectivity.orig` in the same folder back to `Connectivity`, then return to read-only (`mount -ur /fs/sda0`). Reboot and everything is back to the original. The backup on your USB stick or computer is your last safety net.

## More details

Open these only if you need them.

<details>
<summary><b>Root cause (what the logs show)</b></summary>

- With a destination set, the CarPlay log shows `Navigation Owner : Apple Device`, and only then is the voice prompt path connected (`sourceID=23 → sinkID=4` on the jacinto side).
- In free driving it shows `Navigation Owner : None`, and this connection never appears.
- Even in free driving, the voice prompt (Alt Audio) stream itself reaches the head unit. Only the connection to the speakers is missing.
- The built-in navigation voice (`sourceID=17 → sinkID=4`) is always connected, so it is not affected.
- These lines are written to the omap-side log by the CarPlay connection library (`libconn_carplay.so`). Compare them with and without a destination to confirm you have the same symptom.

</details>

<details>
<summary><b>The code being changed</b></summary>

`handleAltAudioUpdate` is called when the CarPlay voice prompt state changes. Simplified:

```
handleAltAudioUpdate(duckAudio, connectionID):
    log(bDuckAudio, mConnctionID, CountBuildHighSync, TurnByTurn)
    turnByTurn = CarPlay route guidance state   # 0 in free driving

    if turnByTurn == 0:                         # cmp r0,#0 ; beq  ← skips here
        return                                  # no voice path requested → silent

    requestBuildHighSyncConnection              # request voice path (source 23 → sink 4)
```

Replacing the `beq` right after `cmp r0,#0` with a NOP removes the skip, so `requestBuildHighSyncConnection` always runs.

</details>

<details>
<summary><b>Finding the position in your own car's file</b></summary>

1. Get the `Connectivity` file onto a computer: copy it via USB, or if a computer is connected to the car, pull it directly with SFTP/`scp`.
2. Open it in a disassembler (Ghidra, IDA, etc.). It is 32-bit ARM, little-endian. You can also show the file to an AI and ask it to find the same spot.
3. Search for the string `handleAltAudioUpdate` (or the log text `TurnByTurn`) and go to the function that uses it.
4. In that function, find the `cmp r0, #0` + `beq` pair right after the route guidance state is read. If the code reached when the `beq` does not jump calls `requestBuildHighSyncConnection`, you have the right one.
5. Note the file offset of that `beq`. Its bytes look like `?? ?? ?? 0a` (last byte `0a`).
6. Change those 4 bytes to `00 00 a0 e1`. The file size must stay the same.

Author's car, for reference (yours may differ):

| Item | Value |
| --- | --- |
| Car | BMW F33 LCI (Korea), EVO iDrive 6, 6WB cluster |
| File | `/opt/conn/bin/Connectivity` (7,529,956 bytes) |
| Original SHA-256 | `17a31d3cabfb4d1d3ae535d85d4e1999ef999d57de3face258401d4396641d5f` |
| `beq` offset | `0x4FC44C` (block 1306899 with `dd bs=4`) |
| Surrounding bytes | `2c 30 93 e5  33 ff 2f e1  00 00 50 e3  [19 00 00 0a]  24 30 94 e5` |
| After patch | `[19 00 00 0a]` → `00 00 a0 e1` |

</details>

<details>
<summary><b>Patching directly in the car (SSH commands, no computer)</b></summary>

Use this when you already know the offset. The author did it this way from a terminal app on an Android phone. The car's shell has no `hexdump`, `xxd`, `python`, etc., so only `dd`, `sed -n l` and the ksh built-in `print` are used.

Below, `FILE` is the path of `Connectivity` on your car and `N` is the `beq` offset ÷ 4. `/fs/sda0` is the partition holding that file on the author's car (read-only by default).

```
# 0. Check the position: beq ends in byte 0a, so the output is split over two lines
dd if=FILE bs=4 skip=N count=1 | sed -n l

# 1. USB backup
cp FILE /fs/usb0/t_Connectivity.orig

# 2. Make the 4-byte NOP (/dev/shmem is RAM)
(dd if=/dev/zero bs=1 count=2 2>/dev/null; print -n '\0240\0341') > /dev/shmem/t_nop

# 3. Patch a copy in RAM, then check (same size, output \000\000\240\341$)
cp FILE /dev/shmem/t_Conn_patched
dd if=/dev/shmem/t_nop of=/dev/shmem/t_Conn_patched bs=4 seek=N conv=notrunc
ls -l FILE /dev/shmem/t_Conn_patched
dd if=/dev/shmem/t_Conn_patched bs=4 skip=N count=1 | sed -n l

# 4. Replace (keep the original as .orig)
mount -uw /fs/sda0
cp /dev/shmem/t_Conn_patched FILE.new && chmod 775 FILE.new
mv FILE FILE.orig && mv FILE.new FILE
mount -ur /fs/sda0

# 5. Reboot
```

Undo:

```
mount -uw /fs/sda0
cp FILE.orig FILE.rst && mv FILE.rst FILE
mount -ur /fs/sda0
```

- `Connectivity` is not restarted automatically if it dies (`MaxProcessRestarts=0`), so apply the change with a reboot.
- The car has no `chown`, so the file owner becomes root; no problems were seen.
- Log check: within 10 seconds after a voice prompt, run `on -f hu-jacinto sloginfo | grep "sourceID=23"`

</details>

<details>
<summary><b>Other approaches that did not work</b></summary>

- `NativeNaviSupported=NO` in `carplay.ini`: no change
- Removing the AltAudio line in `carplay.ini`: broke CarPlay audio entirely (reverted)

</details>

## History

| Date | Change |
| --- | --- |
| 2026-11-25 | First version. Verified on one BMW F33 LCI |
| 2026-11-30 | Reflects results from many users. Rewritten to find the position in each car's own file, with a plain explanation separated from the details |
