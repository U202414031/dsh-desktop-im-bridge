# dsh-desktop-im-bridge

IM 网关（QQ / 飞书 / 微信）——把手机端聊天桥接到本地 DeepSeek Agent，支持双向 AI 对话。

纯 Host 侧插件：注册 ImGateway 服务与 /desktop/im-gateway/* 路由，客户端面板由 dsh-desktop-external-robots 提供。

## 安装（git 依赖）

```bash
dsh plugin --profile desktop install git+https://github.com/U202414031/dsh-desktop-im-bridge.git
```

> 也可在发布到 npm 后使用 `dsh plugin --profile desktop install dsh-desktop-im-bridge@latest` 安装。

## 开发

```bash
yarn install
yarn build   # tsdown 产出 lib/
yarn typecheck
```

## 说明

- 面向 DeepSeek Harness Desktop（rc.7 开发，向上兼容 rc.8 运行时）。
- 与 DSH 生态一致：通过标准 Cordis bundle / 插槽机制组合，不修改宿主源码。

## License

MIT
