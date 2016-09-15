##Authorization_code:授权码模式
* 是功能最完整、流程最严密的授权模式。它的特点就是通过客户端的后台服务器，与"服务提供商"的认证服务器进行互动 

1.主要导向授权服务器,声明重定向地址 获取授权码  

http://host:port/uaano/oauth/authorize?   response_type=code&client_id=acme&state=97536&redirect_uri=http://www.***.com&scope=webshop

2.用获取到的授权码申请token

curl acme:acmesecret@host:port/uaano/oauth/token -d "grant_type=authorization_code&client_id=acme&redirect_uri=http://www.***.com&code=d1SU1V"

##Implicit Grant 简化模式

* 不通过第三方应用程序的服务器，直接在浏览器中向认证服务器申请令牌，跳过了"授权码"这个步骤，因此得名。所有步骤在浏览器中完成，令牌对访问者是可见的，且客户端不需要认证


1.获取到的token会直接回写到地址栏中

http://host:port/uaano/oauth/authorize?response_type=token&client_id=acme&state=97536&redirect_uri=http://www.***.com&scope=webshop

##Resource Owner Password Credentials Grant 密码模式

*用户向客户端提供自己的用户名和密码。客户端使用这些信息，向"服务商提供商"索要授权。在这种模式中，用户必须把自己的密码给客户端，但是客户端不得储存密码。这通常用在用户对客户端高度信任的情况下，比如客户端是操作系统的一部分，或者由一个著名公司出品。而认证服务器只有在其他授权模式无法执行的情况下，才能考虑使用这种模式

1.资源信息和用户名密码获取授权密钥

curl acme:acmesecret@host:port/uaano/oauth/token -d "grant_type=password&client_id=acme&scope=webshop&username=tony&password=iamtony"

##Client Credentials Grant 客户端模式

*指客户端以自己的名义，而不是以用户的名义，向"服务提供商"进行认证。严格地说，客户端模式并不属于OAuth框架所要解决的问题。在这种模式中，用户直接向客户端注册，客户端以自己的名义要求"服务提供商"提供服务，其实不存在授权问题。

1.curl -s acme:acmesecret@host:port/uaano/oauth/token -d "grant_type=client_credentials&scope=webshop"