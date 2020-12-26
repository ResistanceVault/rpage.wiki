# R-Page image file format

| block | data | type | size | Comment  |
| ------ | ------ | ------ | ------ | ------ |
| header | 'IMPK' | char | 4 | File header |
| 'IMPK' variable | WIDTH | short | 2 | In pixels |
| 'IMPK' variable | HEIGHT | short | 2 | In pixels |
| 'IMPK' variable | DEPTH | short | 2 | How many bitplane. Palette size = 2^DEPTH |
| header | 'PAL4' | char | 4 | Palette block in RGB444 format |
