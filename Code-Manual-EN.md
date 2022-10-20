# Structure

> NetObserver.csproj
>> **PingUtility(folder)**
>>> _IcmpRequestSender.cs_
>
>>> _IcmpRequestSenderAsync.cs_
>
>>> _PingClassic.cs_
>
>>> _PingClassicAsync.cs_
>
>> **TracerouteUtility(folder)**
>>> _Traceroute.cs_
>
>>> _TracerouteAsync.cs_
>
>> **IpAdressUtility(folder)**
>>> _LocalIp.cs_
>
>>> _OpenPort.cs_
>
>>**DnsUtility(folder)**
>>>_DnsInfo.cs_
>
>>**Model(folder)**
>
>>>_PortReply.cs_
>
>>>_PortStatus.cs_

***

# Classes and working with methods.

## class `IcmpRequestSender` [Nostatic]

_Makes an attempt to send an ICMP request._

> Uses the standard Microsoft library - System.Net.NetworkInformation. 
Creates instances of the Ping and PingReply classes.

### Methods: 
- `public PingReply RequestIcmp(string hostname)` - Accepts the name of the destination host to send a single ICMP-ECHO packet. [return **PingReply**]

- `public PingReply RequestIcmp(string hostname, int timeout)` - Accepts the name of the destination host to send a single ICMP-ECHO packet, with the specified response timeout. [return **PingReply**]

