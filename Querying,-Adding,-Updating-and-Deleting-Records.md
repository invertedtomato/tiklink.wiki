# Querying records
To get a list of all of a type of a record, simply:
```c#
var records = link.Ip.Arp.Query();
```

You can refine the query to return only records matching a particular filter. Here's an example to list all ARP records associated with 1.1.1.1:

```c#
var arps = link.Ip.Arp.Query(
    new Dictionary<string, string>() { // Include as many filters as desired
        {nameof(IpArp.Address), "=1.1.1.1" } // Note the prefixed "="
    }
);
```

In the above example, you'll notice we filtered the Address with "=1.1.1.1'. Here are the valid operators that can be used in place of "=":

| Operator | Function |
|----------|----------|
| = | Equal to |
| > | Greater than |
| < | Less than

Furthermore, you can request only certain properties to be returned to further save bandwidth and improve response speeds:

```c#
var arps = link.Ip.Arp.Query(
    new Dictionary<string, string>() {
        {nameof(IpArp.Address), "=1.1.1.1" } 
    },
    new string[] { // Include as many fields are desired
        nameof(IpArp.Id),
        nameof(IpArp.MacAddress)
    },
);
```


# Adding records
You can create a new record by:
```c#
link.Ip.Arp.Add(new IpArp() {
    Address = "1.1.1.1",
    MacAddress = "00:00:00:00:00:01"
});
```

# Getting records
Usually you won't know the ID of a record. But if you do, you can fetch a record by:

```c#


# Updating records


# Deleting records

# Moving records