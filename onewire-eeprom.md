# 1-Wire Protocol & EEPROM — Background

## What is 1-Wire?

1-Wire is a serial communication protocol (Maxim/Dallas Semiconductor) that uses a
single data line (plus ground) to talk to one or more slave devices — no separate
clock line, unlike SPI or I2C. Timing is everything: bits are encoded as precisely
timed low pulses on the shared line, and the master controls all timing slots.

Basic transaction shape:

1. **Reset pulse** — master pulls the line low for a minimum duration, then releases it.
2. **Presence pulse** — any slave device on the bus responds with a low pulse,
   telling the master "something is here."
3. **ROM command** — master issues a command (e.g., Read ROM, Match ROM, Skip ROM)
   to address a specific device by its unique 64-bit ROM ID, or address all devices
   at once.
4. **Function command** — device-specific commands (e.g., read memory, write memory,
   compute CRC).

Because there's only one wire, timing slots for a "1" bit and a "0" bit differ only
in how long the line is held low within a fixed time window — the master samples at
a specific point to distinguish them.

## Why 1-Wire for AutoID?

It's attractive for board identification because it needs only one signal pin plus
ground, can be parasitically powered off the data line itself, and lets you attach a
small EEPROM per board/module that carries an identity that survives power cycles
without needing a battery or separate ID scheme.

## Some common 1-Wire EEPROM / ID chips

A few well-known parts in this general space (single-wire, EEPROM or ROM-based
identity chips):

- **DS2431** — 1024-bit EEPROM, four 256-bit pages, scratchpad-and-copy write scheme.
- **DS2433** — larger EEPROM variant (4096-bit), same family conventions.
- **DS28E07** — EEPROM-based, often used for module/board ID and authentication use cases.
- **DS2401** — silicon serial number chip (ROM-only, no user EEPROM), used purely for
  unique identification rather than storing arbitrary data.

The specifics below describe the general pattern shared by the EEPROM-based parts
in this family.

## DS243x-family memory organization

A typical part in this family is a 1024-bit (128-byte) EEPROM organized as four 256-bit (32-byte)
memory pages. Key things relevant to AutoID-style use:

- **Scratchpad + copy mechanism**: writes go into a temporary scratchpad first, then
  get copied to the actual EEPROM memory with a separate command — this two-step
  process protects against partial/corrupted writes if power is lost mid-write.
- **64-bit factory-lasered ROM ID**: every device in the family has a globally unique ID burned in
  at the factory, usable to distinguish multiple 1-Wire devices on the same bus.
- **User-programmable pages**: the CID and MBType values used for AutoID are written
  into these general-purpose EEPROM pages at known offsets, and read back the same way.

## Why "word select" and address decode matter here

On the FPGA side, the raw bits coming off the 1-Wire bus land in a shift register/
buffer, but the *host* doesn't want raw serial bits — it wants to read a specific
32-bit word over PCIe at a specific memory-mapped address. That means there has to be
logic in between that:

1. Decodes which PCIe address was requested.
2. Maps that address to *which word* of the 1024-bit EEPROM image to expose
   (the "word select" step).
3. Presents the right 32 bits, in the right byte order, on the PCIe read data bus.

Each of those three steps is a place a bug can hide — and in this case, all three
had one. A stuck word-select signal means every read returns the same word
regardless of address. A many-to-one address remapping (like an unintended `/4`)
means distinct requests silently alias to the same word. And a byte-order/shift
mismatch means even the *correct* word comes out with its bytes scrambled relative
to what the reading software expects (e.g., byte 0 expected at bits `[7:0]`, but
actually placed at the opposite end of the buffer due to shift direction).

## General lesson

When a multi-stage data pipeline (serial receive → buffer → address decode → word
select → output mux) produces wrong data, the fastest way to debug it is to verify
each stage in isolation — confirm the right word is being *selected* before worrying
about whether the *bytes* in that word are ordered correctly. Fixing bugs "from the
end of the pipeline backward" wastes time chasing symptoms of an earlier-stage bug.
