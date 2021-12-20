MQTTBrokerAspDotNetWebSocket是一個基於ASP.NET Core Web API上的MQTT Server，同時支援WebSocket與TCP二種連線

相較於[MQTTBrokerConsole][MQTTBrokerConsole]，MQTTBrokerAspDotNetWebSocket要設定的東西就相對比較多，下面會講解會使用到的元件以及設定方式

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
## MQTTChatService
在本範例中，我們會建立一個Service來專門處理MQTT server的初始化(IMqttServerOptions與server handler)以及server各種事件的處理

### MqttServerOptions初始化
初始化ServerOptions，下面為初始化method  
此method會在Startup.cs中的ConfigureServices使用
```csharp
/// <summary>
/// 初始化AspNetMqttServerOptions並build
/// </summary>
/// <param name="optionsBuilder"></param>
public void BuildMqttServerOptions(AspNetMqttServerOptionsBuilder optionsBuilder)
{
    optionsBuilder.WithoutDefaultEndpoint()
        // 使用persistent Sessions，這樣離線後再次連線的客戶端才有辦法收到離線
        // (前提是客戶端使用相同ClientId登入與Qos > 0，之後會額外講解)
        .WithPersistentSessions()
        // 設定backlog
        .WithConnectionBacklog(appSettings.MqttBacklogs)
        // 設定客戶端驗證
        .WithConnectionValidator(ValidateConnector)
        // 設定訂閱攔截
        .WithSubscriptionInterceptor(InterCeptSubscription)
        // 設定訊息攔截
        .WithApplicationMessageInterceptor(InterceptMessage)
        .Build();
}
```
客戶端驗證method
```csharp
 /// <summary>
/// 驗證使用者
/// </summary>
/// <param name="context"></param>
private void ValidateConnector(MqttConnectionValidatorContext context)
{
    // context中有UserName、Password、ClientCertificate等大量資訊給你去做驗證，下面用UserName、Password為範例
    if (context.Username == "Valid" && context.Password == "Password")
    {
        Console.WriteLine($"使用者: { userName } 為合法使用者");
    }
    else
    {
        Console.WriteLine($"使用者: { userName } 為非法使用者");
        // 回傳任何非Success的MqttConnectReasonCode
        context.ReasonCode = MqttConnectReasonCode.BadUserNameOrPassword;
    }
}
```
攔截訂閱method
```csharp
/// <summary>
/// 攔截訂閱
/// </summary>
/// <param name="context"></param>
private void InterceptSubscription(MqttSubscriptionInterceptorContext context)
{
    // Do whatever you want
    context.AcceptSubscription = true;
}
```
攔截訊息method
```csharp
/// <summary>
/// 攔截訊息
/// </summary>
/// <param name="context"></param>
private void InterceptMessage(MqttApplicationMessageInterceptorContext context)
{
    // Do whatever you want
    context.AcceptPublish = true;
}
```

