## 初始化
```php
use CorpWeChat\Models\Config;
use CorpWeChat\CorpWeChat;

//设置企业号信息
$config = new Config('corpId', 'corpSecret');
//设置接口请求重试次数,默认为1
$config->setRetryCount(3);
//设置access token缓存key前缀
$config->setAccessTokenCacheKeyPrefix('corp_wechat_access_token');
//设置guzzle的选项,参考 http://docs.guzzlephp.org/en/latest/request-options.html
$config->setHttpConfig(['proxy' => 'tcp://localhost:8125']);
//添加一个企业号应用
$config->addAgent('test', 1, 'token', 'aesKey');
//创建接口操作对象
$wx = new CorpWeChat($config);
```
`CorpWeChat`类的构造函数支持3个参数，第一个参数是`Config`对象，必须传入；第二个参数是psr-6的`CacheItemPoolInterface`对象，作用是缓存access token，如果不传此参数，则每次不同的页面请求都会重新申请access token；第3个参数是psr-3的`LoggerInterface`对象，用来记录一些调试信息和报错信息，不传则不会记录。

## 接口列表
* [回调模式](/leo108/crop_wechat/wiki/%E5%9B%9E%E8%B0%83%E6%A8%A1%E5%BC%8F)
* [身份验证/授权](/leo108/crop_wechat/wiki/%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81&%E6%8E%88%E6%9D%83)
* [通讯录-用户管理](/leo108/crop_wechat/wiki/%E9%80%9A%E8%AE%AF%E5%BD%95%E3%80%8B%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86)
* 通讯录-部门管理
* 通讯录-标签管理
* 企业号应用管理
* 自定义菜单
* 永久素材管理
* 临时素材管理
* 主动下发消息
* 会话服务
* 客服服务