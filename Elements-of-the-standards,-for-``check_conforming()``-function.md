(Incomplete) list of rules to be checked for - from kinverarity1. Version 1.2 spec:

- [ ] [Filename ends with ".las" - if applicable](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L177)
- [ ] [Last section in file is the data section](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L187)
- [ ] [`~` must be the first non-space and non-quotation character in a file](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L207)
- [ ] [Uppercase characters immediately following a `~` are "reserved for use by the committee"](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L207)
- [ ] [`#` can appear as the first non-space and non-quotation character on any line above data section, and will then be treated as a comment line](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L215)
- [ ] [The `~V` section must exist but need not be first](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L238)
- [ ] [The `~V` section must have a `VERS` item containing standard text of only one form](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L246)
- [ ] [The `~V` section must have a `WRAP` item containing standard text of two forms](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L249)
- [ ] [If unwrapped, the maximum line length in the entire file is 256 characters including `\r` and `\n`](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L253)
- [ ] [If wrapped, the depth value in the data section will be on its own line and all lines will be <= 80 chars including `\r` and `\n`](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L255)
- [ ] [The `~W` section must exist](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L271)
- [ ] [A `STRT` item must exist](https://github.com/kinverarity1/lasio/blob/c0abaffc1656e7acdfdb12efff37d0f2cf845c66/standards/LAS12_Standards.txt#L279)