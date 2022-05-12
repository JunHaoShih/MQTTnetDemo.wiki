此為用MQTTnet實作的客戶端聊天室Winform視窗，這邊講解MQTTChatClient的核心部分`MQTTChatClientHandler.cs`的實作方法
## MQTTChatClientHandler

### 初始化MqttClient
要建立MQTT客戶端前，必須先建立MQTT的IMqttClientOptions，建立方法如下
```csharp
var options = new MqttClientOptionsBuilder()
    .WithTcpServer(ip, port)
    .WithCredentials(userName, password)
    // ClientId不給的話，系統會自動生成
    // PS: 所有連線的ClientId要一致，才有辦法收到離線的訊息
    .WithClientId(userName)
    .WithCleanSession(true)
    .WithCommunicationTimeout(TimeSpan.FromSeconds(2))
    .Build();
```

ClientOptions建立好後，再來就要開始準備MqttClient，建立方法如下
```csharp
var mqttClient = new MqttFactory().CreateMqttClient();
```
基本上mqttClient就已經可以直接啟動了，不過MQTTnet還提供了很多Handler來處理連線，接下來會開始講解IMqttClient提供的Handler要如何使用

首先IMqttClient提供的Handler總共有以下幾個
```csharp
mqttClient.ApplicationMessageReceivedHandler = new MqttApplicationMessageReceivedHandlerDelegate(OnMessageReceived);
mqttClient.ConnectedHandler = new MqttClientConnectedHandlerDelegate(OnClientConnected);
mqttClient.DisconnectedHandler = new MqttClientDisconnectedHandlerDelegate(OnClientDisconnected);
```

#### ApplicationMessageReceivedHandler
ApplicationMessageReceivedHandler是一個MqttApplicationMessageReceivedHandlerDelegate，是用來處理發送訊息的事件，  
其delegate的method如下
```csharp
/// <summary>
/// 處理收到server傳來的訊息要怎麼處理
/// </summary>
/// <param name="e"></param>
private void OnMessageReceived(MqttApplicationMessageReceivedEventArgs e)
{
    // e.ApplicationMessage.Payload為server傳來的訊息，為byte[]，請自行轉換
    var message = Encoding.UTF8.GetString(e.ApplicationMessage.Payload ?? new byte[0]);
    // Do whatever you want
}
```
server端傳送的訊息都在`e.ApplicationMessage`內，`Topic`跟`Payload`都在裡面

#### ConnectedHandler
ConnectedHandler是一個MqttClientConnectedHandlerDelegate，是用來處理連線成功的事件，  
其delegate的method如下
```csharp
/// <summary>
/// 處理客戶端連線成功時要處理的事情
/// </summary>
/// <param name="e"></param>
private void OnClientConnected(MqttClientConnectedEventArgs e)
{
    // Do whatever you want
}
```

#### DisconnectedHandler
DisconnectedHandler是一個MqttClientDisconnectedHandlerDelegate，是用來處理連線失敗的事件，  
其delegate的method如下
```csharp
/// <summary>
/// 處理客戶端離線時要處理的事情，記得處理中斷狀態與server的exception
/// </summary>
/// <param name="e"></param>
private void OnClientDisconnected(MqttClientDisconnectedEventArgs e)
{
    // ClientWasConnected為true表示斷線是發生在連線成功後，反之表示連一開始的連線都沒有成功
    if (e.Exception != null && e.ClientWasConnected)
    {
        MessageBox.Show($"發生錯誤{Environment.NewLine}{e.Exception.Message}", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
    }
    // TODO Do whatever you want
}
```
其中`e.Exception != null && e.ClientWasConnected`為連線成功後中斷的狀態

### Subscribe
向server發送訂閱請求
```csharp
/// <summary>
/// 向MQTT伺服器訂閱Topic
/// </summary>
/// <param name="topic">Topic名稱</param>
/// <returns></returns>
public async Task SubscribeAsync(string topic, Action<string> OnError)
{
    try
    {
        var topicFilter = new MqttTopicFilterBuilder()
        .WithTopic(topic)
        // Qos要大於0，客戶端才可收到離線訊息
        // AtMostOnce = 0, AtLeastOnce = 1, ExactlyOnce = 2
        .WithQualityOfServiceLevel(MqttQualityOfServiceLevel.ExactlyOnce)
        .Build();
        await mqttClient.SubscribeAsync(topicFilter);
    }
    catch (Exception e)
    {
        OnError(e.ToString());
    }
}
```
### Publish
向server發佈訊息
```csharp
/// <summary>
/// 非同步發布訊息
/// </summary>
/// <param name="topic">向指定Topic發布</param>
/// <param name="chatMessage">發布訊息</param>
/// <returns></returns>
public async Task PublishAsync(string topic, string userInput, Action<string> OnError)
{
    try
    {
        // 將ChatMessage轉換成json字串
        ChatRoomMessage chatRoomMessage = new ChatRoomMessage { UserName = userName, ChatMessage = new ChatText(userInput), Topic = topic };
        //ChatMessage chatMessage = new ChatMessage() { UserName = userName, Message = userInput };
        var message = JsonConvert.SerializeObject(chatRoomMessage);
        var applicationMessage = new MqttApplicationMessageBuilder()
            .WithTopic(topic)
            .WithPayload(Encoding.UTF8.GetBytes(message))
            // Qos要大於0，客戶端才可收到離線訊息
            // AtMostOnce = 0, AtLeastOnce = 1, ExactlyOnce = 2
            .WithQualityOfServiceLevel(MqttQualityOfServiceLevel.ExactlyOnce)
            //.WithRetainFlag(true)
            .Build();
        await mqttClient.PublishAsync(applicationMessage);
    }
    catch (Exception e)
    {
        OnError(e.ToString());
    }
}
```

### 啟動Client
在clientOptions以及handler都設定好後，就可以啟動client了
```csharp
await mqttClient.ConnectAsync(options);
```
到這裡client就大功告成了!

### 實作
詳細實作方式請參閱[MQTTChatClientHandler.cs][MQTTChatClientHandler]與[MqttService.cs][MqttService]

[MQTTChatClientHandler]: <https://github.com/JunHaoShih/MQTTnetDemo/blob/master/MQTTChatClient/MQTT/MQTTChatClientHandler.cs>
[MqttService]: <https://github.com/JunHaoShih/MQTTnetDemo/blob/master/MQTTChatClient/Service/MqttService.cs>