- ` public PingReply RequestIcmp(string hostname, int timeout, byte[] buffer, PingOptions options)` - Allows the developer to fully customize the ICMP request. [PingOptions](https://docs.microsoft.com/en-us/dotnet/api/system.net.networkinformation.pingoptions?view=netstandard-2.0) includes: _TTL_ and _DontFragment_. [return **PingReply**]

***

## class `IcmpRequestSenderAsync` [Nostatic]

_Makes an asynchronous sending of an ICMP request._

> Uses the standard Microsoft library - System.Net.NetworkInformation. 
Creates instances of the Pin.

### Методы: 
- `public async Task<PingReply> RequestPingAsync(string hostname)` - Accepts the name of the destination host to send a single asynchronous ICMP-ECHO packet. [return **Task<PingReply>**]

- `public PingReply RequestIcmp(string hostname, int timeout)` - Accepts the name of the destination host to send a single asynchronous ICMP-ECHO packet, with the specified response timeout. [return **Task<PingReply>**]

***

## class `PingClassic` \ `PingClassicAsync` [Nostatic]

_Implements the classic behavior of the Windows ping utility._

### Methods: 
-  `public List<PingReply> RequestPing(string hostname)` - Accepts a hostname and makes 4 ICMP requests in its direction. Returns a list of PingReply objects. [return **List<PingReply>**]

- `public List<PingReply> RequestPing(string hostname, int repeat)` - Gets the hostname and sends the number of ICMP requests specified in _repeat_ to it. [return **List<PingReply>**]

- `public List<PingReply> RequestPing(string hostname, int timeout, int repeat)` - Receives a hostname and makes the number of ICMP requests specified in _repeat_ to it. Added the ability to set a timeout for waiting for a response from an ICMP request. [return **List<PingReply>**]

***

## class `Traceroute` \ `TracerouteAsync` [Nostatic]

_Implements the traceroute utility in code. **DOES NOT** generate response delay statistics like it does in a Windows utility._

### Field: 
> All settings are taken from the default settings in [documentation](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping) of the ping utility.

- `private int _timeout` = 4000; - Specifies the maximum time (after sending a ping message) to wait for an ICMP ping response message in milliseconds by default.

- `private int _maxTtl` = 30; - Specifies the default number of routing hosts that can forward a Ping packet before it is discarded.

- `private byte[] _buffer` = new byte[32]; - A default Byte array containing data sent with an ICMP ping message and returned with an ICMP ping response message.

- `private bool _fragment` = false; - Specifies a value that controls the fragmentation of packets sent to the remote host.

### Methods: 
- public IEnumerable<string> GetIpTraceRoute(string hostname) - Returns a list of route IP addresses to the host specified in hostname. [return **IEnumerable<string>**]

- `public IEnumerable<string> GetIpTraceRoute(string hostname, int timeout, byte[] buffer, bool frag, int ttl, int maxTll)` - Allows the user to fully customize the trace. A special feature is the indication of the TTL start for the ICMP packet in the _int ttl_ argument.[return **IEnumerable<string>**]

- `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname)` - Returns a list of IP addresses on the route to the specified hostname, with detailed information about each node on the route. The information is contained in the PingReply object. [return **IEnumerable<PingReply>**]

- `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname, int timeout, byte[] buffer, bool frag, int ttl, int maxTtl)` - Allows the user to fully customize the tracing detailed route tracing. A feature is the indication of the start _TTL_ for the ICMP packet in the _int ttl_ argument and the maximum number of hops in _maxTll_. [return **IEnumerable<PingReply>**]

***

## class `LocalIp` [Nostatic]

_Specifies the local IP address of the host. At the beginning, it takes the IP addresses assigned "DHCP", if there are no such, it will give the address assigned "manually"._

### Field: 

- `private static List<string> _listIp`; - List to fill with the results of the _GetIpv4Localhost()_ method.
- `private static List<Tuple<PrefixOrigin, string>> _listTuples` - List to fill with the results of the _GetAllIpv4NetInterface()_ method.


### Methods: 
- `public static string GetIpLocalhost()` -Returns the IP address of the local host. [return **string**]
-  `public static List<Tuple<PrefixOrigin, string>> GetAllIpv4NetInterface()` - Returns a tuple indicating how the network prefix of the IP address was set and the IP address itself. [return **List<Tuple<PrefixOrigin, string>>**]

***

## class `DnsInfo`

_Breaks down simple domain name resolution functionality into separate tasks._

### Methods: 
- `public static string DnsHostname(string hostname)` - Gets a DNS name of the host. [return **string**]
- `public static string[] DnsAliases(string hostname)` - Gets a list of aliases that are associated with a host. [return **List<Tuple<PrefixOrigin, string>>**] !! [Warning](https://stackoverflow.com/questions/13205463/net-gethostbyaddress-aliases-only-showing-up-8-entries)!!
- `public static IPAddress[] DnsAddressList(string hostname)` - Gets a list of IP addresses that are associated with a host. [return **string[]**]


***


## class `OpenPort` [Nostatic]

_Trying to check whether the port is open for the TCP protocol._

> It is recommended to first check the availability of a remote host. Otherwise, if the host is not available - the working time of the method will be greatly increased.

### Методы: 
- `public PortReply GetOpenPort(string hostname, int port)` - Checks whether the port is open and returns the object with information. [return **PortReply**]
- `public List<PortReply> GetOpenPort(string hostname, int startPort, int endPort)` - Checks whether the ports are open in the indicated range and returns the object with information. [return **List<PortReply> **]

***

## enum `PortStatus`

_Contains enumeration of statuses for working in the PortredPly class._

### Enumeration: 
-  Open = 1, Closed


***

## class `PortReply` [Nostatic]

_Model class for working with OpenPort class checking utilities._

### Properties: 
- `public int Port { get; private set; }` - Must contain the port number. Opens for recording only through the constructor.
- `public PortStatus Status { get; private set; }` - Must contain the status from Enum Portstatus. Opens for recording only through the constructor.

### Constructor: 
- `public PortReply(int port, PortStatus status)` - Writes out the transmitted properties.





***





# Examples

## Class IcmpRequestSender

### `public PingReply RequestIcmp(string hostname)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

IcmpRequestSender testReques = new IcmpRequestSender();

PingReply result = testReques.RequestIcmp("google.com");

Console.WriteLine(result.Address);
Console.WriteLine(result.RoundtripTime);
Console.WriteLine(result.Options.Ttl);
Console.WriteLine(result.Options.DontFragment);
Console.WriteLine(result.Buffer.Length);
```
![image](https://user-images.githubusercontent.com/46771781/164613992-9144b53c-f42a-456e-85b8-0654a16badb0.png)

***

### `public PingReply RequestIcmp(string hostname, int timeout)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

IcmpRequestSender testReques = new IcmpRequestSender();

PingReply result = testReques.RequestIcmp("google.com", 3000);

Console.WriteLine(result.Address);
Console.WriteLine(result.RoundtripTime);
Console.WriteLine(result.Options.Ttl);
Console.WriteLine(result.Options.DontFragment);
Console.WriteLine(result.Buffer.Length);
```

![image](https://user-images.githubusercontent.com/46771781/164614541-e9de0b54-e702-4102-addc-a125e239391b.png)

***

### `public PingReply RequestIcmp(string hostname, int timeout, byte[] buffer, PingOptions options)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

byte[] buffer = new byte[32];
PingOptions options = new PingOptions() { Ttl = 32, DontFragment = true};

IcmpRequestSender testReques = new IcmpRequestSender();

PingReply result = testReques.RequestIcmp("google.com", 3000, buffer, options);

Console.WriteLine(result.Address);
Console.WriteLine(result.RoundtripTime);
Console.WriteLine(result.Options.Ttl);
Console.WriteLine(result.Options.DontFragment);
Console.WriteLine(result.Buffer.Length);
```

![image](https://user-images.githubusercontent.com/46771781/164615474-c85b5cec-bf01-4454-aca6-4a41802b09ee.png)

****

## Class IcmpRequestSenderAsync

### `public async Task<PingReply> RequestPingAsync(string hostname)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

IcmpRequestSenderAsync test = new IcmpRequestSenderAsync();

List<string> list1 = new List<string> { "ya.ru", "8.8.8.8", "vk.com" };

foreach(string s in list1)
{
    var rr = Test(s, 1000);
    Console.WriteLine(rr.Result.Buffer);
    Console.WriteLine("------");
}

async Task<PingReply> Test(string name, int timeout)
{
    var res =  await test.RequestPingAsync(name);
    Console.Write(res.Address + " : " + res.RoundtripTime);
    Console.WriteLine();
    Console.WriteLine(DateTime.UtcNow);
    Console.WriteLine();
    return res;
}
```
![image](https://user-images.githubusercontent.com/46771781/169709798-3e432073-d52a-45e8-ac3a-6699d2bd8573.png)


***

### `public async Task<PingReply> RequestPingAsync(string hostname)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

IcmpRequestSenderAsync test = new IcmpRequestSenderAsync();

List<string> list1 = new List<string> { "ya.ru", "8.8.8.8", "vk.com" };

foreach(string s in list1)
{
    var rr = Test(s, 1000);
    Console.WriteLine(rr.Result.Buffer);
    Console.WriteLine("------");
}

async Task<PingReply> Test(string name, int timeout)
{
    var res =  await test.RequestPingAsync(name , 4000);
    Console.Write(res.Address + " : " + res.RoundtripTime);
    Console.WriteLine();
    Console.WriteLine(DateTime.UtcNow);
    Console.WriteLine();
    return res;
}
```
![image](https://user-images.githubusercontent.com/46771781/169709880-7a4bc72f-f49c-4c0b-a874-a42396bb8f03.png)

****

## Class PingClassic

### `public List<PingReply> RequestPing(string hostname)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

PingClassic testReques = new PingClassic();

List<PingReply> result = testReques.RequestPing("google.com");

foreach (PingReply reply in result)
{
    Console.WriteLine(reply.Address);
    Console.WriteLine(reply.RoundtripTime);
    Console.WriteLine(reply.Status);
    Console.WriteLine("------------");
}
```

![image](https://user-images.githubusercontent.com/46771781/164616593-451d2ccd-c3b1-48a8-bb14-78102ed7acc3.png)

***

### `public List<PingReply> RequestPing(string hostname, int repeat)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

PingClassic testReques = new PingClassic();

List<PingReply> result = testReques.RequestPing("google.com", 7);

foreach (PingReply reply in result)
{
    Console.WriteLine(reply.Address);
    Console.WriteLine(reply.RoundtripTime);
    Console.WriteLine(reply.Status);
    Console.WriteLine("------------");
}
```
![image](https://user-images.githubusercontent.com/46771781/164616930-f99ddfaf-0ebe-47c5-8d02-0d75be8d5230.png)

***

### `public List<PingReply> RequestPing(string hostname, int timeout, int repeat)`

```csharp
using NetObserver.PingUtility;
using System.Net.NetworkInformation;

PingClassic testReques = new PingClassic();

List<PingReply> result = testReques.RequestPing("google.com", 2000 , 5);

foreach (PingReply reply in result)
{
    Console.WriteLine(reply.Address);
    Console.WriteLine(reply.RoundtripTime);
    Console.WriteLine(reply.Status);
    Console.WriteLine("------------");
}
```

![image](https://user-images.githubusercontent.com/46771781/164617261-660ee06d-1bf4-426b-9fb5-7babb2f4c5b0.png)

****

## Class Traceroute

### `public IEnumerable<string> GetIpTraceRoute(string hostname)`

```csharp
using NetObserver.TracerouteUtility;

Traceroute testReques = new Traceroute();

List<string> result = (List<string>)testReques.GetIpTraceRoute("google.com");

foreach (string route in result)
{
    Console.WriteLine(route);
}
```
![image](https://user-images.githubusercontent.com/46771781/164619542-8cbe30ad-f659-45c7-8ba6-d01f5e2bca62.png)


***

### `public IEnumerable<string> GetIpTraceRoute(string hostname, int timeout, byte[] buffer, bool frag = _fragment, int ttl = 1, int maxTll = _maxTtl)`

```csharp
using NetObserver.TracerouteUtility;

string hostname = "google.com";
int timeout = 2000;
byte[] buffer = new byte[32];
bool fraq = true;
int ttl = 1; // Start value ttl!
int maxTtl = 32; 

Traceroute testReques = new Traceroute();

List<string> result = (List<string>)testReques.GetIpTraceRoute(hostname, timeout, buffer, fraq, ttl, maxTtl);

foreach (string route in result)
{
    Console.WriteLine(route);
}
```

![image](https://user-images.githubusercontent.com/46771781/164621715-2fb70049-0138-49b3-b035-8d02b7924c1d.png)


***

### `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname)`

```csharp
using NetObserver.TracerouteUtility;
using System.Net.NetworkInformation;

string hostname = "google.com";

Traceroute testReques = new Traceroute();

List<PingReply> result = (List<PingReply>)testReques.GetDetailTraceRoute(hostname);

var tpm = result;
```
![image](https://user-images.githubusercontent.com/46771781/164641325-9c780fe3-81fb-4689-ba57-f95752728785.png)

***
### `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname, int timeout, byte[] buffer, bool frag = _fragment, int ttl = 1, int maxTtl = _maxTtl)`

```csharp
using NetObserver.TracerouteUtility;
using System.Net.NetworkInformation;

