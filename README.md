# 美团外卖柜 · 骑手端专属取件码原型

根据界面设计实现的骑手存件浏览器交互原型，使用 HTML、CSS 和原生 JavaScript，无需安装依赖。

## 运行

直接打开 `dist/index.html`，或在项目目录运行：

```sh
python3 -m http.server 3000 --directory dist
```

访问 http://localhost:3000 。

## 交互流程

开大柜／开小柜 → 输入任意6位数字模拟支付 → 32号柜门打开、生成取件码9256 → 复制取件信息 → 完成 → 存件记录 → 查看、复制历史取件码。

后续存件生成不同的四位取件码，记录保存在当前浏览器的 localStorage 中。复制内容包含取件地址、柜门号码和取件号码；复制失败时提供手动复制面板。

## 功能

- 模拟支付数字键盘，支持删除及实体键盘输入。
- 专属取件码生成，避免与现有历史记录重复。
- 完成页复制取件信息，可粘贴发给用户。
- 历史记录查询、重复复制及浏览器内持久保存。
- 弹层、转场、复制反馈动效，兼容减少动态效果设置。

## 文件

`dist/index.html` 包含完整界面、矢量图标、样式与交互逻辑。

## 演示链接

https://waimai-rider-pickup-code.liuruoyi1222.chatgpt.site/

## 说明

课程交互原型，与美团官方服务无关联。支付和开柜均为模拟操作，不会扣款或控制真实柜体，也不会自动向顾客发送消息。请复制信息后自行粘贴发送。

## 用户端方案二：专属取件码

用户端方案二已放在 `docs/exclusive-code-v2/`，与骑手端独立。

流程：收到骑手消息 → 查看取件码9256 → 输入9256 → 64号柜门已开。

在线访问：https://liuruoyi1222-lgtm.github.io/-/exclusive-code-v2/

本地运行：

```sh
python3 -m http.server 3000 --directory docs
```

访问 http://localhost:3000/exclusive-code-v2/ 。

## 用户端方案一：手机尾号查询与骑手存件信息

用户端方案一源码与素材位于 `docs/phone-tail-v1/`。

流程：首页取件 → 模拟扫码 → 选择订单 → 输入3238 → 未查询到订单 → 查看骑手存件信息 → 重新输入3237 → B柜12号柜门已开。

在线访问：https://liuruoyi1222-lgtm.github.io/-/phone-tail-v1/

本地运行 `python3 -m http.server 3000 --directory docs` 后访问 http://localhost:3000/phone-tail-v1/ 。
