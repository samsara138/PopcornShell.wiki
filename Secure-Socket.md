# Secure socket introduction
A secured socket is derived from the socket library to ensure continuous connection and enables large data transfer

When a data block is being sent, it's broken into segments if it's larger than the packet size. An info_packet is added to the start of the segments, which indicate the number of the segment being sent and the payload size. This help the receiver to understand the end of the segments