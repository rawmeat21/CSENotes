Endianness is **the order in which a computer stores the bytes of a number**.

There are 2 types of such byte orders:

## Little Endian

Little Endian stores the **least significant byte first**. 

The lower bytes (bytes which are less significant / at lesser powers of 2) are stored in lower memory addresses, the higher bytes are stored in higher memory addresses. 

Most modern CPUs (Intel, AMD) use Little Endian because it makes certain math operations simpler and faster.


## Big Endian

Big Endian stores the **most significant byte first**.

The lower bytes are stored in higher memory addresses, the higher bytes are stored in lower memory addresses. 

Crucially, this matches how humans normally read numbers: left → right.

Some older CPUs used this style, and **networking systems _still_ use it today.** That’s why we use functions like `htonl()` and `ntohl()` to convert numbers when sending them across networks.



![](../assets/Pasted%20image%2020270101185844.png)


Why is endianness so important? Suppose you are storing int values to a file, then you send the file to a machine which uses the opposite endianness and read in the value. You’ll run into problems because of endianness. You’ll read in reversed values that won’t make sense.