### Server handler設定
server options build好後，就要開始設定MQTT server的handler，下面為初始化method  
此method會在Startup.cs中的Configure使用
```csharp
/// <summary>
/// 設定MQTT server的handler
/// </summary>
/// <param name="mqttServer"></param>
public void ConfigureMqttServer(IMqttServer mqttServer)
{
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

    this.mqttServer = mqttServer;
}
```
接收到客戶端發送的訊息事件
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
    // 這邊值得注意的地方是e.ApplicationMessage.Payload是可以改的，所以想要修改客戶端傳來的訊息就是從這裡直接改Payload
}
```
客戶端成功連線server的事件
```csharp
/// <summary>
/// 客戶端成功連線server的事件
/// </summary>
/// <param name="e"></param>
private void OnClientConnected(MqttServerClientConnectedEventArgs e)
{
    // Do whatever you want
    Console.WriteLine($"客戶端: { e.ClientId } 已連接!");
}
```
客戶端斷線的事件
```csharp
/// <summary>
/// 客戶端斷線的事件
/// </summary>
/// <param name="e"></param>
private void OnClientDisconnected(MqttServerClientDisconnectedEventArgs e)
{
    // Do whatever you want
    Console.WriteLine($"客戶端: { e.ClientId } 已離線!");
}
```
客戶端向server訂閱特定Topic的事件
```csharp
/// <summary>
/// 客戶端向server訂閱特定Topic
/// </summary>
/// <param name="e"></param>
private void OnTopicSubscribe(MqttServerClientSubscribedTopicEventArgs e)
{
    // Do whatever you want
    string message = $"客戶端: { e.ClientId } 已進入「{ e.TopicFilter.Topic }」!";
    Console.WriteLine(message);
    // 此為server向客戶端publish訊息的method，後面會說明
    PublishMessage(e.TopicFilter.Topic, message);
}
```
客戶端向server取消訂閱特定Topic的事件
```csharp
/// <summary>
/// 客戶端向server取消訂閱特定Topic
/// </summary>
/// <param name="e"></param>
private void OnTopicUnsubscribe(MqttServerClientUnsubscribedTopicEventArgs e)
{
    // Do whatever you want
    string message = $"客戶端: { e.ClientId } 已離開「{ e.TopicFilter }」!";
    Console.WriteLine(message);
    // 此為server向客戶端publish訊息的method，後面會說明
    PublishMessage(e.TopicFilter, message);
}
```
前面二個訂閱事件都有使用到PublishMessage，此method為server端向客戶端publish訊息，method內容如下
```csharp
private void PublishMessage(string topic, string payload, MqttQualityOfServiceLevel qos = MqttQualityOfServiceLevel.ExactlyOnce, bool retain = false)
{
    var message = new MqttApplicationMessageBuilder()
        .WithTopic(topic)
        .WithPayload(payload)
        .WithQualityOfServiceLevel(qos)
        .WithRetainFlag(retain)
        .Build();

    mqttServer.PublishAsync(message);
}
```
到這裡，MQTTChatService就大功告成  
因為講解關係，我上面的method只會寫必要的東西，若要看詳細實作方式，請參考[MQTTChatService][MQTTChatService]

---
## Program.cs
service實作完後，就要開始設定web server了，我們先從Program.cs開始  
在開始之前，這邊先看一下我們appsettings.json的內容
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "Sqlite": "data source=MqttChatServer.sqlite"
  },
  "AppSettings": {
    "KestrelSettings": {
      "MqttPort": 1883,
      "HttpPort": 5000,
      "HttpsPort": 5001
    },
    "MqttBacklogs": 100
  }
}
```
然後開始Porgram.cs的設定
```csharp
public class Program
{
    public static void Main(string[] args)
    {
        CreateHostBuilder(args).Build().Run();
    }

    private static IHostBuilder CreateHostBuilder(string[] args)
    {
        // 將appsettings.json讀近來，已取得Kestrel的設定
        var config = new ConfigurationBuilder()
            .AddJsonFile("appsettings.json", false)
            .Build();

        var mqttPort = int.Parse(config["AppSettings:KestrelSettings:MqttPort"]);
        var httpPort = int.Parse(config["AppSettings:KestrelSettings:HttpPort"]);
        var httpsPort = int.Parse(config["AppSettings:KestrelSettings:HttpsPort"]);

        return Host.CreateDefaultBuilder(args)
            // 由於我使用Autofac，因此這邊要改用Autofac的ServiceProviderFactory，沒用Autofac就把它拿掉
            .UseServiceProviderFactory(new AutofacServiceProviderFactory())
            .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseKestrel(kestrelServerOptions =>
            {
                // 設定MQTT的預設TCP Port
                kestrelServerOptions.ListenAnyIP(mqttPort, configure => configure.UseMqtt());
                // 設定預設http Port
                kestrelServerOptions.ListenAnyIP(httpPort);
                // 設定預設https Port
                //kestrelServerOptions.ListenAnyIP(httpsPort, configure => configure.UseHttps());
            }).UseStartup<Startup>();
        });
    }
}
```
其中一點很重要的地方是，MQTT的WebSocket port走的跟http port相同，因為我們設定的http port是5000，所以MQTT WebSocket也是5000  
若要看詳細實作方式，請參考[Program.cs][Program]

