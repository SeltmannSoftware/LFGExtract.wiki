The LFG archive files use a compression type called "implode," which uses a type of Lempel-Ziv sliding dictionary compression.  The original install files used the PKWARE Data Compression Library to perform the compression/decompression.  

As an aside, use of the PKWARE Data Compression Library in the install executable was detected by the presence of strings (terminated by 0x0D 0x0A, or CR LF):

PKWARE Data Compression Library(tm)
Copyright 1990-92 PKWARE Inc.  All Rights Reserved.
Patent No. 5,051,745
Version 1.03

In any case, a stream of data compressed with this algorithm begins with a two-byte header, followed by the compressed bitstream data.  The compressed bitstream data consists of tokens representing either a single byte or a series of bytes from a dictionary.

The two-byte header indicates how literal values are represented, and the size of the sliding window dictionary. If the first byte of the header is 0, a literal byte is always stored directly with 8 bits corresponding directly to the encoded byte. If the byte is 1, a literal byte is represented by specific bit sequences which are of variable length. This method is not covered here.  The second byte of the header represents the dictionary size, which can be 1K, 2K, or 4K. Valid values of this byte are 4, 5, or 6.  Dictionary size is then 2^(n+6).

The bitstream itself is made up of Lempel-Ziv tokens. The tokens represent either a literal byte or a lookup into the sliding dictionary (given what is called a (length, offset) pair). A specific token code value indicates the end of the data stream.

The first bit of the token indicates whether the token is a literal byte, or a lookup into the sliding dictionary. '0' indicates a literal; '1' indicates a (length,offset) pair for dictionary lookup.

A literal token using direct literal representation (first header byte 0) is always 9 bits: 1 bit flag plus 8 bits for the literal byte.  These bits are stored lsb first.

(Length, offset) pairs are represented by a length bit sequence followed by an offset bit sequence.  

The copy length has the following representation:

    Length (bytes to be copied)		Bitstream representation
    2					101 
    3 					11
    4					100
    5					011
    6					0101
    7					0100
    8					0011
    9					00101
    10 + x					00100x					[0,  1]
    12 + x					00011xx					[0,  3]
    16 + x					00010xxx				[0,  7]
    24 + x					000011xxxx				[0, 15]
    40 + x 					000010xxxxx				[0, 31]
    72 + x					000001xxxxxx				[0, 63]
    136 + x 				0000001xxxxxxx				[0,127]
    264 + x					0000000xxxxxxxx				[0,255]

The bits represented by x in the table are assembled with least significant bit first. The maximum length that can be represented by this is 519. However, the token corresponding to length 519 indicates 'end of stream.'  Thus, the largest usable length is 518 bytes.

The offset is broken into two parts; the first code sequence represents the most significant six bits of the offset value, followed by bits representing the remaining low-order bits of the offset.  The number of low-order bits to be represented is equal to the dictionary size flag in the header (4, 5, or 6).  If the copy length is 2, however, only two low-order bits are used (thus limiting the size of the offset to 2^(6+2) or 256). The low-order bits are stored lsb first.

The upper six bits (0-63) of the copy offset are coded in the following way:

	6 offset
	bits	code representation
	00	11
	01	1011
	02	1010
	03	10011
	04   	10010
	05   	10001
	06   	10000
	07   	011111
	08   	011110
	09   	011101
	0a   	011100
	0b	011011
	0c	011010
	0d	011001
	0e	011000
	0f	010111
	10	010110
	11   010101
	12   010100
	13   010011
	14   010010
	15   010001
	16   0100001
	17   0100000
	18   0011111
	19   0011110
	1a   0011101
	1b   0011100
	1c   0011011
	1d	0011010
	1e	0011001
	1f	0011000
	20	0010111
	21   0010110
	22   0010101
	23   0010100
	24   0010011
	25   0010010
 26   0010001
 27   0010000
	28   0001111
	29   0001110
 2a   0001101
 2b   0001100
	2c   0001011
 2d   0001010
 2e   0001001
	2f   0001000
 30   00001111
	31   00001110
 32   00001101
 33   00001100
 34   00001011
 35   00001010
 36   00001001
 37   00001000
 38   00000111
 39   00000110
 3a   00000101
 3b   00000100
 3c   00000011
 3d   00000010
 3e   00000001
	3f	00000000

The specified number of low-order bits is read, lsb first, and appended to these 6 bits.
The is the complete offset value (possible range is 0 to dictionary size -1).  This 
offset is an index into the dictionary, starting from the end.  '0' points to the last
byte decoded, 1 to the byte decoded before that, and so on. 

Compressed data consists of tokens that continue until token 519 (indicating EOF) is encountered.