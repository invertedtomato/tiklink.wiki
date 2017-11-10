# Listing records
To get a list of all of a type of a record, simply:
```c#
var records = link.Ip.Arp.List();
```
If you're only interested in certain properties, you can save bandwidth and pick which properties you'd like returned:
```c#
var arps = link.Ip.Arp.List(new string[] {
    nameof(IpArp.Id),
    nameof(IpArp.MacAddress)
    // etc.
});
```
Furthermore, you can filter the records returned. Here's an example to list all ARP records associated with 1.1.1.1
```c#
var arps = link.Ip.Arp.List(
    new string[] {
        nameof(IpArp.Id),
        nameof(IpArp.MacAddress)
    },
    new Dictionary<string, string>() {
        {nameof(IpArp.Address), "=1.1.1.1" } // Note the prefixed "="
    }
);
```

In the above example you'll notice we filtered the Address with "=1.1.1.1'. Here's the valid operators that can be used in place of "=":

| Operator | Function |
-----------------------
| = | Equal to |
| > | Greater than |
| < | Less than

# Adding records

# Updating records

# Deleting records

# Moving records