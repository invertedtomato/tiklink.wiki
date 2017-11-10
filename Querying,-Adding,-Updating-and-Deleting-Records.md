# Querying records
## Record sets
Most records come in sets, like /ip/arp. To get a list of all of all records in a set, simply:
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

## Single records
A few records are loners, and there's only ever one of them. For example, consider \ip\dhcp-server\config. You can get these by:
```c#
var config = link.Ip.DhcpServer.Config.Get();
```

If you're only interested in certain properties, you can limit the ones returned like so:

```c#
var config = link.Ip.DhcpServer.Config.Get(new string[]{
    nameof(IpDhcpServer.StoreLeasesDisk);
});
```

# Adding records
You can create a new record by:
```c#
link.Ip.Arp.Add(new IpArp() {
    Address = "1.1.1.1",
    MacAddress = "00:00:00:00:00:01"
});
```

# Updating records
```c#
// ... get a ARP record via a Query
arp.Address = "2.2.2.2";
link.Ip.Arp.Update(arp);
```

# Deleting records
```c#
// ... get a ARP record via a Query
arp.Address = "2.2.2.2";
link.Ip.Arp.Update(arp);
```

# Moving records
If the record set is ordered, like /ip/firewall/filter and /ip/firewall/nat, then you can change the order of records. The following moves `recordB` before `recordA`.
```c#
link.Ip.Firewall.Filter.Move(recordA, recordB);
```

The following moves `recordB` and `recordC` before `recordA`:
```c#
link.Ip.Firewall.Filter.Move(recordA, recordB, recordC);
```

The following moves `recordB` to the end:
```c#
link.Ip.Firewall.Filter.Move(null, recordB);
```