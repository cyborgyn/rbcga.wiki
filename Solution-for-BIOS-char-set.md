The only tool at hand with the 8088 CPU, is the INT3 (0xCC) break point instruction. We need to catch events, when the program loads segment registers with values high enough to access BIOS area.

The plan:
- When program switches to CGA resolution, we scan for MOV ES,something and MOV DS,something instructions
- Create a copy of those instructions, and place an INT3+NOPs instead
- When INT3 is hit, simulate original instruction execution (loading of segment register)
- Check if it's pointing into BIOS ROM area
- If it points to BIOS: modify it to point to RAM, with suitable offset to reach RAM based char set bitmap
- Otherwise just remove break point, and continue running the application

There are some catches with this method:
- When placing a break point, we need to make sure the 8E byte (MOV {ES,DS},something instruction) is not part of an other instruction
  - For that, we need to implement a sort of disassembler, and check bytes before 8E
- Also, if the MOV instruction loads from memory (instead of an other register), can have a segment prefix byte, which itself could be part of a previous instruction
  - We can use the previous method to make sure, a valid looking segment prefix byte is not part of a previous instruction
- We need to do segment register load simulation with the correct segment prefix included, or else it could result in false results
  - Also, since the only possibly used register we can not simulate is CS (code segment), we need to substitute this special case with a different segment register, for the simulation
- We also need to make sure, that we don't place break point into data area, only into code
  - The previous part could help: if it finds illegal CPU opcodes, then it's probably a data area, and skips creating B.P.
  - An other mitigation would be, that when we found a BIOS segment load, we remove all other breakpoints
- There are 2 other ways to put value into segment register: POP sreg, and LDS/LES reg,mem instructions. We need to handle those as well.