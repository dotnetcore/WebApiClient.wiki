## 1. HttpApiConfig的使用
### 1.1 创建HttpApiConfig
```c#
var config = new HttpApiConfig
{
    // 请求的域名，会覆盖[HttpHost]特性
    HttpHost = new Uri("http://www.webapiclient.com"),
};
var client = HttpApiClient.Create<IMyWebApi>(config);
```
### 1.2 HttpApiConfig.FormatOptions
当序列化一个多属性的模型时，FormatOptions可以约束DateTime类型的属性值转换为字符串的格式，也可以指定属性名是为CamelCase。

### 1.3 HttpApiConfig.HttpClient
首次获取HttpClient实例时，HttpClient的实例将被创建，HttpClient属性是一个IHttpClient接口，是对HttpClient对象的包装，它的Handler暴露出与HttpClient关联的HttpClientHandler对象。

### 1.4 HttpApiConfig.GlobalFilters
GlobalFilters用于添加全局过滤器，这些过滤器不需要使用硬编码修饰于接口，而是通过配置传输给接口的实例，适用于接口定义的项目和接口调用的项目分离开的项目结构。

### 1.5 HttpApiConfig的生命周期
* 在实例化HttpApiConfig之后，当不再使用时，应该显性地调用Dispose释放资源；
* 对于1.1的例子，如果myWebApi实现了IDisposable接口，调用myWebApi.Dispose()也会将HttpApiConfig的HttpClient属性也释放；
* 对于var myWebApi = HttpApiClient.Create<MyWebApi>()不传入config的，内部将自动创建一个config实例，与myWebApi关联，myWebApi.Dispose时，config实例也被释放，但外部是获取不到config实例的；

## 2.WebApiClient执行流程

* 1 创建接口实现类<br/>
当调用WebApiClient.Create时，内部使用Emit创建接口的实现类，该实现类为接口的每个方法实现为：获取方法信息和调用参数值传给拦截器(IApiInterceptor)处理，Emit实现的c#代码表示如下：
```c#
internal class IUserApi : HttpApiClient, Demo.IUserApi
{
    private readonly MethodInfo[] apiMethods;
    private readonly IApiInterceptor interceptor;

    public IUserApi(IApiInterceptor interceptor1, MethodInfo[] infoArray1) : base(interceptor1)
    {
        this.interceptor = interceptor1;
        this.apiMethods = infoArray1;
    }

    public Task<string> GetAboutAsync(string text1, string text2, UserInfo info1, string text3)
    {
        MethodInfo method = this.apiMethods[0];
        return (Task<string>)this.interceptor.Intercept(this, method, new object[] { text1, text2, info1, text3 });
    }

    public ITask<string> GetByAccountAsync(string text1)
    {
        MethodInfo method = this.apiMethods[2];
        return (ITask<string>)this.interceptor.Intercept(this, method, new object[] { text1 });
    } 
}
```
* 2 拦截器创建ITask任务<br/>
IApiInterceptor收到方法的调用时，根据方法信息和参数值创建Api描述对象ApiActionDescriptor，然后将和HttpApiConfig实例和ApiActionDescriptor包装成ITask任务对象并返回；

* 3 等待调用者执行请求<br/>
当调用者await ITask 或 await ITask.InvokeAsync()时，创建ApiActionContext并按照顺序执行ApiActionContext里描述的各种Attribute，这些Attribue影响着ApiActionContext的HttpRequestMessage等属性对象，然后使用HttpClient发送这个HttpRequestMessage对象，得到HttpResponseMessage，最后将HttpResponseMessage的Content转换为接口的返回值；

