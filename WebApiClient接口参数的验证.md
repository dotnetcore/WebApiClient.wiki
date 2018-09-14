## 1.ValidationAttribute介绍

在`asp.net mvc`服务端编程中，我们在创建模型的时候，使用System.ComponentModel.DataAnnotations相关的ValidationAttribute类，配合mvc框架，可以做前端和后端双向输入验证的效果。

```
public class UserInfo
{
    [Required]
    [StringLength(10, MinimumLength = 1)]
    public string Account { get; set; }

    [Required]
    [StringLength(10, MinimumLength = 6)]
    public string Password { get; set; }
}
```

以上的Required就是验证特性，`asp.net mvc`在模型绑定的时候，会进行验证一遍，验证结果放在控制器的ModelState属性里面。当然ValidationAttribute并不是`asp.net mvc`特有的，而是基础库自带的，也就是说任何框架下都是可以使用的。

## 2. WebApiClient的接口参数验证

.Net里面的Validator静态类提ValidateObject相关的方法，用于验证实例和实例的属性相关的ValidationAttribute特性，WebApiClient内部使用了Validator类来完成接口方法的参数值和参数类各属性的验证。

### 2.1 参数值的验证

例如GetByIdAsync方法有个id的参数，服务器要求必填且最大长度为10的字符串，我们可以使用Required, StringLength(10)特性修饰id这个参数，在接口调用时，WebApiClient会对id值进行验证，如果不通过则抛出ValidationException的异常。

```
[HttpGet("webapi/user/GetById/{id}")]
ITask<HttpResponseMessage> GetByIdAsync(
    [Required, StringLength(10)] string id);
```

### 2.2 参数类型的属性值验证

相要验证参数类型的属性值，只要在属性里声明了相关的DataAnnotations，WebApiClient就自动进行属性的输入验证：

```
public class UserInfo
{
    [Required]
    [StringLength(10, MinimumLength = 1)]
    public string Account { get; set; }

    [Required]
    [StringLength(10, MinimumLength = 6)]
    public string Password { get; set; }
}

[HttpPut("webapi/user/UpdateWithJson")]
ITask<UserInfo> UpdateWithJsonAsync(
    [JsonContent] UserInfo user);
```

当user参数不为null的情况，就会验证它的Account和Password两个属性。

### 2.3 两者同时验证

对于2.2的例子，如果我们希望user参数值也不能为null，可以如下声明方法：

```
[HttpPut("webapi/user/UpdateWithJson")]
ITask<UserInfo> UpdateWithJsonAsync(
    [Required, JsonContent] UserInfo user);
```

## 2.4. 禁用参数的属性验证

如果你的模型的属性已声明验证特性，但不希望WebApiClient进行属性值验证，可以在创建接口实例的时候，在配置项里禁用属性验证：

```
var config = new HttpApiConfig
{
    UseParameterPropertyValidate = false
};
var client = HttpApiClient.Create<IUserApi>(config);
```
