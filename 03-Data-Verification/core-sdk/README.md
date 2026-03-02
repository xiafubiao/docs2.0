# Core SDK 集成指南

> Core SDK 用于在**后端服务器**集成数据验证功能，通过网页端点响应验证数据。

## 🎯 适用场景

- ✅ 后端服务器需要验证用户数据
- ✅ 需要重复验证无需额外调用
- ✅ 企业级应用集成

**注意**：如果是前端 dApp 集成，请参考 [zkTLS SDK 指南](../zk-tls-sdk/README.md)

---

## 🚀 快速开始

### 步骤 1：创建项目

在 [Primus 开发者中心](https://dev.primuslabs.xyz) 创建项目，获取：
- `appID`
- `appSecret`

### 步骤 2：安装 SDK

```bash
npm install @padolabs/core-sdk
```

### 步骤 3：配置 SDK

```javascript
const CoreSDK = require('@padolabs/core-sdk');

const sdk = new CoreSDK({
  appId: 'your-app-id',
  appSecret: 'your-app-secret',
  algorithmType: 'proxy'  // 或 'mpc'
});
```

### 步骤 4：配置验证参数

```javascript
const config = {
  // 请求参数
  requestParams: {
    url: 'https://api.example.com/data',
    method: 'GET',
    headers: {
      'Authorization': 'Bearer token'
    }
  },
  // 响应数据路径
  responsePaths: {
    balance: '$.data.balance',
    userId: '$.data.user.id'
  }
};
```

### 步骤 5：执行验证

```javascript
try {
  const result = await sdk.verify(config);
  
  if (result.valid) {
    console.log('验证通过！');
    console.log('验证数据:', result.data);
    
    // 执行后续业务逻辑
    // 如：提交链上证明、更新用户状态等
  } else {
    console.log('验证失败');
  }
} catch (error) {
  console.error('验证出错:', error);
}
```

---

## 📋 核心概念

### 两种验证模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| **Proxy TLS** | 验证者作为代理转发 TLS 流量 | 高性能需求 |
| **MPC TLS** | 多方协作执行验证协议 | 高安全需求 |

通过 `algorithmType` 参数选择：
```javascript
algorithmType: 'proxy'  // 或 'mpc'
```

### 授权令牌

Core SDK 需要授权令牌才能请求私有数据：
- 在开发者中心创建项目时自动生成
- 妥善保管 `appSecret`，不要泄露
- 配置在后端服务器中使用

---

## 🔄 工作流程

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│ 1. 创建项目  │───▶│ 2. 配置参数   │───▶│ 3. 执行协议  │
│ 获取凭证     │    │ 设置验证项    │    │ 调用 SDK    │
└─────────────┘    └──────────────┘    └─────────────┘
                                          │
                                          ▼
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│ 6. 业务处理  │◀───│ 5. 验证签名   │◀───│ 4. 获取结果  │
│ 提交链上等   │    │ 确认可信     │    │ 验证数据     │
└─────────────┘    └──────────────┘    └─────────────┘
```

### 详细说明

1. **创建项目**
   - 访问 [开发者中心](https://dev.primuslabs.xyz)
   - 创建新项目
   - 获取 `appID` 和 `appSecret`

2. **配置验证参数**
   - 设置请求参数（URL、方法、头信息）
   - 配置响应数据路径（JSONPath 格式）
   - 参考 [简单示例](./simple-example.md)

3. **执行 zkTLS 协议**
   - 通过服务器调用 SDK
   - 启动数据验证流程

4. **获取验证结果**
   - SDK 返回验证结果
   - 包含验证数据和签名

5. **验证签名**
   - 验证 Primus 签名确保可信
   - 确认结果未被篡改

6. **执行业务逻辑**
   - 根据验证结果处理业务
   - 如：提交链上证明、更新用户状态

---

## 📖 详细文档

- [简单示例](./simple-example.md) - 完整代码示例
- [安装指南](./installation.md) - 详细安装步骤
- [开发者中心](../developer-hub.md) - 项目管理

---

## ⚠️ 注意事项

### 安全建议

- 🔒 `appSecret` 只保存在后端服务器
- 🔒 不要将 `appSecret` 暴露给前端
- 🔒 使用环境变量存储敏感信息

### 性能优化

- ⚡ 支持重复验证无需额外调用
- ⚡ 合理配置缓存策略
- ⚡ 批量处理验证请求

---

## 📞 获取帮助

遇到问题？加入我们的 [Discord 社区](https://discord.gg/AYGSqCkZTz) 获取技术支持！