string hostname = "google.com";
int timeout = 2000;
byte[] buffer = new byte[32];
bool fraq = true;
int ttl = 1; // Start value ttl!
int maxTtl = 32; 

Traceroute testReques = new Traceroute();

List<PingReply> result = (List<PingReply>)testReques.GetDetailTraceRoute(hostname, timeout, buffer, fraq, ttl, maxTtl);

foreach(PingReply route in result)
{
    Console.WriteLine(route.Address);
    Console.WriteLine(route.RoundtripTime);
    Console.WriteLine(route.Status);
    Console.WriteLine("---------------");
}
```

![image](https://user-images.githubusercontent.com/46771781/164628602-79cf306e-a569-4a2b-9c1c-a734616f6b9a.png)

![image](https://user-images.githubusercontent.com/46771781/164629991-b205bb86-bc5d-4fed-8881-05f3e596276e.png)


***

## Class LocalIp

### `public static string GetIpv4Localhost()`

```csharp
using NetObserver.IpAdressUtility;


string result = LocalIp.GetIpv4Localhost();

Console.WriteLine(result);
```
![image](https://user-images.githubusercontent.com/46771781/164979574-ab99bdb8-c62e-4316-b8d5-cb8aaebaecfa.png)

***

### `public static List<Tuple<PrefixOrigin, string>> GetAllIpv4NetInterface()`

```csharp
using NetObserver.IpAdressUtility;
using System.Net.NetworkInformation;