```c#
/// <summary>
/// 异步执行api
/// </summary>
/// <param name="context">上下文</param>
/// <returns></returns>
public async Task<object> ExecuteAsync(ApiActionContext context)
{
    var apiAction = context.ApiActionDescriptor;
    var globalFilters = context.HttpApiConfig.GlobalFilters;

    foreach (var actionAttribute in apiAction.Attributes)
    {
        await actionAttribute.BeforeRequestAsync(context);
    }

    foreach (var parameter in apiAction.Parameters)
    {
        foreach (var parameterAttribute in parameter.Attributes)
        {
            await parameterAttribute.BeforeRequestAsync(context, parameter);
        }
    }

    foreach (var filter in globalFilters)
    {
        await filter.OnBeginRequestAsync(context);
    }

    foreach (var filter in apiAction.Filters)
    {
        await filter.OnBeginRequestAsync(context);
    }

    await this.SendAsync(context);

    foreach (var filter in globalFilters)
    {
        await filter.OnEndRequestAsync(context);
    }

    foreach (var filter in apiAction.Filters)
    {
        await filter.OnEndRequestAsync(context);
    }

    return await apiAction.Return.Attribute.GetTaskResult(context);
}
```

## 3.使用自定义特性
WebApiClient内置很多特性，包含接口级、方法级、参数级的，他们分别是实现了IApiActionAttribute接口、IApiActionFilterAttribute接口、IApiParameterAttribute接口、IApiParameterable接口和IApiReturnAttribute接口的一个或多个接口。一般情况下内置的特性就足以够用，但实际项目中，你可能会遇到个别特殊的场景，需要自己实现一些特性或过滤器，主要用来操控请求上下文的RequestMessage对象，影响请求对象。

### 3.1 自定义IApiParameterAttribute例子
举个例子：比如，服务端要求使用x-www-form-urlencoded提交，由于接口设计不合理，目前要求是提交：fieldX= {X}的json文本&fieldY={Y}的json文本 这里{X}和{Y}都是一个多字段的Model，我们对应的接口是这样设计的：
```c#
[HttpHost("/upload")]
ITask<bool> UploadAsync(
      [FormField][AliasAs("fieldX")] string xJson,
      [FormField][AliasAs("fieldY")] string yJson);
```
显然，我们接口参数为string类型的范围太广，没有约束性，我们希望是这样子：
```c#
[HttpHost("/upload")]
ITask<bool> UploadAsync([FormFieldJson] X fieldX, [FormFieldJson] Y fieldY);
```

现在我们为这种特殊场景实现一个[FormFieldJson]的参数级特性，给每个参数修饰这个[FormFieldJson]后，参数就解释为其序列化为Json的文本，做为表单的一个字段内容：
```c#
[AttributeUsage(AttributeTargets.Parameter, AllowMultiple = false)]
class FormFieldJson: Attribute, IApiParameterAttribute
{
    public async Task BeforeRequestAsync(ApiActionContext context, ApiParameterDescriptor parameter)
    {
        var options = context.HttpApiConfig.FormatOptions;
        var json = context.HttpApiConfig.JsonFormatter.Serialize(parameter.Value, options);
        var fieldName = parameter.Name;
        await context.RequestMessage.AddFormFieldAsync(fieldName, json);
    }
}
```
### 3.2 自定义过滤器
举个例子：我们需要为每个请求的url额外的动态添加一个叫sign的参数，这个sign可能和配置文件等有关系，而且每次都需要计算：
```c#
class SignFilter : ApiActionFilterAttribute
{
    public override Task OnBeginRequestAsync(ApiActionContext context)
    {
        var sign = DateTime.Now.Ticks.ToString();
        context.RequestMessage.AddUrlQuery("sign", sign);
        return base.OnBeginRequestAsync(context);
    }
}

[SignFilter]
public interface IMyApi : IHttpApiClient
{
    ...
}
```
### 3.3 自定义全局过滤器
```c#
class GlobalFilter : IApiActionFilter
{
    public Task OnBeginRequestAsync(ApiActionContext context)
    {
        if (context.ApiActionDescriptor.Member.IsDefined(typeof(MyCustomAttribute), true))
        {
            // do something
        }
        return Task.CompletedTask;
    }

    public Task OnEndRequestAsync(ApiActionContext context)
    {
        return Task.CompletedTask;
    }
}

// 通过配置项将全局过滤器传给MyWebApi实例
var config = new HttpApiConfig();
config.GlobalFilters.Add(new GlobalFilter());
var client = HttpApiClient.Create<IMyWebApi>(config);
```

