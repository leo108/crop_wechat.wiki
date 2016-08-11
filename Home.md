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

## 接口列表
* 回调模式
* 身份验证/授权
* 通讯录-用户管理
* 通讯录-部门管理
* 通讯录-标签管理
* 企业号应用管理
* 自定义菜单
* 永久素材管理
* 临时素材管理
* 主动下发消息
* 会话服务
* 客服服务