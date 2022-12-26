# Secure socket introduction
A secured socket is derived from the socket library to ensure continuous connection and enables large data transfer

When a data block is being sent, it's broken into segments if it's larger than the packet size. The last packet is padded using the improved PKCS7 scheme as an indication of the end of the data block. If the data block is perfectly segmented without padding, an addition segment of only padding is added to the end to indicate the end of the data block

When receiving the data, the padding in the last segment is removed and all segments joint together, which will become the original data