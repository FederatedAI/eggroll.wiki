**Polling client（IP: 192.168.0.1	partyID:10000）：**

eggroll.properties加入配置：

```properties
eggroll.rollsite.polling.client.enabled=true
```

route_table.json：

```properties
default字段配置Polling server的IP和端口，如下：
"default":
{
  "default":[
    {
      "port": 9370,						<--此处配置Polling server的端口-->
      "ip": "192.168.0.2"			<--此处配置Polling server的IP-->
    }
  ]
}
```



**Polling server（IP: 192.168.0.2	partyID:10001）：**

eggroll.properties加入配置:

```properties
eggroll.rollsite.polling.server.enabled=true
eggroll.rollsite.polling.concurrency=50					#polling 并发度，可根据机器资源配置
```

route_table.json：

```properties
对于polling客户端一方，加入如下配置：
"10000":
{
  "default":[
    {
      "port": -1,					<--Polling server无Polling client的信息，此处可不做配置，默认可配置-1-->
      "ip": "",						<--Polling server无Polling client的信息，此处可不做配置，默认可配置""-->
      "is_polling": true	<--配置true，Polling server则会标志10002为Polling client-->
    }
  ]
}
```

