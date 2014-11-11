Change Log
========
#v1.2.1
>1.简化部分高级接口API，使用更加方便，不易出错<br>
>2.优化token刷新机制，避免重复刷新<br>
>3.补充API注释，方便阅读理解

#v1.2.0
>1.支持微信公众平台高级接口开发，提供一套使用极简的API<br>
>2.框架内部实现token过期自动刷新机制，开发者不再需要关心token时效问题，更专注的开发微信业务<br>


#v1.1.3
>1.修复ServletSupport类handle方法强制实现的问题<br>
>2.优化代码逻辑<br>
>3.完善注释，方便阅读理解<br>


#v1.1.2
>1.紧急修复handles机制错误<br>
>2.优化代码逻辑<br>


#v1.1.1
>1.修复v1.1的BUG，优化性能<br>
>2.完善注释，更加方便阅读理解<br>
>3.不再仅支持spring4.x版本，完美兼容spring3.x<br>


#v1.1
>1.去掉slf4j包的依赖，后期考虑加入自定义的一套Log模板
>2.提供基于servlet架构的微信开发模板，API与springmvc模板完全一致，架构差别无感知<br>
>3.本框架暂时只会自带基于最主流的springmvc以及servlet架构的开发模板，其余架构可以通过继承WeixinSupport类来自己扩展，API也几乎一致，可以参考WeixinServletSupport类的实现<br>
>4.提供一套更细化的消息处理机制，使用者可以通过实现MessageHandle以及EventHandle接口，细化处理一些具体业务上的消息，降低代码耦合<br>


#v1.0
>1.提供基于springmvc架构的微信开发模板,处理文本、语音、图片、视频、图文消息以及关注、取消关注事件<br>


