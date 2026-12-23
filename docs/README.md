# docs in this fork

The website pages here (`index.md`, `part0.md` to `part3.md`) are upstream's. This fork also carries the notes of a port of the game to
the PC; the files below are ours, written in our own words by the port's maintainer with an AI assistant's help, and are no part of upstream.
Upstream has no licence, so its text stays its authors'.

| file | what |
|---|---|
| `re-frontier.md` | the ordered chain of findings about the game, each with its evidence and its gap |
| `notes/world-graph.md` | how rooms and maps connect: every room load, its trigger, the story order |
| `notes/traps.md` | facts about the game and its DX colour hack that cost us a wrong turn |
| `our-names.md` | names we use that this disassembly has not |
| `prior-art.md` | other work on this ROM, with licences |

Paths that do not exist here (`love/`, `tools/`, `docs/issues/`) are the port's.

## Progress

The disassembly covers the whole ROM and rebuilds it byte for byte (MD5 `24cd3bdf490ef2e1aa6a8af380eccd78`, rgbds 1.0.4). There is no
C to match. Labels with a name of their own, rather than one made from an address, by bank:

| bank | labels | named | share |
|---|---|---|---|
| 00 | 654 | 641 | 98% |
| 01 | 404 | 169 | 41% |
| 02 | 385 | 284 | 73% |
| 03 | 503 | 79 | 15% |
| 04 | 556 | 75 | 13% |
| 05 | 555 | 555 | 100% |
| 06 | 615 | 615 | 100% |
| 07 | 1057 | 1057 | 100% |
| 08 | 49 | 39 | 79% |
| 09 | 109 | 77 | 70% |
| 0A | 76 | 76 | 100% |
| 0B | 20 | 20 | 100% |
| 0C | 4 | 4 | 100% |
| 0D | 629 | 629 | 100% |
| 0E | 654 | 654 | 100% |
| 0F | 247 | 184 | 74% |
| all | 6517 | 5158 | 79% |
