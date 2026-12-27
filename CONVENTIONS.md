# Conventions for every row in this catalogue

Written 26 Dec 2026, after a sweep found 52 of 75 star counts out of date within two to four days of being written.

**Every count carries its source URL and the date it was read.** A star number, an "N skills" claim, a file count: the row names the repository or site it came from and says "as of <date>". The date changes only when the number is re-read against that source. An undated number cannot be trusted, and a number with no URL cannot be checked.

**Re-read before you rely on it.** A star count is a snapshot, not a property: one row moved 55% in two days. If a lane is deciding whether a tool is worth an hour, it re-reads the number at the moment it decides. What does not rot, and what a row carries in full, is the licence, whether the repo is archived, and what the tool does.

**Check a claim against the code before it ships.** A post or a README that says "73 skills" is checked against the repository's own folders before the row goes in. The 26 Dec sweep found two of these: 73 where the repo had 53, and 69 where the repo had 67.

**A count with no URL is not a row yet.** If the source cannot be pinned down, the number comes out and the row says what the tool does instead. Guessing the repository from the name is how a number ends up attached to the wrong project: a first match for the Microsoft Learn MCP row was MicrosoftDocs/mcp at 2,034 stars, while the row meant microsoft/mcp at 3,956.

**Licence and archive status are re-read with the count.** A repo can be archived (Marzipano) or change owner (Great Expectations, now under fivetran) while its star count barely moves.

**A row number is claimed, not incremented.** Before writing, read the current highest row across every part and take the next number from that - never increment a number you were given, and never assume the file you are writing is the only one being written. On 26 Dec 2026 two lanes wrote in the same hour: the improvement loop put finance rows at 329-331 in part 7 while another lane put ECC and AgentShield at 329-330 in part 8. Both were correct against their own file and both were wrong against the catalogue. The same check caught two older collisions: row 300 existed in part 5 and part 6, and rows 77-81 existed twice inside part 1. Renumbering is the one edit allowed to change a row number; when it happens, say so in the row and in INDEX.

**No "part N of M" in the headers.** That count went 5 to 6 to 7 to 8 in a single day on 26 Dec and left the older headers wrong at every step, so it is gone: headers say "part N" and footers say "End of part N. Last row in this file: X." The part list lives in INDEX, which is one file and easy to keep right.

**Row numbers never change.** Correct the text of a row; never renumber it, and never reuse a number.

**Vendored code is scanned when it lands, and the count goes in the row.** The library vendors third-party skill folders under `skills/` — 53 of them, 78 MB, on 27 Dec 2026. A row that adds one carries the AgentShield count for it, so the library never holds code nobody has looked at without the row saying so. Baseline, run 27 Dec 2026 from the repo root: `npx -y ecc-agentshield scan` reads 31 files and returns grade B (79/100), 63 findings — 10 critical, 15 high, 31 medium, 7 low — every one inside a vendored folder, and most of them missing prompt-defense statements rather than secrets. The same run reproduces the counts row 333 carries from the import lane, which is the check that a scan claim is worth writing down. Re-run it when a row adds a folder and put the new total in that row; if the count rises, name the folder it came from.
