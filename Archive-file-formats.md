## res.rda
Contains offsets for all RDA2 sections in res.rdt, disk1.rdt and disk2.rdt.

### Header structure
| Bytes | Value                  |
| ----- | ---------------------- |
| 4     | RDA2                   |
| 4     | Unknown                |
| 4     | Number of file entries |
### Data structure
The data is structured into 4 byte little-endian integers. Below is a table with example values and what they reference:
| Bytes | Example value | RDI Reference         |
| ----- | ------------- | --------------------- |
| 4     | 01 01 00 00   | Extension entry       |
| 4     | 05 00 00 00   | Offset to RDA section |
| 4     | 01 00 00 00   | File entry            |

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
These files contain the assets for the game. They don't have a single header specific to this file type like the rest as they contain a header for each file and RDA2 section.

### Header structure
Every RDA2 section and file has the following header before the contents of the RDA2 section or file:
| Bytes | Value                                                        |
| ----- | ------------------------------------------------------------ |
| 4     | Offset of RDA2 section or file                               |
| 4     | Size of RDA2 section or file                                 |
| 4     | Unknown                                                      |
| 4     | File extension type ID, Matches file types listed in res.rdi |
| 4     | Unknown                                                      |


### RDA2 header structure
Each RDA2 section starts with the following header:
| Bytes | Value                                            |
| ----- | ------------------------------------------------ |
| 4     | RDA2                                             |
| 4     | Unknown                                          |
| 4     | RDA section ID, Matches res.rdi RDA2 section IDs |
| 4     | Unknown                                          |
### RDA2 data structure
The data is structured into 4 byte little-endian integers. Below is a table with example values and what they reference:
| Bytes | Example value | RDI Reference                       |
| ----- | ------------- | ----------------------------------- |
| 4     | 01 00 00 00   | Either an extension or RDA2 section |
| 4     | 45 8A 13 00   | Offset to the header for a file     |

## res.rdx
Similar to res.rda however it doesn't contain any RDA2 section or file offsets.

### Header structure
| Bytes | Value                  |
| ----- | ---------------------- |
| 4     | RDX2                   |
| 4     | Unknown                |
| 4     | Number of file entries |

### Data Structure
The data is structured into 4 byte little-endian integers. Below is a table with example values and what they reference:

| Bytes | Example value | RDI Reference   |
| ----- | ------------- | --------------- |
| 4     | 03 00 00 00   | Extension entry |
| 4     | 11 01 00 00   | RDA section     |
| 4     | 08 00 00 00   | File entry      |