List<Tuple<PrefixOrigin, string>> getList = LocalIp.GetAllIpv4NetInterface();

foreach (var ip in getList)
{
    Console.WriteLine(ip.Item1);
    Console.WriteLine(ip.Item2);
    Console.WriteLine("-------");
}
```
![image](https://user-images.githubusercontent.com/46771781/164979425-a52c023b-bbcf-43d1-97de-3f38e85dca7e.png)

![image](https://user-images.githubusercontent.com/46771781/164979498-cdc1d12d-80a8-4ea9-82e4-81f7beed9462.png)

***
## Class DnsInfo

### `public static string DnsHostname(string hostname)`

```csharp
using NetObserver.DnsUtility;

var test = DnsInfo.DnsHostname("8.8.8.8");

Console.WriteLine(test);
```
![image](https://user-images.githubusercontent.com/46771781/165822360-ba4b2607-a7a5-4dd8-a72a-2f0500374cd7.png)

***

### `public static string DnsHostname(string hostname)`

```csharp
using NetObserver.DnsUtility;

var test = DnsInfo.DnsHostname("8.8.8.8");

Console.WriteLine(test);
```

***

### `public static string[] DnsAliases(string hostname)`
```csharp
using NetObserver.DnsUtility;

var test = DnsInfo.DnsAliases("ghs.googlehosted.com");

