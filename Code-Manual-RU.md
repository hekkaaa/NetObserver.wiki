# Структура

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

# Классы и работа с методами.

## class `IcmpRequestSender` [Nostatic]

_Делает попытку отправки ICMP запроса._

> Использует при работе стандартную библиотеку Microsoft - System.Net.NetworkInformation. 
Создает экземпляры класса Ping и PingReply.

### Методы: 
- `public PingReply RequestIcmp(string hostname)` - Принимает имя конечного хоста для отправки одного ICMP-ECHO пакета. [return **PingReply**]

- `public PingReply RequestIcmp(string hostname, int timeout)` - Принимает имя конечного хоста для отправки одного ICMP-ECHO пакета, с указанным таймаутом ожидания ответа. [return **PingReply**]

- ` public PingReply RequestIcmp(string hostname, int timeout, byte[] buffer, PingOptions options)` - Позволяет разработчику полностью кастомизировать ICMP запрос. [PingOptions](https://docs.microsoft.com/ru-ru/dotnet/api/system.net.networkinformation.pingoptions?view=netstandard-2.0) включает в себя: _TTL_ и _DontFragment_. [return **PingReply**]

***

## class `IcmpRequestSenderAsync` [Nostatic]

_Делает асинхронную отправку ICMP запроса._

> Использует при работе стандартную библиотеку Microsoft - System.Net.NetworkInformation. 
Создает экземпляры класса Ping.

### Методы: 
- `public async Task<PingReply> RequestPingAsync(string hostname)` - Принимает имя конечного хоста для отправки одного асинхронного ICMP-ECHO пакета. [return **Task<PingReply>**]

- `public PingReply RequestIcmp(string hostname, int timeout)` - Принимает имя конечного хоста для отправки одного асинхронного ICMP-ECHO пакета, с указанным таймаутом ожидания ответа. [return **Task<PingReply>**]


***


## class `PingClassic`\ `PingClassicAsync` [Nostatic]

_Реализует классическое поведение утилиты ping в Windows._

### Методы: 
-  `public List<PingReply> RequestPing(string hostname)` - Принимает имя хоста и делает 4 ICMP запроса в его сторону. Возвращает список из PingReply объектов. [return **List<PingReply>**]

- `public List<PingReply> RequestPing(string hostname, int repeat)` - Принимает имя хоста и делает указанное в _repeat_ количество ICMP запросов в его сторону. [return **List<PingReply>**]

- `public List<PingReply> RequestPing(string hostname, int timeout, int repeat)` - Принимает имя хоста и делает указанное в _repeat_ количество ICMP запросов в его сторону. Добавлена возможность установки таймаута ожидания ответа от ICMP запроса. [return **List<PingReply>**]

***

## class `Traceroute` \ `TracerouteAsync` [Nostatic]

_Реализует с помощью кода утилиту traceroute. **НЕ** составляет статистику задержки ответа как это сделано в Windows утилите._

### Поля: 
> Все настройки взяты из дефолтных настроек в [документации](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping) утилиты ping

- `private int _timeout` = 4000; - Указывает максимальное время (после отправки сообщения проверки связи) ожидания сообщения ответа проверки связи ICMP в миллисекундах по умолчанию. 

- `private int _maxTtl` = 30; - Задает по умолчанию число узлов маршрутизации, которые могут переадресовывать пакет Ping, прежде чем он будет удален.

- `private byte[] _buffer` = new byte[32]; - Массив Byte по умолчанию, содержащие данные, отправляемые с сообщением проверки связи ICMP и возвращаемые с сообщением ответа проверки связи ICMP. 

- `private bool _fragment` = false; - задает значение, которое управляет фрагментацией данных, отправляемых на удаленный узел.

### Методы: 
- `public IEnumerable<string> GetIpTraceRoute(string hostname)` - Возвращает список IP-адресов маршрута до указанного в hostname хоста. [return **IEnumerable<string>**]

- `public IEnumerable<string> GetIpTraceRoute(string hostname, int timeout, byte[] buffer, bool frag, int ttl, int maxTll)` - Позволяет пользователю полностью настроить трассировку. Особенностью является указание старта TTL для ICMP пакета в аргументе _int ttl_. [return **IEnumerable<string>**]

- `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname)` - Возвращает список IP-адресов маршрута до указанного хоста с детальной информацией, о каждом узле маршрута. Информация содержится в объекте PingReply . [return **IEnumerable<PingReply>**]

- `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname, int timeout, byte[] buffer, bool frag, int ttl, int maxTtl)` - Позволяет пользователю полностью настроить трассировку детальную трассировку маршрута. Особенностью является указание старта _TTL_ для ICMP пакета в аргументе _int ttl_ и максимального количества прыжков в _maxTll_. [return **IEnumerable<PingReply>**]


***

## class `LocalIp`

_Определяет локальный IP адрес хоста. В начале берет IP адреса назначенные "DHCP", если таких нет, идет смотреть назначенные "Вручную" ( Manual )._

### Поля: 

- `private static List<string> _listIp`; - Список для заполнения результатами работы метода _GetIpv4Localhost()_.
- `private static List<Tuple<PrefixOrigin, string>> _listTuples` - Список для заполнения результатами работы метода _GetAllIpv4NetInterface()_.

### Методы: 
- `public static string GetIpLocalhost()` - Возвращает IP-адрес локального хоста. [return **string**]
- `public static List<Tuple<PrefixOrigin, string>> GetAllIpv4NetInterface()` - Возвращает кортеж указывающий каким образом был задан префикс сети IP-адреса и сам IP-адрес. [return **List<Tuple<PrefixOrigin, string>>**]


***

## class `DnsInfo`

_Разбивает простую функциональность разрешения доменных имен на отдельные задачи._

### Методы: 
- `public static string DnsHostname(string hostname)` - Получает DNS-имя хоста. [return **string**]
- `public static string[] DnsAliases(string hostname)` - Получает список псевдонимов, связанных с хостом. [return **List<Tuple<PrefixOrigin, string>>**]
- `public static IPAddress[] DnsAddressList(string hostname)` - Получает список IP-адресов, связанных с узлом. [return **string[]**]


***


## class `OpenPort` [Nostatic]

_Пробует проверить открыт ли порт по протоколу TCP._

> Рекомендуется предварительно проверить доступность удаленного хоста. Иначе, если хост не доступен - время работы метода будет сильно увеличена.

### Методы: 
- `public PortReply GetOpenPort(string hostname, int port)` - Проверяет открыт ли порт и возвращает объект информацией. [return **PortReply**]
- `public List<PortReply> GetOpenPort(string hostname, int startPort, int endPort)` - Проверяет открыты ли порты в указанном диапазоне и возвращает объект информацией. [return **List<PortReply> **]


***


## enum `PortStatus`

_Содержит перечисления статусов для работы в классе PortReply._

### Перечисления: 
-  Open = 1, Closed


***


## class `PortReply` [Nostatic]

_Класс-модель для работы с утилитами проверки портов класса OpenPort._

### Свойства: 
- `public int Port { get; private set; }` - Должен содержать номер порта. Открыт для записи только через конструктор.
- `public PortStatus Status { get; private set; }` - Должен содержать статус из enum PortStatus. Открыт для записи только через конструктор.

### Конструктор: 
- `public PortReply(int port, PortStatus status)` - Записывает передаваемые в свойства.






---




# Примеры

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
