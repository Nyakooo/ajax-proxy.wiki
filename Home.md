# Ajax proxy

> Chrome、Edge、Firefox

- [x] 响应劫持
- [x] 重定向
- [x] 中/英支持
- [x] JSON 编辑器
- [x] 标签、筛选
- [x] 数据备份/恢复
- [x] 快捷键
- [x] 命中率统计

### 前言

最开始是为了解决开发当中，前后端调试出现数据被篡改或出现异常的情况，从而导致开发进度阻塞
也去使用过类似 Mock.js 的方式去本地处理，但硬编码对于开发者来说并不友好。
**AjaxProxy**虽说可以修改响应数据，但也是要在接口存在的情况下。前置条件相对比较局限.
基于此我正在着手开发一套新的工具: **MockServer** ,也就延伸出相对应的`请求重定向`的功能。
重定向功能更新在**1.8**版本里。新增域名匹配规则，重定向到指定位置。增加请求头设置功能。

简单阐述一下 **MockServer** 终端工具:
主要功能:

1. `Design` 设计接口及 mock 数据能力
2. 可编译`Swagger`文件，自动生成对应 Mock 接口的服务器

### 地址

- [Chrome 版](https://chrome.google.com/webstore/detail/ajaxproxy/jbikjaejnjfbloojafllmdiknfndgljo)
- [Chromium 内核 Edge 版](https://microsoftedge.microsoft.com/addons/detail/ajaxproxy/iladajdkobpmadjfpeginhngnneaoefi?hl=zh-CN)
- [Firefox 版](https://addons.mozilla.org/zh-CN/firefox/addon/ajaxproxy/?utm_source=addons.mozilla.org&utm_medium=referral&utm_content=search)

### 使用示例

> 视频使用示例

[Youtube](https://youtu.be/ckxhh98Yi-g)

[BiliBili](https://www.bilibili.com/video/BV1rf4y1p749/)

### 效果展示

##### 主面板

![interceptor](images/intercept.png)

![interceptor-1](images/interceptor-1.png)

##### 可视化编辑响应数据

![jsonEditor](images/jsonEditor.png)

##### 请求重定向

![redirectEdit](images/redirectEdit.png)

##### 实际测试拦截

![examples1](images/antd-ajaxproxy.png)

![examples1](images/zhihu-ajaxproxy.png)

## 常见问题

1. 数据拦截不起作用

   方法 1: 可以通过切换 `interceptor` 和 `redirector` 来刷新 Ajax 引用问题
   ![issues_checked](images/issues_checked.png)

   方法 2: 可以在开发者工具的`网络（network）`里面，通过 ☑️ 禁用缓存
   ![issues_disabled_cache](images/issues_disabled_cache.png)

### 快捷键

| Commands    |          |
| ----------- | -------- |
| Shift+Alt+Q | 打开面板 |
| Shift+Alt+C | 关闭面板 |
| Shift+Alt+W | 全屏     |
| Shift+Alt+S | 调整尺寸 |

### 更新说明

- v1.9.x
  - Rename to Ajax Proxy
  - 优化部分丢帧问题
  - 修复已知 bug
- v1.8
  - 增加复制功能
  - 增加请求重定向
- v1.7
  - 修复命中率同步问题
  - 优化通知细节
  - 文件体积缩减 34.4%
- v1.6
  - 快捷键操作
- v1.5
  - 命中率上限通知
  - badge
- v1.4
  - 命中率展示
- v1.2
  - JSON 编辑器