Console.WriteLine(test);
```

***

### `public static IPAddress[] DnsAddressList(string hostname)`

```csharp
using NetObserver.DnsUtility;

var test = DnsInfo.DnsAddressList("google.com");

foreach (var ip in test)
{
    Console.WriteLine(ip);
}
```
![image](https://user-images.githubusercontent.com/46771781/165821583-18ea34c8-3b6c-42ab-8e4c-398c56993384.png)

***
## Class OpenPort

### `public PortReply GetOpenPort(string hostname, int port)`

```csharp
using NetObserver.IpAdressUtility;

var hostname = "8.8.8.8";

OpenPort reqeuest = new OpenPort();
var response = reqeuest.GetOpenPort(hostname, 27015);
Console.WriteLine("Ready");
Console.WriteLine(response.Port);
Console.WriteLine(response.Status.ToString());
```
![image](https://user-images.githubusercontent.com/46771781/166626780-6f6ced49-89b0-4765-9e6e-e5b932765d7a.png)

***

### ` public List<PortReply> GetOpenPort(string hostname, int startPort, int endPort)`

```csharp
using NetObserver.IpAdressUtility;

var hostname = "8.8.8.8";

OpenPort reqeuest = new OpenPort();
var response = reqeuest.GetOpenPort(hostname, 27013, 27017);
Console.WriteLine("Ready");
Console.WriteLine(response.Count);
```
![image](https://user-images.githubusercontent.com/46771781/166626651-1e1791a1-077b-46a7-aae8-9ea4a84c959e.png)