---
## Startup.cs
在Startup.cs內，我們將會初始化MQTT service  
初始化會分二部分
 - ConfigureServices
 - Configure

### ConfigureServices
將MQTTChatService以singleton加入services，並把MQTT server加入service(用BuildMqttServerOptions初始化server options)
```csharp
public void ConfigureServices(IServiceCollection services)
{
    // 取得AppSettings並加入並作為singleton加入service
    var appSettings = Configuration.GetSection("AppSettings").Get<AppSettings>(c => c.BindNonPublicProperties = true);
    services.AddSingleton(appSettings);

    // 加入CORS
    services.AddCors();

    // 將MQTTChatService物件作為singleton加入service
    services.AddSingleton<MQTTChatService>();

    // 加入 MQTT Service
    services
        .AddHostedMqttServerWithServices(aspNetMqttServerOptionsBuilder =>
        {
            var mqttService = aspNetMqttServerOptionsBuilder.ServiceProvider.GetRequiredService<MQTTChatService>();
            // 利用MQTTChatService去Build IMqttServerOptions
            mqttService.BuildMqttServerOptions(aspNetMqttServerOptionsBuilder);
        })
        .AddMqttConnectionHandler()
        .AddConnections();

    services.AddControllers();
}
```
### Configure
這裡我們會在Endpoints中設定WebSocket的路由為/mqtt  
同時在UseMqttServer中用ConfigureMqttServer初始化server handler
```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    // 設定CORS
    app.UseCors(
        options => options.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader()
    );

    app.UseHttpsRedirection();

    app.UseRouting();

    app.UseAuthorization();

    // 設定EndPoints
    app.UseEndpoints(endpoints =>
    {
        // Setup EndPoints for Controller actions
        endpoints.MapControllers();
        // 將MQTT的連線對應到"/mqtt"路徑
        endpoints.MapConnectionHandler<MqttConnectionHandler>(
            "/mqtt",
            httpConnectionDispatcherOptions =>
                httpConnectionDispatcherOptions.WebSockets.SubProtocolSelector =
                    protocolList => protocolList.FirstOrDefault() ?? string.Empty);
    });

    // 用MQTTChatService去設定IMqttServer
    app.UseMqttServer(server =>
        app.ApplicationServices.GetRequiredService<MQTTChatService>().ConfigureMqttServer(server));
}
```
到這裡，所有設定就大功告成了  
若要看詳細實作方式，請參考[Startup.cs][Startup]

---
## 連線URL
本範例支援TCP與WebSocket二種連線，而二種連線的URL並不相同
### TCP
TCP: `<YourIP>:1883`  
其中port 1883是在Program.cs中設定的
### WebSocket
WebSocket: `ws://<YourIP>:5000/mqtt`  
其中port 5000是在Program.cs中設定的(http port)  
而路由`/mqtt`是在Startup.cs中的Configure設定的


  [MQTTBrokerConsole]: <https://github.com/JunHaoShih/MQTTnetDemo/tree/master/MQTTBrokerConsole>
  [MQTTChatService]: <https://github.com/JunHaoShih/MQTTnetDemo/blob/master/MQTTBrokerAspDotNetWebSocket/MQTT/MQTTChatService.cs>
  [Program]: <https://github.com/JunHaoShih/MQTTnetDemo/blob/master/MQTTBrokerAspDotNetWebSocket/Program.cs>
  [Startup]: <https://github.com/JunHaoShih/MQTTnetDemo/blob/master/MQTTBrokerAspDotNetWebSocket/Startup.cs>
