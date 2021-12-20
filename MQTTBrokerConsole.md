MQTTBrokerConsole是用一個TCP MQTT Server，不支援WebSocket

---
## NuGet
以下是本專案使用的library
 - MQTTnet.AspNetCore
 - MQTTnet.Extensions.WebSocket4Net
 - NewtonSoft.Json
 - Autofac
 - AutoFac.Extensions.DependencyInjection
 - Microsoft.Data.Sqlite

### MQTTnet.AspNetCore 與 MQTTnet.Extensions.WebSocket4Net
相較於在Console上使用的`MQTTnet`，要在ASP.NET Core上架設MQTT Server，就必須使用`MQTTnet.AspNetCore`  
但是這樣還不夠，因為只有`MQTTnet.AspNetCore`的話，他還是只支援TCP連線，  
使用`MQTTnet.Extensions.WebSocket4Net`才有辦法讓Server使用WebSocket

### Autofac
會使用Autofac只是單純我習慣了Autofac，你想要用其他Ioc Container也完全沒問題

### Microsoft.Data.Sqlite
本範例用Sqlite只是單純用來展示MQTT Server如何處理客戶端傳來的訊息，而我選擇的方法是存入Sqlite中

---

MQTTBrokerConsole事實上非常簡單，只需要實作完MQTTChatHandler後在Program啟動就可以

## MQTTChatHandler
MqttServer要啟動，需要設定IMqttServerOptions以及IMqttServer本身，最後再用IMqttServer.StartAsync(IMqttServerOptions)即可，下面會依序講解IMqttServerOptions、IMqttServer要怎麼設定
### IMqttServerOptions設定
IMqttServerOptions需要使用MqttServerOptionsBuilder來建立，建立方法如下
```csharp
var serverOptions = new MqttServerOptionsBuilder()
    .WithConnectionBacklog(100)
    .WithDefaultEndpointPort(1883)
    // 設定連線者的驗證
    .WithConnectionValidator(ValidateConnector)
    // 設定訂閱的攔截事件
    .WithSubscriptionInterceptor(InterCeptSubscription)
    // 設定訊息的攔截事件
    .WithApplicationMessageInterceptor(InterceptMessage)
    .Build();
```
裡面除了`WithDefaultEndpointPort`以外，其他都是非必要
以下是使用者驗證
```csharp
/// <summary>
/// 驗證使用者
/// </summary>
/// <param name="context"></param>
private void ValidateConnector(MqttConnectionValidatorContext context)
{
    // 以下為驗證範例
    if (context.Password == "Password" && !String.IsNullOrWhiteSpace(context.Username))
    {
        Console.WriteLine($"使用者: { context.Username } 為合法使用者");
    }
    else
    {
        Console.WriteLine($"使用者: { context.Username } 為非法使用者");
        // 驗證失敗context.ReasonCode就回傳任何非MqttConnectReasonCode.Success的ReasonCode即可
        context.ReasonCode = MqttConnectReasonCode.BadUserNameOrPassword;
    }
}
```
以下是訊息攔截
```csharp
/// <summary>
/// 攔截訊息
/// </summary>
/// <param name="context"></param>
private void InterceptMessage(MqttApplicationMessageInterceptorContext context)
{
    // TODO 根據你的喜好判斷是否接受訊息發布
    context.AcceptPublish = true;
}
```
以下是訂閱攔截
```csharp
/// <summary>
/// 攔截訂閱
/// </summary>
/// <param name="context"></param>
private void InterCeptSubscription(MqttSubscriptionInterceptorContext context)
{
    // TODO 根據你的喜好判斷是否接受使用者訂閱
    context.AcceptSubscription = true;
}
```
### IMqttServer設定
ServerOptions建立好後，再來就要開始準備MqttServer，建立方法如下
```csharp
var mqttServer = new MqttFactory().CreateMqttServer();
```
基本上mqttServer就已經可以直接啟動了，不過MQTTnet還提供了很多Handler來處理客戶端的連線，接下來會開始講解IMqttServer提供的Handler要如何使用

首先IMqttServer提供的Handler總共有以下幾個
```csharp
var mqttServer = new MqttFactory().CreateMqttServer();
// 設定server接收到客戶端發送的訊息的事件
mqttServer.ApplicationMessageReceivedHandler = new MqttApplicationMessageReceivedHandlerDelegate(OnApplicationMessageReceived);
// 設定客戶端成功連線server的事件
mqttServer.ClientConnectedHandler = new MqttServerClientConnectedHandlerDelegate(OnClientConnected);
// 設定客戶端斷線的事件
mqttServer.ClientDisconnectedHandler = new MqttServerClientDisconnectedHandlerDelegate(OnClientDisconnected);
// 設定客戶端向server訂閱特定Topic的事件
mqttServer.ClientSubscribedTopicHandler = new MqttServerClientSubscribedTopicHandlerDelegate(OnTopicSubscribe);
// 客戶端向server取消訂閱特定Topic的事件
mqttServer.ClientUnsubscribedTopicHandler = new MqttServerClientUnsubscribedTopicHandlerDelegate(OnTopicUnsubscribe);
```

