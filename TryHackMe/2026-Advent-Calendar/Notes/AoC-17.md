# Unwrap the Evidence
## Introduction
In the dark, McSkidy manages to recover a single file the bandits left behind on a machine at the power grid, but it is damaged, and nothing will open it.

That file is the only lead. Hidden inside it is the intel McSkidy needs to strike back and switch the town's power back on. Your job, as her last line of defence, is to bring that file back to life and pull out every secret it is hiding.

This is digital forensics: the art of examining a file the way a detective examines a crime scene, looking for what was left behind, what was hidden, and what it can tell us about what happened.

## Bringing the Evidence Back to Life
A corrupted file refuses to open, and to a casual observer it looks like useless junk. But a forensic investigator knows that the data is usually still intact, and that a corrupted file can often be repaired and read. There are several ways an attacker can corrupt a file. They might tamper with bytes deep inside it, or they might damage the magic bytes at the very start. In this task, we will focus on the second and most common case. To understand it, we first need to understand how a computer decides what a file actually is.

### How a Computer Knows What a File Is
Different systems decide what a file is in different ways, and forensic tools in particular look inside the file rather than trusting its name. What they read are the very first few bytes of the file, a hidden signature called the magic bytes (sometimes called a "file signature"). 

Here are a few common ones:
| File Type | Magic Bytes (Hex) | Readable Maker |
|---|---|---|
| JPEG image | `FF D8 FF` | JFIF/Exif | 
| PNG image | `89 50 4E 47` | PNG |
| PDF document | `25 50 44 46` | %PDF | 
| ZIP archive | `50 4B 03 04` | PK | 
The attacker's trick is now clear. If you damage those first few bytes, every program checks the signature, fails to recognise it, and refuses to open the file, even though all the real data inside is perfectly intact. The investigator's job is to work out what the file really is and restore that signature.

Two ways to identify the file: 
- "Magic Bytes" 
- "Readable Marker"

Sometimes an attacker only damages part of the signature, so a few of the original magic bytes survive, and you can match those surviving bytes directly against the table. 

Other times the attacker wipes the whole signature, and no magic bytes are left at the start. 

In that case, you identify the file from the readable marker on the right-hand side (like JFIF or %PDF), find that file type in the table, and restore its full signature. Keep both approaches in mind, you will need them.

### Walking Through an Example
Suppose we recover a file with no extension and try to open it, but it will not open. Our first step is to ask the system to identify it, using the `file` command.

`file` - inspects the contents and reports the type of file it is

If the output is `data` then the computer has no idea what file type this is. This can confirm the file has been tampered with.

`xxd` - displayes the file as a raw hexadecimal on the left and any readable text on the right

```
xxd suspect_file | head -2 
```
Specifically outputs the first couple of lines 

We can look for out magic bytes in these first lines and plain text confirmation as well.

`hexedit` - lets you view and repair individual bytes 

```
hexedit suspect_file
```

Tip for using hexedit: the cursor starts on the very first byte. Use the arrow keys to move to the byte you want to change, then simply type the new hex value over it (for example, type 25 to set the first byte to 25). When you are finished, press Ctrl + X to exit, then press Y to save your changes. If you ever want to leave without saving, press Ctrl + C.

After restoring the missing byte, running `file` again confirms the repair.

The file is recognised again, and it will now open normally. That is the whole technique: find whatever the file leaves behind (surviving magic bytes, or the readable marker), identify the true type from the table, and restore the correct signature.

### Section Questions: 
When you first run the file command on the evidence (before repairing it), what does the system report the file type as? **data**

What type of file is the evidence? **JPEG**

What is the full magic byte signature (in hex) you restored to revive the evidence file? **FF D8 FF**

What did the bandits name this operation? **OPERATION-BLACKOUT**

## What the File Remembers
A file quietly records a great deal of information about itself, and a forensic investigator knows to look for it. For a photograph, this can include the exact moment it was taken, the device that took it, and sometimes even the location where it was captured.

metadata - data about data

For photos metadata is stored in a standard called EXIF (Exchangeable Image File Format)

### Walkting Through an Example

`exiftool` - reads and displays the hidden metadata inside a file

The command alone can have a lot of data to sort through a few helpful specific fields:

| Field | Explanation | Default output | 
|---|---|---|
| `-DateTimeOriginal` | provides the GPS position | typically in the local timezone
| `-GPSPosition` | provides the original time and date | degrees, minutes, and seconds |
> coordinates that are ready to paste into a map | show them in decimal form using the -c option with "%.6f"

EXAMPLE:
```
exiftool -c "%.6f" -GPSPosition seized_photo.jpg
```
> W is (-) and E is (+)

### Section Questions: 
What is the original date and time the grid_dump photo was taken? (Format: YYYY:MM:DD HH:MM:SS) **2026:12:15 03:47:22**

Paste the GPS coordinates into a mapping service. Which city do they point to? **London**

## The Bandits' Hidden Stash
Skilled attackers rarely leave important information sitting in the open. They hide it.

### Finding Hidden Text
`strings` - scans through a file's raw bytes and prints out anything that forms readable text

A normal photo does not contain another file's name. Seeing one here strongly suggests that a whole file has been hidden inside this image. 

### Finding a File Hidden Inside Another File

`binwalk` - searches through a file looking for the signatures of other files buries inside it
```
binwalk captured_image.jpg
```

binwalk reports the exact type of the buried file, a Zip archive. Notice that the file inside the zip happens to be called secret_note.txt, but the hidden file itself, the thing concealed in the image, is a Zip archive. 

If the zip files are not protected and we can easily `unzip` with the self titled command.

```
unzip captured_image.jpg
```

But attackers often lock a hidden archive with a password. When that happens, binwalk will describe the archive as encrypted, and unzip will refuse to open it until you supply the password using the -P option, like this: unzip -P thepassword file.jpg


### Section Questions:
What password did you find hidden inside the file? **bl4ck0ut**

According to the binwalk output, what type of file is hidden inside the image? **ZIP**

According to the recovered note, what is the IP address of the GET Bandits' control server? **10.10.13.37**

According to the note, what must be disabled to restore the power? **grid lockout**

### Debrief
Win
You repaired the corrupted evidence, extracted its metadata, unlocked the embedded archive and read the recovered orders.

Completing the chain from corrupted file to recovered intel shows end-to-end evidence handling.

Flow:
- Repaired file signature with hexedit
- Extracted EXIF time and GPS
- Unzipped embedded archive and read orders.txt

You navigated to the evidence, identified it as unknown data and inspected its header bytes before attempting repair.

Confirming the corruption before editing keeps the repair grounded in evidence.

Flow:
- Navigated to Desktop and listed evidence
- Identified file type as data
- Inspected header bytes with xxd

Improvement: 
Two cd commands with stray bracket characters failed, costing time before you returned to a valid path.

Malformed paths waste time and can mask real errors during evidence handling.

Flow:
- Typed cd with a trailing bracket
- Command failed with exit code -1
- Recovered by cd /home/ubuntu

Action: 
• Practice exiftool field and format syntax
  Test exiftool -c and tag selection on sample images to confirm flag syntax before running it on evidence.