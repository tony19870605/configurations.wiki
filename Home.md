#oauth2 授权使用方式

##Authorization_code:授权码模式
* 是功能最完整、流程最严密的授权模式。它的特点就是通过客户端的后台服务器，与"服务提供商"的认证服务器进行互动 

1.主要导向授权服务器,声明重定向地址 获取授权码  

http://host:port/uaano/oauth/authorize?   response_type=code&client_id=acme&state=97536&redirect_uri=http://www.baidu.com&scope=webshop

2.用获取到的授权码申请token

curl acme:acmesecret@host:port/uaano/oauth/token -d "grant_type=authorization_code&client_id=acme&redirect_uri=http://www.baidu.com&code=d1SU1V"

##Implicit Grant 简化模式

* 不通过第三方应用程序的服务器，直接在浏览器中向认证服务器申请令牌，跳过了"授权码"这个步骤，因此得名。所有步骤在浏览器中完成，令牌对访问者是可见的，且客户端不需要认证