#### ApplicationMessageReceivedHandler
ApplicationMessageReceivedHandler是一個MqttApplicationMessageReceivedHandlerDelegate，是用來處理客戶端發送的訊息， 其delegate的method如下
```csharp
/// <summary>
/// 處理server接收到客戶端發送的訊息
/// </summary>
/// <param name="e"></param>
private void OnApplicationMessageReceived(MqttApplicationMessageReceivedEventArgs e)
{
    // 客戶針對的Topic
    string topic = e.ApplicationMessage.Topic;
    // Payload是客戶端發送過來的訊息，為byte[]，請依照自己的需求轉換
    string message = Encoding.UTF8.GetString(e.ApplicationMessage.Payload ?? new byte[0]);
    // TODO 看你想要對訊息做甚麼
}
```
使用者傳送的訊息都在`e.ApplicationMessage`內，`Topic`跟`Payload`都在裡面

#### ClientConnectedHandler
ClientConnectedHandler是一個MqttServerClientConnectedHandlerDelegate，用來處理客戶端成功連線server的事件， 其delegate的method如下
```csharp
/// <summary>
/// 客戶端成功連線server的事件
/// </summary>
/// <param name="e"></param>
private void OnClientConnected(MqttServerClientConnectedEventArgs e)
{
    Console.WriteLine($"客戶端: { e.ClientId } 已連接!");
    // TODO 看你想要做甚麼
}
```

#### ClientDisconnectedHandler
ClientDisconnectedHandler是一個MqttServerClientDisconnectedHandlerDelegate，用來處理客戶端斷線的事件， 其delegate的method如下
```csharp
/// <summary>
/// 客戶端斷線的事件
/// </summary>
/// <param name="e"></param>
private void OnClientDisconnected(MqttServerClientDisconnectedEventArgs e)
{
    Console.WriteLine($"客戶端: { e.ClientId } 已離線!");
    // TODO 看你想要做甚麼
}
```

#### ClientSubscribedTopicHandler
ClientSubscribedTopicHandler是一個MqttServerClientSubscribedTopicHandlerDelegate，用來處理客戶端向server訂閱特定Topic的事件，其delegate的method如下
```csharp
/// <summary>
/// 客戶端向server訂閱特定Topic
/// </summary>
/// <param name="e"></param>
private void OnTopicSubscribe(MqttServerClientSubscribedTopicEventArgs e)
{
    Console.WriteLine($"客戶端: { e.ClientId } 已訂閱「{ e.TopicFilter.Topic }」!");
    // TODO 看你想要做甚麼
}
```

#### ClientUnsubscribedTopicHandler
ClientUnsubscribedTopicHandler是一個MqttServerClientUnsubscribedTopicHandlerDelegate，用來處理客戶端向server取消訂閱特定Topic的事件， 其delegate的method如下
```csharp
/// <summary>
/// 客戶端向server取消訂閱特定Topic
/// </summary>
/// <param name="e"></param>
private void OnTopicUnsubscribe(MqttServerClientUnsubscribedTopicEventArgs e)
{
    Console.WriteLine($"客戶端: { e.ClientId } 已取消訂閱「{ e.TopicFilter }」!");
    // TODO 看你想要做甚麼
}
```

### 啟動Server
在serverOptions以及handler都設定好後，就可以啟動server了
```csharp
await mqttServer.StartAsync(serverOptions);
```
到這裡server就大功告成了!

### 實作
詳細實作方式請參閱[MQTTChatHandler.cs][MQTTChatHandler]

## Program.cs
只需在Main中呼叫MQTTChatHandler即可
```csharp
static void Main(string[] args)
{
    MQTTChatHandler mQTTHandler = new MQTTChatHandler();
    mQTTHandler.Start();
}
```
## 完整專案
詳細實作方式請參閱[MQTTBrokerConsole][MQTTBrokerConsole]

[MQTTChatHandler]: <https://github.com/JunHaoShih/MQTTnetDemo/blob/master/MQTTBrokerConsole/MQTT/MQTTChatHandler.cs>
[MQTTBrokerConsole]: <https://github.com/JunHaoShih/MQTTnetDemo/tree/master/MQTTBrokerConsole>

