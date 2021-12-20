Welcome to the MQTTnetDemo wiki!

PS: 本範例MQTTnet版本為`3.1.1`，而.NET版本為`.NET Core 3.1`  
此Wiki將會一步一步帶您了解此Demo是如何用MQTTnet來實作MQTTClient、TCP Server與WebSocket Server

講解順序為
 - [MQTTBrokerConsole][MQTTBrokerConsole]
 - [MQTTBrokerAspDotNetWebSocket][MQTTBrokerAspDotNetWebSocket]
 - [MQTTChatClient][MQTTChatClient]

首先會先講解支援TCP連線的聊天MQTT伺服器`MQTTBrokerConsole`  
再來是同時支援TCP與WebSocket連線的Web聊天MQTT伺服器`MQTTBrokerAspDotNetWebSocket`  
最後是可以用TCP與WebSocket連線的MQTT Client聊天室`MQTTChatClient`  
其中`MQTTBrokerConsole`只支援TCP，而`MQTTBrokerAspDotNetWebSocket`支援TCP與WebSocket

  [MQTTBrokerConsole]: <https://github.com/JunHaoShih/MQTTnetDemo/wiki/MQTTBrokerConsole>
  [MQTTBrokerAspDotNetWebSocket]: <https://github.com/JunHaoShih/MQTTnetDemo/wiki/MQTTBrokerAspDotNetWebSocket>
  [MQTTChatClient]: <https://github.com/JunHaoShih/MQTTnetDemo/wiki/MQTTChatClient>