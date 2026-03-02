# zkTLS SDK 集成指南

> zkTLS SDK 用于在**前端 dApp** 集成数据验证功能，让用户验证自己的链外数据。

## 🎯 适用场景

- ✅ 前端应用（React、Vue、原生 JS 等）
- ✅ 需要用户验证个人数据
- ✅ dApp 与链外数据交互

**注意**：如果是后端服务器集成，请参考 [Core SDK 指南](../core-sdk/README.md)

---

## 🚀 快速开始

### 步骤 1：安装 SDK

```bash
npm install @padolabs/mpctls-js-sdk
```

### 步骤 2：初始化 SDK

```javascript
import MPCTLSJSSDK from "@padolabs/mpctls-js-sdk";

const sdk = new MPCTLSJSSDK();

// 初始化（需要 dApp 标识符）
await sdk.init("your-dapp-symbol");
```

### 步骤 3：开始验证

```javascript
const result = await sdk.startAttestation({
  chainID: 56,              // 链 ID（从支持列表选择）
  walletAddress: "0x...",   // 用户钱包地址
  attestationTypeID: "9",   // 验证类型 ID
  attestationParameters: ["100"]  // 验证参数
});
```

### 步骤 4：验证结果

```javascript
const isValid = sdk.verifyAttestation(result);
console.log('验证结果:', isValid);  // true 或 false
```

### 步骤 5：提交到区块链

```javascript
const txHash = await sdk.sendToChain(result, window.ethereum);
console.log('交易哈希:', txHash);
console.log('查看交易:', `https://bascan.io/attestation/${txHash}`);
```

---

## 📋 完整示例

```javascript
import MPCTLSJSSDK from "@padolabs/mpctls-js-sdk";

async function verifyUserData() {
  const sdk = new MPCTLSJSSDK();
  
  try {
    // 1. 初始化 SDK
    const version = await sdk.init("my-dapp");
    console.log('SDK 版本:', version);
    
    // 查看支持的链和验证类型
    console.log('支持的链:', sdk.supportedChainList);
    console.log('支持的验证类型:', sdk.supportedAttestationTypeList);
    
    // 2. 开始验证
    const result = await sdk.startAttestation({
      chainID: 56,
      walletAddress: "0x1234567890abcdef",
      attestationTypeID: "9",
      attestationParameters: ["100"]
    });
    
    // 3. 验证结果
    const isValid = sdk.verifyAttestation(result);
    console.log('验证有效:', isValid);
    
    // 4. 提交到区块链
    const txUrl = await sdk.sendToChain(result, window.ethereum);
    console.log('交易 URL:', txUrl);
    
    return { success: true, result, txUrl };
    
  } catch (error) {
    console.error('验证失败:', error.code, error.message);
    alert(`验证失败，错误码：${error.code}，信息：${error.message}`);
    return { success: false, error };
  }
}
```

---

## 📋 参数详解

### startAttestation 参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `chainID` | number | ✅ | 区块链 ID，从 `supportedChainList` 选择 |
| `walletAddress` | string | ✅ | 用户钱包地址 |
| `attestationTypeID` | string | ✅ | 验证类型 ID，从 `supportedAttestationTypeList` 选择 |
| `attestationParameters` | string[] | ✅ | 验证参数，根据验证类型填写 |

### 支持的链（示例）

```javascript
sdk.supportedChainList
// [
//   { chainID: 56, name: "BNB Chain" },
//   { chainID: 59144, name: "Linea Mainnet" },
//   { chainID: 11155111, name: "Sepolia Testnet" },
//   ...
// ]
```

### 支持的验证类型（示例）

```javascript
sdk.supportedAttestationTypeList
// [
//   { id: "9", name: "资产证明", requiredParams: ["金额"] },
//   { id: "10", name: "身份验证", requiredParams: ["用户名"] },
//   ...
// ]
```

---

## ⚠️ 注意事项

### 开发环境

- ✅ 本地调试可直接使用
- ✅ 无需注册域名
- ✅ 需要安装 Primus 浏览器扩展（版本 0.3.15+）

### 生产环境

- ⚠️ **必须注册 dApp 域名**以加入白名单
- ⚠️ 联系 Primus 团队获取生产支持
- ⚠️ 通过 [Discord 社区](https://discord.gg/AYGSqCkZTz) 联系

### 浏览器扩展

用户需要安装 Primus 浏览器扩展才能使用 MPC-TLS 模式：

- [下载扩展](https://dev.primuslabs.xyz)
- 最低版本：0.3.15
- 支持浏览器：Chrome、Edge、Firefox

---

## 🔧 错误处理

### 常见错误码

| 错误码 | 说明 | 解决方案 |
|--------|------|----------|
| `00001` | SDK 未初始化 | 先调用 `init()` 方法 |
| `00006` | 未检测到扩展 | 安装 Primus 扩展 0.3.15+ |
| `00007` | 钱包余额不足 | 确保钱包有足够 Gas 费 |
| `00008` | 链上提交失败 | 检查网络和钱包连接 |
| `00009` | dApp 未注册 | 联系 Primus 团队注册 |
| `10001-10004` | 网络问题 | 检查网络连接，重试 |

### 错误处理最佳实践

```javascript
try {
  const result = await sdk.startAttestation(params);
} catch (error) {
  if (error.code === '00006') {
    alert('请先安装 Primus 浏览器扩展');
    window.open('https://dev.primuslabs.xyz', '_blank');
  } else if (error.code === '00007') {
    alert('钱包余额不足，请充值后重试');
  } else {
    alert(`验证失败，错误码：${error.code}`);
  }
}
```

**完整错误码列表**: [错误码参考](../../06-Resources/error-codes.md)

---

## 📖 详细文档

- [安装指南](./installation.md) - 详细安装步骤
- [参数配置示例](./example.md) - 详细参数说明
- [错误码参考](../../06-Resources/error-codes.md) - 完整错误码列表

---

## 📞 获取帮助

遇到问题？加入我们的 [Discord 社区](https://discord.gg/AYGSqCkZTz) 获取技术支持！
