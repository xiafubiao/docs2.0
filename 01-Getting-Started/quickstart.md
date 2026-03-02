# 快速开始指南

> 5 分钟了解如何使用 Primus 进行数据验证

## 🚀 选择你的集成方式

根据你的应用场景，选择适合的集成方式：

### 场景 1：前端 dApp 集成（推荐新手）

如果你正在开发前端应用（React、Vue 等），需要让用户验证链外数据：

```bash
# 1. 安装 SDK
npm install @padolabs/mpctls-js-sdk
```

```javascript
// 2. 初始化 SDK
import MPCTLSJSSDK from "@padolabs/mpctls-js-sdk";

const sdk = new MPCTLSJSSDK();
await sdk.init("your-dapp-symbol");

// 3. 开始验证
const result = await sdk.startAttestation({
  chainID: 56,              // 选择支持的链
  walletAddress: "0x...",   // 用户钱包地址
  attestationTypeID: "9",   // 选择验证类型
  attestationParameters: ["100"]  // 验证参数
});

// 4. 验证结果
const isValid = sdk.verifyAttestation(result);

// 5. 提交到区块链
const txHash = await sdk.sendToChain(result, window.ethereum);
console.log(`交易：https://bascan.io/attestation/${txHash}`);
```

**完整示例**: [zkTLS SDK 集成指南](../03-Data-Verification/zk-tls-sdk/README.md)

---

### 场景 2：后端服务器集成

如果你需要在后端服务器验证数据（如验证用户网页访问记录）：

```bash
# 1. 安装 Core SDK
npm install @padolabs/core-sdk
```

```javascript
// 2. 在开发者中心创建项目，获取 appID 和 appSecret
// https://dev.primuslabs.xyz

// 3. 配置验证参数
const config = {
  appId: "your-app-id",
  appSecret: "your-app-secret",
  algorithmType: "proxy",  // 或 "mpc"
  requestParams: { /* 请求参数 */ },
  responsePaths: { /* 响应数据路径 */ }
};

// 4. 执行验证
const verificationResult = await coreSDK.verify(config);

// 5. 根据结果执行后续业务逻辑
if (verificationResult.valid) {
  // 提交链上证明或其他操作
}
```

**完整示例**: [Core SDK 集成指南](../03-Data-Verification/core-sdk/README.md)

---

## 📋 前置条件

在开始之前，确保你已准备好：

- [ ] Node.js 环境（v14+）
- [ ] 钱包（如 MetaMask）用于链上交互
- [ ] [Primus 浏览器扩展](https://dev.primuslabs.xyz)（用于 MPC-TLS 模式）
- [ ] 在 [开发者中心](https://dev.primuslabs.xyz) 创建项目

## 🎯 验证流程概览

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌─────────────┐
│   1. 初始化  │───▶│  2. 配置参数  │───▶│  3. 执行验证  │───▶│  4. 获取结果 │
│  获取 SDK   │    │  设置验证项   │    │  运行 zkTLS  │    │  验证签名   │
└─────────────┘    └──────────────┘    └─────────────┘    └─────────────┘
                                                          │
                                                          ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  6. 完成业务  │◀───│  5. 提交链上  │◀───│  确认有效   │
│  逻辑处理    │    │  生成证明    │    │  信任结果   │
└─────────────┘    └──────────────┘    └─────────────┘
```

## ⚠️ 注意事项

### 开发环境
- 本地调试可直接按照上述步骤操作
- 无需注册域名即可测试

### 生产环境
- ⚠️ **需要注册你的 dApp 域名**以加入白名单
- 联系 Primus 团队获取生产支持

### 常见问题

| 问题 | 解决方案 |
|------|----------|
| SDK 初始化失败 | 检查是否正确安装扩展（版本 0.3.15+） |
| 验证超时 | 检查网络连接，重试验证流程 |
| 链上提交失败 | 确保钱包有足够余额支付 Gas 费 |

**完整错误码列表**: [错误码参考](../06-Resources/error-codes.md)

## 📞 获取帮助

遇到问题？加入我们的 [Discord 社区](https://discord.gg/AYGSqCkZTz) 获取技术支持！

## 📖 下一步

- [Core SDK 详细指南](../03-Data-Verification/core-sdk/README.md)
- [zkTLS SDK 详细指南](../03-Data-Verification/zk-tls-sdk/README.md)
- [开发者中心使用](../03-Data-Verification/developer-hub.md)
