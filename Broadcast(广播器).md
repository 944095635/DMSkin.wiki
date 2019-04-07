广播主要是解决C/S（Winform和WPF都可以）中不同Window，Page，UserControl，ViewModel之间的消息通知。

你可以在任何类中注册广播，也可以在任何类中推送这个广播，注册接收器的地方都会收到广播。

## 1.单项通知广播(适用于**单项广播**通知通知)

#### 步骤1:初始化
在App.cs中 重写 OnStartup
```csharp
protected override void OnStartup(StartupEventArgs e)
{
    //初始化Broadcast
    Broadcast.Initialize();
}
```

#### 步骤2:在你需要广播通知的地方注册广播接收器
```csharp
//注册广播通知
Broadcast.RegisterBroadcast<string>(BroadcastType.Data,(data)=> 
{
    System.Console.WriteLine($"收到广播:{data}");
});
```

#### 步骤3:推送广播消息
```csharp
//推送广播
Broadcast.PushBroadcast(BroadcastType.Data, "Hello world");
```

#### 步骤4:卸载广播接收器
```csharp
//卸载广播接收器
Broadcast.UninstallBroadcast(BroadcastType.Data);
```

## 2.双向广播(发布广播，并发布回传通道，适用于**多个数据回传**)
```csharp
//推送广播
Broadcast.PushBroadcast<string,int>(BroadcastType.Data, "给我你们的ID?",(value)=> 
{
     System.Console.WriteLine($"收到订阅者消息:{value}");
});

//注册广播接收器X，当前接收器的ID为X
Broadcast.RegisterBroadcast<string, int>(BroadcastType.Data, (data, callBack) =>
{
   System.Console.WriteLine($"收到广播:{data}");
   //回发消息,数据类型为int
   callBack(10000);
});
```

## 3.双向广播(发布广播，并接受回传信息,适用于**单个数据回传**)
```csharp
//推送广播
int backId = Broadcast.PushBroadcast<string, int>(BroadcastType.Data, "给我你ID?");

//注册广播接收器X，回传Int数据
Broadcast.RegisterBroadcast<string, int>(BroadcastType.Data, (data) =>
{
     System.Console.WriteLine($"收到广播:{data}");
     //回发消息,数据类型为int
     return 10001;
});
```
