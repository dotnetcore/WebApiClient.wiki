## 1. IHttpHanlder接口
WebApiClient将HttpClientHandler或SocketsHttpHandler实例包装为IHttpHanlder对象，提供统一的接口操作方式，对于这两个类型Handler，包装后IHttpHanlder的InnerHandler为被包装的对象的本身，即HttpClientHandler或SocketsHttpHandler；IHttpHanlder也可能包装了HttpClientHandler或SocketsHttpHandler的delegating包装对象，时些delegating对象会被拆解，直到得到内部的HttpClientHandler或SocketsHttpHandler，IHttpHanlder的InnerHandler为delegating handler。也就是说，不管是哪种类型的HttpMessageHandler，都可以被IHttpHanlder包装，提供的统一的设置属性，InnerHandler属性为原始传入的HttpMessageHandler。

## 2 IHttpClient接口
WebApiClient将System.Net.Http.HttpClient和IHttpHanlder包装为IHttpClient对象，默认的实现类为WebApiClient.Defaults.HttpClient。
如果是外部的HttpMessageHandler实例，可以使用如下方式关联：
```c#
var config = new HttpApiConfig(handler);
// config.HttpClient.Handler.UseCookies = true; 这里可以设置外部Handler的属性
var client = HttpApiClient.Create<IMyWebApi>(config);
```

## 3. 扩展JsonFormatter
HttpApiConfig的JsonFormatter属性，默认为WebApiClient.Defaults.JsonFormatter。你可以派生WebApiClient.Defaults.JsonFormatter，重写CreateSerializerSettings方法，修改返回的JsonSerializerSettings；也可以自己实现IJsonFormatter接口，需要注意的是，需要考虑兼容DataAnnotations里面的几个特性，最后，实例化自定义的IJsonFormatter实现类，赋值到HttpApiConfig：
```c#
var config = new HttpApiConfig
{
    JsonFormatter = new MyJsonFormatter()
};
var client = HttpApiClient.Create<IMyWebApi>(config);
``` 

## 4. 扩展KeyValueFormatter
HttpApiConfig的KeyValueFormatter属性，默认为WebApiClient.Defaults.KeyValueFormatter。KeyValueFormatter是由Json.net扩展实现，Json.net能序列化为Json的对象，都可以被KeyValueFormatter序列化为KeyValuePair<string,string>集合。有关KeyValueFormatter的相关扩展，实际上为Json.net的扩展，最常见的比如自定义JsonConverter。 

## 5. 扩展WebApiClient.Defaults.ApiInterceptor
ApiInterceptor是默认实现的IApiInterceptor，用于拦截http接口的调用，通过实现IApiInterceptor接口或派生WebApiClient.Defaults.ApiInterceptor，可以加入自己的拦截逻辑：
```c#
class MyApiInterceptor : WebApiClient.Defaults.ApiInterceptor
{
    public MyApiInterceptor(HttpApiConfig config)
        : base(config)
    {
    }

    public override object Intercept(object target, MethodInfo method, object[] parameters)
    {
        Console.WriteLine($"正在请求方法{method.Name}");
        return base.Intercept(target, method, parameters);
    }

    protected override ApiActionDescriptor GetApiActionDescriptor(MethodInfo method, object[] parameters)
    {
        return base.GetApiActionDescriptor(method, parameters);
    }
}

var config = new HttpApiConfig();
var apiInerceptor = new MyApiInterceptor(config);
var client = HttpApiClient.Create(typeof(IMyWebApi), apiInerceptor) as IMyWebApi;
```

## 6. 自定义业务异常、异常抛出和异常捕获处理
WebApiClient是不带业务性质的http客户端库，对于实际项目应用中，你可能会将服务器的一些响应情况，归类为对应的业务异常，常见的有种方式：
* 使用Http状态码来标记业务异常
* 统一返回200状态，在回复内容使用自定义业务状态码

不管是哪一种，客户端都需要根据不同的状态码执行一些业务规则逻辑，在WebApiClient使用中，可以将那些业务上任务异常的状态码转换为对应的自定义Exception，并抛出这些自定义Exception，将状态码转换为自定义的Exception，可以使用两种方式实现：
* 继承ApiActionFilterAttribute创建一个Filter，重写OnEndRequestAsync方法，根据Http状态码或业务状态码创建自定义业务Exception并抛出，然后将Filter应用到全局过滤器或修饰在接口或修饰在接口的方法上。
* 继承AutoReturnAttribute或ApiReturnAttribute，重写GetTaskResult方法，根据Http状态码或业务状态码创建自定义业务Exception并抛出，然后修饰在接口或修饰在接口的方法上。

使用ITask<>的Retry扩展方法捕获自定义业务Exception并实现重试机制，使用ITask<>的Handle()扩展方法捕获自定义业务Exception实现返回指定值。
