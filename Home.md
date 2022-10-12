<br>

<h1 align="center">Ajax Proxy</h1>

<br>

<h4 align="center">一款基于Chromium内核的浏览器插件 · 面向开发者的工具 · 用于Web端接口数据的修改</h4>

<p align="center">
  <a href="https://github.com/g0ngjie/ajax-proxy/blob/master/LICENSE">
    <img alt="GitHub" src="https://img.shields.io/github/license/g0ngjie/ajax-proxy"/>
  </a>
  <a href="https://chrome.google.com/webstore/detail/ajax-proxy/jbikjaejnjfbloojafllmdiknfndgljo" target="__blank">
    <img src="https://img.shields.io/chrome-web-store/v/jbikjaejnjfbloojafllmdiknfndgljo.svg?logo=Google%20Chrome&logoColor=white&color=red&style=flat-square" alt="chrome web store">
  </a>
  <a href="https://chrome.google.com/webstore/detail/ajax-proxy/jbikjaejnjfbloojafllmdiknfndgljo" target="__blank">
    <img src="https://img.shields.io/chrome-web-store/stars/jbikjaejnjfbloojafllmdiknfndgljo.svg?logo=Google%20Chrome&logoColor=white&color=red&style=flat-square" alt="chrome rating">
  </a>
  <!-- Temporary badges for edge -->
  <a href="https://microsoftedge.microsoft.com/addons/detail/ajax-proxy/iladajdkobpmadjfpeginhngnneaoefi" target="__blank">
    <img src="https://img.shields.io/badge/dynamic/json?label=edge%20add-on&style=flat-square&prefix=v&query=%24.version&url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Filadajdkobpmadjfpeginhngnneaoefi" alt="edge addons">
  </a>
  <a href="https://microsoftedge.microsoft.com/addons/detail/ajax-proxy/iladajdkobpmadjfpeginhngnneaoefi" target="__blank">
    <img src="https://img.shields.io/badge/dynamic/json?label=users&style=flat-square&query=%24.activeInstallCount&url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Filadajdkobpmadjfpeginhngnneaoefi" alt="edge users">
  </a>
</p>

## 适用场景

- 当需数据无法满足预期结果，需要 `Mock` 时
- 当我们在开发或者生产阶段需要验证一些 **异常场景** 或者 **临界值** 时
- 当开发阶段数据频繁变更，导致页面无法正常联调时
- 当某个接口 404 时
<!-- - 当 ... ... -->

## 安装

[Edge 版本](https://microsoftedge.microsoft.com/addons/detail/ajax-proxy/iladajdkobpmadjfpeginhngnneaoefi)

[Chrome 版本](https://chrome.google.com/webstore/detail/ajax-proxy/jbikjaejnjfbloojafllmdiknfndgljo)

## 效果展示

[Youtube](https://www.youtube.com/watch?v=F__7LXBqnvQ)

[BiliBili](https://www.bilibili.com/video/BV1KB4y1j7Gm)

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

   - 方法 1: 可以通过切换 `interceptor` 和 `redirector` 来刷新 Ajax 引用问题
     ![issues_checked](images/issues_checked.png)

   - 方法 2: 可以在开发者工具中的`网络（network）`里面，通过 ☑️ 禁用缓存
     ![issues_disabled_cache](images/issues_disabled_cache.png)

### 快捷键

| Commands    |          |
| ----------- | -------- |
| Shift+Alt+Q | 打开面板 |
| Shift+Alt+C | 关闭面板 |
| Shift+Alt+W | 全屏     |
| Shift+Alt+S | 调整尺寸 |

## 源码使用方式

1. 下载对应版本的 [Source code](https://github.com/g0ngjie/ajax-proxy/releases) 解压
2. 浏览器打开 `开发者模式`
3. 加载解压后的文件夹

## 测试用例

下载 [Interceptor.test.json](https://github.com/g0ngjie/ajax-proxy/blob/master/Interceptor.test.json)

分别使用在 [掘金](https://juejin.cn/) 首页、[百度翻译](https://fanyi.baidu.com/) 两个网站测试

1. 掘金: 直接在首页查看效果；
2. 百度翻译: 随便翻译点内容即可；
3. 也可以直接在[Swagger](https://petstore.swagger.io/)中测试

## License

Ajax Proxy is MIT licensed.

<!-- ### 更新说明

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
  - JSON 编辑器 -->
