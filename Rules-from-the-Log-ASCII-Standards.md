## Complete list of rules to be checked for Version 1.2

- [ ] [Filename ends with ".las" - if applicable](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L177)
- [ ] [Last section in file is the data (`~A`) section] (https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L187) (also on [line 424]((https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L424))
- [ ] [`~` must be the first non-space and non-quotation character in a file](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L207)
- [ ] [Uppercase characters immediately following a `~` are "reserved for use by the committee"](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L207)
- [ ] [`#` can appear as the first non-space and non-quotation character on any line above data section, and will then be treated as a comment line](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L215)
- [ ] [The `~V` section must exist but need not be first](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L238)
- [ ] [The `~V` section must have a `VERS` item containing standard text of only one form](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L246)
- [ ] [The `~V` section must have a `WRAP` item containing standard text of two forms](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L249)
- [ ] [If unwrapped, the maximum line length in the entire file is 256 characters including `\r` and `\n`](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L253) (also [lines 430 to 432]((https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L430-L432)) 
- [ ] [If wrapped, the depth value in the data section will be on its own line](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L255) (also [line 434]((https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L434)) 
- [ ] [If wrapped, all lines will be <= 80 chars including `\r` and `\n`](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L255) (also [line 436]((https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L436))
- [ ] [The `~W` section must exist](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L271)
- [ ] [A `STRT` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L279)
- [ ] [A `STOP` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L285)
- [ ] [A `STEP` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L290)
- [ ] [If `START`'s value is greater than `STOP`'s value, then `STEP` must have a minus sign](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L291)
- [ ] [If the increment between depth values in the data section is variable then `STEP` should be zero](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L293)
- [ ] [A `NULL` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L296)
- [ ] [A `COMP` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L299)
- [ ] [A `WELL` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L302)
- [ ] [A `FLD` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L305)
- [ ] [A `LOC` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L308)
- [ ] [Either `PROV` or all of `CNTY`, `STAT`, and `CTRY` items should be in the `~W` section (or both? ambiguous)](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L311-L316)
- [ ] [A `SRVC` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L318)
- [ ] [A `DATE` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L321)
- [ ] [Either a `UWI` or `API` item must exist in the `~W` section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L324-L328)
- [ ] [The `~C` section must exist](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L354)
- [ ] [All curves in the `~C` section should exist in the data section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L363)
- [ ] [Each column in the data section should be separated by at least one space](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L428) (rules out CSV and TSV formats)
- [ ] [In wrapped mode, decimal points must be vertically aligned in the data section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L439)
- [ ] [Exponents are not permitted in the data section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L442)

## Incomplete list of rules to be checked for Version 2.0

## Incomplete list of rules to be checked for Version 3.0

