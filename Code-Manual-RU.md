# Структура

> NetObserver.csproj
>> **PingUtility(folder)**
>>> _IcmpRequestSender.cs_
>
>>> _PingClassic.cs_
>
>> **TracerouteUtility(folder)**
>>> _Traceroute.cs_


***

# Классы и работа с методами.

## class `IcmpRequestSender` [Nostatic]

***

_Делает попытку отправки ICMP запроса._

> Использует при работе стандартную библиотеку Microsift - System.Net.NetworkInformation. 
Создает экземпляры класса Ping и PingReply.

### Методы: 
- `public PingReply RequestIcmp(string hostname)` - Принимает имя конечного хоста для отправки одного ICMP-ECHO пакета. [return **PingReply**]

- `public PingReply RequestIcmp(string hostname, int timeout)` - Принимает имя конечного хоста для отправки одного ICMP-ECHO пакета, с указанным таймаутом ожидания ответа. [return **PingReply**]

- ` public PingReply RequestIcmp(string hostname, int timeout, byte[] buffer, PingOptions options)` - Позволяет разработчику полностью кастомизировать ICMP запрос. [PingOptions](https://docs.microsoft.com/ru-ru/dotnet/api/system.net.networkinformation.pingoptions?view=net-6.0) включает в себя: _TTL_ и _DontFragment_. [return **PingReply**]


## class `PingClassic` [Nostatic]

***

_Реализует классическое поведение утилиты ping в Windows._

### Методы: 
-  `public List<PingReply> RequestPing(string hostname)` - Принимает имя хоста и делает 4 ICMP запроса в его сторону. Возвращает список из PingReply объектов. [return **List<PingReply>**]

- `public List<PingReply> RequestPing(string hostname, int repeat)` - Принимает имя хоста и делает указанное в _repeat_ количество ICMP запросов в его сторону. [return **List<PingReply>**]

- `public List<PingReply> RequestPing(string hostname, int timeout, int repeat)` - Принимает имя хоста и делает указанное в _repeat_ количество ICMP запросов в его сторону. Добавлена возможность установки таймаута ожидания ответа от ICMP запроса. [return **List<PingReply>**]


## class `Traceroute` [Nostatic]

***
_Реализует с помощью кода утилиту traceroute. **НЕ** составляет статистику задержки ответа как это сделано в Windows утилите._

### Поля: 
> Все настройки взяты из дефолтных настроек в [документации](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping) утилиты ping

- `private int _timeout` = 4000; - Указывает максимальное время (после отправки сообщения проверки связи) ожидания сообщения ответа проверки связи ICMP в миллисекундах по умолчанию. 

- `private int _maxTtl` = 30; - Задает по умолчанию число узлов маршрутизации, которые могут переадресовывать пакет Ping, прежде чем он будет удален.

-  `private byte[] _buffer` = new byte[32]; - Массив Byte по умолчанию, содержащие данные, отправляемые с сообщением проверки связи ICMP и возвращаемые с сообщением ответа проверки связи ICMP. 

- `private bool _fragment` = false; - задает значение, которое управляет фрагментацией данных, отправляемых на удаленный узел.

### Методы: 
- public IEnumerable<string> GetIpTraceRoute(string hostname) - Возвращает список IP-адресов маршрута до указанного в hostname хоста. [return **IEnumerable<string>**]

- `public IEnumerable<string> GetIpTraceRoute(string hostname, int timeout, byte[] buffer, bool frag, int ttl, int maxTll)` - Позволяет пользователю полностью настроить трассировку. Особенностью является указание старта TTL для ICMP пакета в аргументе _int ttl_. [return **IEnumerable<string>**]

- `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname)` -  Возвращает список IP-адресов маршрута до указанного в hostname хоста с детальной информацией, о каждом узле маршрута. Информация содержится в объекте PingReply . [return **IEnumerable<PingReply>**]

- `public IEnumerable<PingReply> GetDetailTraceRoute(string hostname, int timeout, byte[] buffer, bool frag, int ttl, int maxTtl)` - Позволяет пользователю полностью настроить трассировку детальную трассировку маршрута. Особенностью является указание старта _TTL_ для ICMP пакета в аргументе _int ttl_ и максимального количества прыжков в _maxTll_. [return **IEnumerable<PingReply>**]