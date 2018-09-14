## 1. 依赖注入和生命周期管理
WebApiClient的HttpApiClient创建的代理实例，适合使用单例模式，在支持依赖注入的项目开发中，应尽量使用依赖注入来完成HttpApiClient的创建和生命周期管理；如果没有依赖注入环境，可以使用全局静态变量来保存HttpApiClient的实例。

接口声明：
```c#
[HttpHost("http://www.mywebapi.com/")]
public interface IMyWebApi : IHttpApi
{
    [HttpGet("webapi/user")]
    ITask<string> GetUserByAccountAsync(string account);
}
```

依赖注入配置：
```c#
// This method gets called by the runtime. Use this method to add services to the container.
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton(HttpApiClient.Create<IMyWebApi>());
    ......
}
```

或使用HttpClientFactory管理HttpClient的创建：
```
```c#
// This method gets called by the runtime. Use this method to add services to the container.
public void ConfigureServices(IServiceCollection services)
{
    services.AddHttpClient("IMyWebApi").AddTypedClient<IMyWebApi>((client, provider) =>
    {
        var httpApiConfig = new HttpApiConfig(client);        
        return HttpApiClient.Create<IMyWebApi>(httpApiConfig);
    });
}
```

接收和使用IMyWebApi代理实例：
```c#
public class HomeController : Controller
{
    private readonly IMyWebApi myWebApi;

    public HomeController(IMyWebApi myWebApi)
    {
        this.myWebApi = myWebApi;
    }

    public async Task<IActionResult> Index(IMyWebApi myWebApi)
    {
        var user = await this.myWebApi.GetUserByAccountAsync("account");
        return View();
    }
}
```

## 2. 包装外部HttpClient或HttpMessageHandler实例
在一些开发环境中，我们可能会得到外部某个HttpMessageHandler或HttpClient实例，比如第三方提供的`DiscoveryHttpClientHandler`实例，使用包装方案，我们就可以使用WebApiClient的声明式接口来操作第三方的Handler实例。

```c#
// This method gets called by the runtime. Use this method to add services to the container.
public void ConfigureServices(IServiceCollection services)
{
    // discoveryHttpClientHandler为第三方提供的HttpMessageHandler实例
    var discoveryHttpClientHandler = new DiscoveryHttpClientHandler();
    
    // 在HttpApiConfig传入HttpMessageHandler
    var config = new HttpApiConfig(discoveryHttpClientHandler);
    
    // 创建HttpApiClient时传入HttpApiConfig
    services.AddSingleton(HttpApiClient.Create<IMyWebApi>(config));
}
```


## 3. 监视请求提交的内容
WebApiClient对Http请求进行的高度抽象，只有声明，没有实现，在没有熟悉WebApiClient的情况下，我们开发中可能需要在请求发送的内容进行监视，从来知道是否符合服务器的接口数据要求。

在不使用第三方工具比如Fiddler等的情况下，我们可以为接口修饰一个自定义过滤器，在过滤器里实现访打印求消息内容的能力：

定义过滤器：
```c#
public class RequestPrinterAttribute : ApiActionFilterAttribute
{
    public override async Task OnBeginRequestAsync(ApiActionContext context)
    {
        // request为请求消息
        var request = await context.RequestMessage.ToStringAsync();
        System.Diagnostics.Debug.WriteLine(request);
    }
}
```

接口关联过滤器(过滤器也可以添加到HttpClientConfig的GlobalFilters)：
```c#
[RequestPrinter]
[HttpHost("http://www.mywebapi.com/")]
public interface IMyWebApi : IHttpApi
{
    [HttpGet("webapi/user")]
    ITask<string> GetUserByAccountAsync(string account);
}
```

## 4. 接口的授权
接口的授权验证多种多样，常见的比如有：

### 4.1 存在登录接口，客户身份信息保存在Cookie
对于这种情况，WebApiClient不需要作授权特殊处理，默认的，WebApiClient内部已自动接管和维护Cookie，只需要把登录接口设计为一个普通接口，并做为第一个请求的接口就行了。

```c#
public class LoginAccount
{
    public string Account { get; set; }
    public string Password { get; set; }
}

...

[HttpHost("http://www.mywebapi.com/")]
public interface IMyWebApi : IHttpApi
{
    [HttpPost("webapi/login")]
    ITask<bool> LoginAsync(LoginAccount loginAccount);

    [HttpPost("webapi/edit")]
    ITask<bool> EditAsync(string newPassword);
}

...

await myWebApi.LoginAsync(new new LoginAccount{Account="Account"});
await myWebApi.EditAsync("123456");

```

### 4.2 使用Basic Auth验证客户端身份
某些服务端，要求客户端提供账号和密码，以Basic Auth方式，将身份信息放在每个请求的请求头Authorization里面，WebApiClient提供BasicAuth和BasicAuthAttribute两个类型支持Basic Auth。BasicAuth类型可以做为接口方法参数，而BasicAuthAttribute可以直接修饰于接口方法或接口上。

```c#
[HttpHost("http://www.mywebapi.com/")]
public interface IMyWebApi : IHttpApi
{
    [HttpPost("webapi/edit")]
    ITask<bool> Edit1Async(BasicAuth basicAuth, string newPassword);

    [HttpPost("webapi/edit")]
    [BasicAuth("account", "password")]
    ITask<bool> Edit2Async(string newPassword);
}
```

### 4.3 OAuth2.0授权认证
WebApiClient.AuthTokens命名空间下，提供OAuth2.0的相关类型，继承AuthTokenFilter过滤器，可以非常方式实现Token的自动管理。相关代码样例，可以参考《WebApiClient进阶》的`3.4 自定义OAuth2全局过滤器`章节

