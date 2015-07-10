Labrad clients communicate by sending packets over the network. There are three types of packets: requests, responses and messages. Requests and responses always come in pairs and have remote-procedure-call (RPC) semantics: a client sends a request to a server and the server sends back a corresponding response. Messages can be sent at any time by any client or server to any other party in the system. These are typically used for asynchronous notifications, and usually require one party to sign up for notifications of some sort, e.g. notification that a server has connected to or disconnected from the sysstem, that registry directory has changed, or that new data has been added to a data set.

# Packet Structure

All packets are clusters of the form `((ww)iws)`, containing the following fields:

* context `(w{high} w{low})`: A token identifying the 'context' of this request. Servers can maintain state for a given context token, and then subsequent requests sent in the same context can affect that state without needing to send the data again. In addition, a single client can open multiple contexts on the same server to manage multiple states at the same time, if needed. Context ids are typically chosen by clients and are arbitrary; if the high field is set to 0, the manager replaces it with the id of the network connection itself, so that context identifiers are specific to each client. The low field can be chosen arbitrarily by the client. Contexts have proven to be difficult to manage properly, and in most cases are not needed, so this feature may be removed in a labrad 2.
* packet id `i`: This field identifies the packet as a request (if id > 0) a reply (if id < 0) or a message (if id == 0). The reply corresponding to a given request has an reply_id = -request_id. Request ids are chosen by the party sending the request, and a given request id can only be reused by that party after the corresponding reply has been received.
* source/target `w`: This field identifies the source or target of a given packet. These ids are assigned by the labrad manager when a party connects, and ids of connected servers can be looked up by sending requests to the manager so that clients know where to send the requests. In the current system where each party makes a network connection to the manager, all packets get sent first to the manager, in which case this field identifies the target (while the source is known to the manager based on the connection on which the packet came in). The manager then sends the packet out to that target and replaces this field with the source id that originated the packet.
* data `s`: This field is a byte string containing "records" that can be multiple remote settings to invoke (for requests), results of setting invocations (for responses), or chunks of data whose meaning is up to the application (for messages). Like any string, this is encoded as a 4-byte length field followed by that many bytes of data.

Packets are sent over the wire without the identifying type tag `((ww)iws)`; this structure is just assumed. In practice, the protocol code on either end will wait for the first 20 bytes of the packet which can be interpreted as `((ww)iww)` where the last word is the length of the data segment. Then, the application waits to receive that many additional bytes at which point it has the full packet and can process it appropriately.

## Records

Within a packet data segment, each record is encoded as `(wss)`, again without this type tag being explicitly included. Each record consists of the following fields:

* setting id `w`: The id of a server setting which should be invoked (for requests) or for which the response is included (for responses). The meaning of this id in messages is left up to the application to decide, but the structure is the same.
* field type tag `s`: The type tag of the data in this record. Unlike the packet or record itself, for which the tag is known a priori and so does not need to be sent, records can contain any data so the tag must be included. See [[Data Types and Encoding]] for details. Note that this field can always be interpreted as ASCII text, since type tags only use ASCII characters.
* field data `s`: The encoded data for this record, which must correspond to the tag given previously.

Having multiple records in a packet allows one to essentially "batch" multiple setting calls (for requests) or message chunks (for messages) into a single packet. This is very common for requests, allowing us to reduce the number of network roundtrips in some cases, but less common for messages.


# RPC Semantics

A server that receives requests must obey a few rules in handling them and producing responses.

1. Requests in a given context MUST be handled sequentially, with only one being processed at a time and any other requests in that context buffered until the current request is completed. Requests in different contexts MAY be handled concurrently, if the server supports it.

1. Within a given request, the server MUST process records sequentially in the order specified in the packet. As each record is processed, we produce a response record with the same setting id. If an error occurs while processing a given record, we produce a record with the same setting id containing the error data, stop processing any additional request records, and respond with the records we have so far, including the final error record.


# Messages

As described above, message packets have the same structure as request/response packets, but have a request id of 0 which identifies them as messages. Typically, a client must make a request to sign up for messages from some source, and then the source will send messages whenever events of interest happen, until it either explicitly makes another request to cancel the messages, or it disconnects, for example.

One example is context expiration messages. As mentioned above, servers can keep state associated with certain contexts, but in order to avoid unbounded memory growth the server must know when it can discard that state. To accomplish this the server can register an id with the manager to which a message will be sent when a particular context expires, for example when a client disconnects from labrad. For example, the server could tell the manager that it want to get context expiration messages at id 1234. Then when a client disconnects that had created contexts on that server, the manager will send a message containing one record with id 1234 to that server, and the server will drop any data associated with that context. Details of these context messages are handled by the framework code in the language APIs, so that server writers do not need to worry about the particulars.

For information about how to send and receive other application-specific messages, see the language API docs for the language you are using.
