# 1-Wire EEPROM Motherboard AutoID — Debugging Case Study

A write-up of a real debugging effort on an industrial FPGA board (Xilinx Artix-7),
where the motherboard AutoID feature — which reads a 1-Wire EEPROM (DS243x-family style) to identify
board type and calibration ID — was returning corrupted data. This is a case study,
not a code dump: it documents the reasoning, the bugs, and the fixes.

> Context: done during an embedded/mixed-signal internship. Company-specific code and
> signal names are not reproduced here — this focuses on the debugging methodology and
> the general 1-Wire/EEPROM concepts involved, which are broadly applicable to anyone
> working with DS243x-family chips.

## The problem

The board has a "motherboard AutoID" feature: a 1-Wire EEPROM (DS243x-family style) soldered onto the
board carries a **Chip ID (CID)** and **Motherboard Type (MBType)**, meant to be read
back over PCIe by the host so software can auto-detect what hardware it's talking to.

Readback was wrong — CID/MBType came back garbled/incorrect, not matching what was
actually programmed into the EEPROM.

## My role

I was debugging the FPGA-side logic that shuttles data from the 1-Wire master into a
PCIe-readable register space, isolating why the values coming out over PCIe didn't
match the values physically stored on the EEPROM.

## Root causes found

Three independent bugs, all in the "get the right byte to the right place" path:

1. **`word_sel` stuck at 0 for all reads** at the register address used for AutoID
   reads. The word-select signal that should pick which 32-bit slice of the EEPROM
   image to expose was never actually changing — every read returned the same word.

2. **A `/4` address remapping collapsed all word indices.** Somewhere in the address
   decode path, the byte address was being divided by 4 to get a "word index," but
   this remapping silently mapped multiple distinct addresses onto the same word,
   so distinct requests resolved to identical data.

3. **Byte-order/shift bug in the reception path.** Data received serially off the
   1-Wire bus was right-shifted into a buffer such that byte 0 ended up at the *top*
   of a 1024-bit buffer, not at bits `[7:0]` as consuming logic assumed. So even when
   the right word was selected, the bytes inside it were in the wrong position.

## The fix

The immediate, verified fix was to hardcode the word-select signal to the correct
constant (`8'd192` in this design) rather than rely on the broken dynamic address
decode, since only one specific word was actually needed for this readback path.
This bypassed bugs #1 and #2 directly. Bug #3 was corrected by fixing the shift
direction/alignment in the receive logic so byte 0 lands at `[7:0]` as expected.

## Outcome

After the fix, CID and MBType read back over PCIe matched the values actually
programmed into the EEPROM — verified against known-good EEPROM contents.

## Why this bug was tricky

The three issues compounded: a naive fix to any one of them alone wouldn't have
produced correct output, because the others were still silently corrupting the
result. It took isolating the data path stage-by-stage (word select → address
decode → serial receive → byte packing) to find all three.

## Related write-up

See [`docs/onewire-eeprom.md`](docs/onewire-eeprom.md) for background on the 1-Wire
protocol and DS243x-family memory organization, for anyone unfamiliar with the chip.
