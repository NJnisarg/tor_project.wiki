Connection Oriented Communication in the Transport Layer<br/>
For reliable communication to occur, a device must first establish a connected oriented communication session. This is known as a call setup or a three way handshake. After data transmission, the virtual circuit is torn down. The way this three way handshake basically takes place is first by a SYN(Synchronize) request from the sender, then a SYN/ACK(Synchronize and Acknowledge) response from the receiver and finally a ACK(Acknowledge) response from the sender again.

Flow Control<br/>
Flow control is another functionality of the transport layer. Flow control is needed so that the segments delivered are acknowledged by the receiver and those that are not acknowledged are retransmitted. Also segments upon arrival are sequenced back into their proper order. The transport layer also makes sure that both the sender and receiver are operating at the same speed of data transmission.

Windowing<br/>
It would be painfully slow if each message delivered had to be acknowledged just upon arrival. So the data transmitted is acknowledged after a certain amount of bytes known as a window. If the data received after a window close is complete an acknowledgement is sent.If not, any segment missing in a window is reported back to the sender. This message is sent again.

Session Multiplexing<br/>
The Transport layer working in tandem with the Session layer provides this functionality. Session Multiplexing is what happens when you have 2 or more applications or tabs on a browser that simultaneously require the internet. Session multiplexing is done to keep the client data from each application separate.

Acknowledgements Timer<br/>
When a segment is transmitted, the sender maintains a timer, which upon expiry   will re transmit the message again. This function is particularly useful for poor connections or in connections which are interrupted  very often.


