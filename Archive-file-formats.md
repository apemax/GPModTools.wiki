## res.rda
Contains offsets for all RDA2 sections in res.rdt, disk1.rdt and disk2.rdt.

### Header structure
| Bytes | Value                  |
| ----- | ---------------------- |
| 4     | RDA2                   |
| 4     | Unknown                |
| 4     | Number of file entries |

## res.rdi
Contains file names, File extensions and RDA2 section names for res.rdt, disk1.rdt, disk2.rdt.

### Header structure
| Bytes | Value                  |
| ----- | ---------------------- |
| 4     | RDI2                   |
| 4     | Unknown                |
| 4     | Number of file entries |
| 4     | Unknown                |

## res.rdr
Contains the file names for all .rdt archive files that come with the game.

### Header structure
| Bytes | Value           |
| ----- | --------------- |
| 4     | RDR2            |
| 4     | Unknown         |
| 4     | File name count |

## res.rdt, disk1.rdt, disk2.rdt
These files contain the assets for the game. They don't have a single header specific to this file type like the rest as they contain multiple RDA2 sections which act as a header of sorts.

Each RDA2 section starts with the following header.

### Header structure
| Bytes | Value                                            |
| ----- | ------------------------------------------------ |
| 4     | RDA2                                             |
| 4     | Unknown                                          |
| 4     | RDA section ID, Matches res.rdi RDA2 section IDs |
| 4     | Unknown                                          |

## res.rdx
Similar to res.rda however it doesn't contain any RDA2 section or file offsets.

### Header structure
| Bytes | Value                  |
| ----- | ---------------------- |
| 4     | RDX2                   |
| 4     | Unknown                |
| 4     | Number of file entries |