### 3.4 自定义OAuth2全局过滤器
可以继承OAuthTokenFilter这个抽象过滤过滤器，结合TokenClient实现符合自己的Token获取或自动刷新管理
```c#
/// <summary>
/// auth2 token全局过滤器
/// 用法：HttpApiConfig.GlobalFilters.Add( new TokenFilter("your client id","client secret") )
/// </summary>
class TokenFilter : OAuthTokenFilter
{
    private readonly ITokenClient tokenClient = TokenClient.Get("http://localhost:5000/connect/token");

    /// <summary>
    /// 获取client_id
    /// </summary>
    public string ClientId { get; private set; }

    /// <summary>
    /// 获取client_secret
    /// </summary>
    public string ClientSecret { get; private set; }

    /// <summary>
    /// OAuth授权的token过滤器
    /// </summary>
    /// <param name="client_id">客户端id</param>
    /// <param name="client_secret">客户端密码</param>
    public TokenFilter(string client_id, string client_secret)
    {
        this.ClientId = client_id;
        this.ClientSecret = client_secret;
    }

    protected override async Task<TokenResult> RequestTokenResultAsync()
    {
        return await this.tokenClient.RequestClientCredentialsAsync(this.ClientId, this.ClientSecret);
    }

    protected override async Task<TokenResult> RequestRefreshTokenAsync(string refresh_token)
    {
        return await this.tokenClient.RequestRefreshTokenAsync(this.ClientSecret, refresh_token);
    }
}

// 通过配置项将全局过滤器传给MyWebApi实例
var config = new HttpApiConfig();
config.GlobalFilters.Add(new TokenFilter ("client","secret"));
var client = HttpApiClient.Create<IMyWebApi>(config);
```

## 4. DataAnnotations
在一些场景中，你的模型与服务需要的数据模块可能不是全部吻合，DataAnnotations的功能可以非常方便实现两者的对接，目前DataAnnotations只支持Json序列化和KeyValue序列化，xml序列化不受任何变化。
```c#
public class UserInfo
{
    public string Account { get; set; }

    // 别名
    [AliasAs("a_password")]
    public string Password { get; set; }

    // 时间格式，优先级最高
    [DateTimeFormat("yyyy-MM-dd")]
    [IgnoreWhenNull] // 值为null则忽略序列化
    public DateTime? BirthDay { get; set; }
    
    // 忽略序列化
    [IgnoreSerialized]
    public string Email { get; set; } 
    
    // 时间格式
    [DateTimeFormat("yyyy-MM-dd HH:mm:ss")]
    public DateTime CreateTime { get; set; }
}
```

### 5. 了解ITask对象
### 5.1 await ITask
await ITask，实际是调用了ITask.GetAwaiter()方法，等于同于ITask.InvokeAsync().GetAwaiter()方法。所以await ITask等同于await ITask.InvokeAsync()

### 5.2 ITask的InvokeAsync方法
InvokeAsync()返回Task对象，实际是http请求的任务对象。一个ITask实例，可以多次调用InvokeAsync()方法，完成多次一模一样的请求。ITask的很多扩展，是对InvokeAsync方法调用的包装而得到。

### 5.3 ITask的Retry和Handle
Retry本质上是对ITask的InvokeAsync的包装，实际思想是当符合某种条件时，就多调用一次InvokeAsync方法，达到重试提交请求的目的。
Handle也是对ITask的InvokeAsync的包装，使用try catch对InvokeAsync方法封装为新的委托，当捕获到符合条件的异常类型时，就返回某种结果。
```c#
var result = await client.TestAsync()
    .Retry(3, i => TimeSpan.FromSeconds(i))
    .WhenCatch<Exception>()
    .HandleAsDefaultWhenException();
```
以上可以解读为，当遇到异常时，再重试请求，累计重试3次还是异常的话，处理为返回null值，期间总共最多请求了4次。

### 5.4 ITask的RX
在一些场景中，你可能不需要使用async/await异步编程方式，WebApiClient提供了Task对象转换为IObservable对象的扩展，使用方式如下：
```c#
var subscribe = client.TestAsync()
    .ToObservable()
    .Subscribe(r =>
    {
        Console.WriteLine(r);
    }, ex =>
    {
        Console.WriteLine(ex);
    });
```
