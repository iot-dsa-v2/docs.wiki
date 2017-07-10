
## String Encoding

In the DSA header and other broker-aware data structures, strings are limited to a maximum length of 32767 bytes. Paths, node names, attribute names, config names, and permission tokens are subject to this length limit.

* string length
  * length 0 - 127, 1 byte
  * length 128 - 32767, 2 bytes (length | 0x8000)
* string data

## Key Value Pairs Encoding

A key/value pair cannot be longer than 32676 bytes (combined length of the key and its value). This limit applies only to list method responses and value headers in subscription responses.

* total length
  * length 0 - 127, 1 bytes
  * length 128 - 32767, 2 byte length (length | 0x8000)
* key length (same as string encoding)
* key data
* value data (msgpack encoding)

