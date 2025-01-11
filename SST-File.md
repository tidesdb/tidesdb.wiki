![Screenshot from 2025-01-10 20-58-51](https://github.com/user-attachments/assets/0cb307e2-c471-4854-915c-8cd982d81685)

An SST file in TidesDB is a block managed file.  This file contains different blocks.
The first block if a column family is configured for bloom filters would be a bloom filter block (serialized).
After that, each block is a serialized key value pair until the final block.

The final block is a sorted binary hash array.  This final block is used for block indices.  Each entry is 24 bytes in size containing a hashed key and offset to the correct block on disk.  We use this final block for equality retrieval operations.  If we can find a hashed key inside the SBHA then we get that offset and seek directly to the key value pair block. 