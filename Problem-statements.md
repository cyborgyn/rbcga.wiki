# 320x200 4 color mode
Using the 8088 would be very slow, compared to 1 bit field copy:
```
	lodsw			;16 cycles
	out		dx,al	;12
	mov		al,ah	;2
	out		dx,al	;12
```
In 640x200 we have a single bit field to copy, and it has a cost of 21 cycles / byte.
With 320x200, the CGA uses 2bpp packed pixels, vs GDC 2 bit planes. With the following schema:
```
	lodsw			;16
	xlatb			;11
	xchg	al,ah	        ;4
	xlatb			;11
	shl	al,1	        ;2
	shl	al,1	        ;2
	shl	al,1	        ;2
	shl	al,1	        ;2
	or		al,ah	;3
	out		dx,al	;12
```
extracting a bit plane from a word to output a byte would be 65 cycles / byte with a help of 256 bytes of lookup table. It's more than 3x slower plus plane switch, GDC cursor positioning overheads. This would in ideal world mean around 1 scan line fill per vertical retrace, which is: **0.3 fps**. In other words: **3.3s to refresh a single screen**.

We need an alternative method for that.

# BIOS embedded 8x8 Char set
Some programs use the BIOS embedded char set, to display text in CGA mode. This constitutes of 8x8 bit chars, for the first 128 characters, and lies on a well known address: FFA6E-FFE6E physical.

The problem is: on Rainbow 100, that memory area is also ROM address, but contains very different data (code), which doesn't display as characters at all. Also, 8088 has no instrumentation capability as later CPUs to catch memory reads of a region, and on Rainbow there is no support to map RAM into that ROM area, to be able to overwrite with a char bitmap.

We need an alternative method for that to mitigate Char bitmap reads.

Possible [[Solution for BIOS char set]]