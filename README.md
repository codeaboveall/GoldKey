# GoldKey

![GoldKey](goldkey.png)

## 项目简介

GoldKey 是针对 BNB Chain 设计的原生认证与权限管理层。该项目为去中心化应用提供细粒度、可撤销、时间限定的授权机制,解决传统链上交互中权限管理粗糙、安全性不足的问题。

当前 BNB Chain 生态中的应用普遍依赖 ERC20 `approve` 或全权委托模式,这导致用户必须授予合约无限期、无限额的资产访问权限。一旦合约存在漏洞或恶意行为,用户资产面临全面风险。GoldKey 通过引入会话密钥、作用域权限和显式撤销机制,将权限控制的粒度从合约级别降低到操作级别,同时保持链上验证的可信性。

GoldKey 不是钱包,不是多签方案,也不是账户抽象实现。它是一个专注于授权语义的基础设施层,为开发者提供构建安全交互模式的原语。该项目假设用户已持有 BNB Chain 钱包,并在此基础上提供增强的权限管理能力。

## 设计目标

GoldKey 的设计遵循以下原则:

**最小信任假设**: 权限验证逻辑完全在链上执行,不依赖中心化服务或可信第三方。会话密钥和权限记录存储于智能合约,任何人可审计。

**显式权限边界**: 每个授权必须明确指定可调用的合约地址、函数选择器、参数约束和有效期。不存在隐式授权或模糊权限。

**可撤销性**: 用户可在任意时刻单方面撤销已发出的授权,无需对方同意。撤销操作立即生效,不存在延迟窗口。

**时间限定**: 所有授权必须设置过期时间。系统不允许无限期授权。过期后权限自动失效,无需显式撤销。

**防重放攻击**: 每个授权请求包含随机数和链 ID,防止跨链重放和重复使用。签名验证确保授权来自合法持有者。

**可组合性**: GoldKey 合约遵循标准接口,可被其他协议、市场、游戏和工具无缝集成。授权状态可被任意合约查询。

**Gas 效率**: 权限验证使用优化的存储布局和查询路径,确保链上检查不会显著增加交易成本。

**开发者友好**: 提供 SDK 和标准化集成模式,降低 dApp 开发者的接入成本。客户端库封装签名生成和权限管理逻辑。

## 核心概念

### 钱包认证

GoldKey 的认证基于 BNB Chain 钱包的签名能力。用户通过签署包含授权内容的结构化消息来证明身份和意图。该消息遵循 EIP-712 标准,包含类型化数据和域分隔符,确保签名只能用于特定链和合约。

认证过程不涉及密码或生物识别,完全依赖密码学签名。用户的私钥永远不离开本地钱包,GoldKey 合约仅验证签名的有效性。

### 会话密钥

会话密钥是临时生成的密钥对,由用户钱包授权,可在限定范围内代表用户执行操作。用户首先生成会话密钥对,然后使用主钱包签署授权消息,将会话公钥、权限范围和有效期记录到 GoldKey 合约。

会话密钥允许应用在用户不在线或未主动签署的情况下执行预先授权的操作。例如,游戏可使用会话密钥自动完成物品交易,交易所可批量处理订单,而无需每次都弹出钱包确认。

会话密钥的私钥通常存储在应用的客户端或服务端,安全性低于主钱包。因此权限范围必须严格限定,且设置较短的有效期。

### 权限作用域

权限作用域定义会话密钥可执行的操作范围,包括:

**目标合约**: 白名单形式的合约地址列表。会话密钥只能调用列表中的合约。

**函数选择器**: 每个合约可进一步限定允许调用的函数。例如只允许调用 `transfer` 而禁止 `transferFrom`。

**参数约束**: 对函数参数施加条件。例如限制转账金额不超过 100 USDT,或接收地址必须在白名单内。

**调用次数**: 限制会话密钥的总调用次数或单个函数的调用次数。

**Gas 限额**: 限制单笔交易的 Gas 上限,防止会话密钥被滥用于高成本操作。

权限作用域在授权时指定,记录在链上,无法事后修改。如需调整权限,必须撤销旧授权并发起新授权。

### Permit 风格授权

GoldKey 借鉴 EIP-2612 的 Permit 模式,允许用户通过签名授权第三方操作,而无需发起链上交易。传统 `approve` 需要用户发送交易并支付 Gas,而 Permit 模式下用户仅签署消息,由接收方提交交易。

GoldKey 将此模式扩展到更复杂的授权场景。用户签署包含权限作用域的消息,接收方将签名提交到 GoldKey 合约进行验证和记录。这减少用户的交互步骤和 Gas 成本,同时保持授权的链上可验证性。

### 撤销机制

GoldKey 提供两种撤销方式:

**显式撤销**: 用户调用合约函数,指定要撤销的会话密钥或授权 ID。撤销立即生效,该密钥后续的所有操作将被拒绝。

**自动过期**: 每个授权必须设置过期时间戳。合约在验证权限时检查当前区块时间,超过过期时间的授权自动失效。

撤销状态记录在链上,任何人可查询某个会话密钥是否仍然有效。应用应定期检查权限状态,避免使用已失效的密钥。

## 架构概览

GoldKey 系统由以下组件构成:

```
┌─────────────────┐
│   用户钱包       │
│  (MetaMask等)   │
└────────┬────────┘
         │ 签名授权消息
         ▼
┌─────────────────────────────────────┐
│        GoldKey 智能合约              │
│  ┌─────────────────────────────┐   │
│  │  核心注册表                  │   │
│  │  - 授权记录存储              │   │
│  │  - 会话密钥映射              │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │  会话密钥管理器              │   │
│  │  - 密钥注册与撤销            │   │
│  │  - 过期检查                  │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │  权限验证器                  │   │
│  │  - 作用域检查                │   │
│  │  - 参数验证                  │   │
│  └─────────────────────────────┘   │
└───────────┬─────────────────────────┘
            │ 权限查询
            ▼
┌─────────────────────────────────────┐
│        目标合约                      │
│  (DEX, NFT, 游戏等)                 │
│  - 调用前检查权限                    │
│  - 执行授权操作                      │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│        客户端 SDK                    │
│  - 签名生成                          │
│  - 会话密钥管理                      │
│  - 权限状态查询                      │
└─────────────────────────────────────┘
```

链上部分包含三个核心合约,负责授权的记录、验证和管理。链下部分包括客户端 SDK,封装与合约交互的逻辑,为应用开发者提供简化接口。

目标合约在执行敏感操作前调用 GoldKey 合约查询权限,仅当验证通过时才继续执行。这种模式将权限检查与业务逻辑解耦,目标合约无需实现复杂的授权逻辑。

## 合约模块说明

### 核心注册表 (GoldKeyRegistry)

核心注册表是 GoldKey 系统的状态中心,存储所有授权记录和会话密钥映射。主要数据结构:

```solidity
struct Authorization {
    address owner;           // 授权发起者
    address sessionKey;      // 会话密钥地址
    uint256 expiresAt;       // 过期时间戳
    uint256 nonce;           // 防重放随机数
    bool revoked;            // 是否已撤销
    PermissionScope scope;   // 权限作用域
}

struct PermissionScope {
    address[] allowedContracts;
    bytes4[] allowedSelectors;
    ParamConstraint[] paramConstraints;
    uint256 maxCallCount;
    uint256 currentCallCount;
    uint256 maxGasPerCall;
}

mapping(bytes32 => Authorization) public authorizations;
mapping(address => mapping(address => bytes32[])) public ownerSessionKeys;
```

`authorizations` 映射使用授权 ID 作为键,授权 ID 由所有者地址、会话密钥地址和随机数哈希生成,确保唯一性。`ownerSessionKeys` 映射记录每个用户授予每个会话密钥的所有授权,用于批量查询和撤销。

合约提供以下核心函数:

```solidity
function registerAuthorization(
    address sessionKey,
    uint256 expiresAt,
    PermissionScope calldata scope,
    bytes calldata signature
) external returns (bytes32 authId);

function revokeAuthorization(bytes32 authId) external;

function isAuthorized(
    bytes32 authId,
    address target,
    bytes4 selector,
    bytes calldata data
) external view returns (bool);
```

`registerAuthorization` 验证签名并记录授权。签名必须由 `msg.sender` 生成,证明其同意授权会话密钥。函数返回授权 ID 供后续查询和撤销。

`revokeAuthorization` 将授权标记为已撤销。只有授权的所有者可调用此函数。撤销后 `isAuthorized` 立即返回 `false`。

`isAuthorized` 检查给定授权是否允许对目标合约的特定函数调用。该函数是 `view` 类型,可被任意合约无 Gas 调用。

### 会话密钥管理器 (SessionKeyManager)

会话密钥管理器负责会话密钥的生命周期管理,包括注册、查询、批量撤销和过期检查。

```solidity
function registerSessionKey(
    address sessionKey,
    uint256 expiresAt,
    PermissionScope calldata scope,
    uint256 nonce,
    bytes calldata signature
) external returns (bytes32 authId);

function batchRevokeSessionKeys(address sessionKey) external;

function getActiveAuthorizations(address owner, address sessionKey) 
    external view returns (bytes32[] memory);

function isSessionKeyValid(bytes32 authId) 
    external view returns (bool);
```

`registerSessionKey` 包装核心注册表的注册逻辑,额外执行过期时间的合理性检查。不允许设置超过 1 年的有效期,防止长期权限积累风险。

`batchRevokeSessionKeys` 撤销某个所有者授予特定会话密钥的所有授权。当用户怀疑会话密钥泄露时,可一次性清除所有相关权限。

`getActiveAuthorizations` 返回未撤销且未过期的授权列表。应用可使用此函数检查用户当前的授权状态,向用户展示哪些权限仍然有效。

`isSessionKeyValid` 综合检查授权是否撤销和是否过期。该函数在内部调用 `block.timestamp` 与 `expiresAt` 比较,确保过期授权不被使用。

### 权限验证器 (PermissionValidator)

权限验证器实现细粒度的权限检查逻辑,验证操作是否符合授权时指定的作用域约束。

```solidity
function validateCall(
    bytes32 authId,
    address target,
    bytes4 selector,
    bytes calldata data
) external returns (bool);

function validateParams(
    ParamConstraint[] calldata constraints,
    bytes calldata data
) internal pure returns (bool);

function incrementCallCount(bytes32 authId) external;
```

`validateCall` 是权限检查的入口函数。它首先验证目标合约是否在白名单内,然后检查函数选择器,最后调用 `validateParams` 验证参数约束。所有检查通过后返回 `true`。

`validateParams` 根据参数约束类型执行不同的验证逻辑。支持的约束类型包括:

- `EQUALS`: 参数必须等于指定值
- `LESS_THAN`: 数值参数必须小于指定值
- `GREATER_THAN`: 数值参数必须大于指定值
- `IN_WHITELIST`: 地址参数必须在白名单内
- `NOT_IN_BLACKLIST`: 地址参数不能在黑名单内

参数从 `data` 的 calldata 中解码。由于 Solidity 的 ABI 编码规则固定,解码逻辑可准确提取每个参数的位置和值。

`incrementCallCount` 在每次成功调用后递增计数器。当计数器达到 `maxCallCount` 时,后续调用将被拒绝。该函数只能由核心注册表或会话密钥管理器调用,防止外部滥用。

### 过期与撤销逻辑

过期检查在 `isSessionKeyValid` 函数中执行:

```solidity
function isSessionKeyValid(bytes32 authId) external view returns (bool) {
    Authorization storage auth = authorizations[authId];
    if (auth.revoked) return false;
    if (block.timestamp > auth.expiresAt) return false;
    if (auth.scope.currentCallCount >= auth.scope.maxCallCount) return false;
    return true;
}
```

该函数不修改状态,可被任意合约在执行前调用以检查权限。由于是 `view` 函数,调用不消耗 Gas,适合频繁查询。

撤销逻辑简单直接:

```solidity
function revokeAuthorization(bytes32 authId) external {
    Authorization storage auth = authorizations[authId];
    require(auth.owner == msg.sender, "Not owner");
    auth.revoked = true;
    emit AuthorizationRevoked(authId, msg.sender);
}
```

撤销后 `revoked` 标志置为 `true`,后续所有权限检查失败。事件记录撤销操作,链下服务可监听事件更新状态。

## 授权流程详解

完整的授权流程包括以下步骤:

### 1. 钱包连接

用户访问 dApp,点击连接钱包。dApp 调用 SDK 的 `connect` 方法:

```javascript
const provider = await goldkey.connect();
const address = await provider.getAddress();
```

连接成功后,SDK 获取用户的钱包地址和链 ID。如果当前链不是 BNB Chain,SDK 提示用户切换网络。

### 2. 权限请求

dApp 构造权限请求,指定需要的操作范围:

```javascript
const permission = {
  contracts: ['0xDEX_ADDRESS'],
  selectors: ['0xa9059cbb'], // transfer
  constraints: [
    { type: 'LESS_THAN', paramIndex: 1, value: '100000000000000000000' } // 100 tokens
  ],
  maxCallCount: 10,
  expiresIn: 3600 // 1 hour
};

const authRequest = await goldkey.requestAuthorization(permission);
```

SDK 生成会话密钥对,构造 EIP-712 结构化消息。消息包含权限作用域、会话公钥、过期时间和随机数。

### 3. 用户签名

SDK 调用钱包的 `signTypedData` 方法,弹出签名确认界面:

```javascript
const signature = await provider.signTypedData(
  authRequest.domain,
  authRequest.types,
  authRequest.message
);
```

用户在钱包界面查看授权内容,确认后签署。签名过程在钱包内完成,私钥不离开钱包。

### 4. 提交授权

SDK 将签名和授权数据提交到 GoldKey 合约:

```javascript
const tx = await goldkey.submitAuthorization(
  authRequest.sessionKey,
  authRequest.expiresAt,
  authRequest.scope,
  signature
);
await tx.wait();
```

合约验证签名来自用户地址,检查过期时间合理,然后记录授权。交易确认后,会话密钥可立即使用。

### 5. 操作执行

dApp 使用会话密钥执行操作。假设用户授权了 DEX 的 `swap` 函数,dApp 构造交易:

```javascript
const sessionSigner = new ethers.Wallet(sessionPrivateKey, provider);

// 首先检查权限
const authId = await goldkey.getAuthorizationId(userAddress, sessionAddress);
const isValid = await goldkey.isAuthorized(
  authId,
  DEX_ADDRESS,
  '0xswap_selector',
  swapCalldata
);

if (isValid) {
  const tx = await dex.connect(sessionSigner).swap(params);
  await tx.wait();
}
```

DEX 合约在执行前也可调用 GoldKey 验证权限,双重检查确保安全。

### 6. 撤销或过期

用户可随时撤销授权:

```javascript
const tx = await goldkey.revokeAuthorization(authId);
await tx.wait();
```

撤销后,会话密钥的所有操作立即失败。如果用户未主动撤销,授权在过期时间后自动失效。dApp 应监听 `AuthorizationRevoked` 事件,及时清理本地存储的会话密钥。

## 安全模型

### 威胁模型

GoldKey 针对以下威胁场景设计防护:

**会话密钥泄露**: 会话私钥可能因客户端漏洞、恶意软件或钓鱼攻击泄露。攻击者获取会话私钥后,可在授权范围内执行操作。

防护措施: 严格限定权限作用域,设置短期过期时间,允许用户随时撤销。即使密钥泄露,攻击者的能力也受限于预设范围,且时间窗口有限。

**签名重放**: 攻击者截获用户签名,在其他链或其他时间点重复使用。

防护措施: 签名消息包含链 ID 和随机数。链 ID 防止跨链重放,随机数在合约中记录并检查,防止同一签名被多次使用。

**权限提升**: 攻击者尝试使用会话密钥调用未授权的函数或合约。

防护措施: 合约在每次操作前验证目标地址和函数选择器。白名单机制确保只有明确授权的操作可执行。参数约束防止攻击者通过修改参数扩大影响范围。

**前置运行 (Front-running)**: 攻击者监听内存池中的授权交易,抢先提交恶意操作。

防护措施: 授权注册和操作执行可在同一交易中完成。dApp 可使用批量调用或代理合约,确保授权生效前不会有其他操作。

**Phishing**: 恶意 dApp 诱导用户签署过度宽泛的授权。

防护措施: SDK 在签名前展示人类可读的权限描述。用户在钱包界面看到的是结构化数据,包括合约地址、函数名称和参数约束,可清晰判断授权范围。不依赖任意文本,防止钓鱼者伪造描述。

**合约漏洞**: GoldKey 合约本身存在漏洞,允许攻击者伪造授权或绕过检查。

防护措施: 合约代码开源,经过多轮审计。使用 OpenZeppelin 的安全库。权限验证逻辑简单直接,减少出错可能。部署前在测试网进行大量测试和模糊测试。

### 攻击面分析

**签名验证**: 最关键的攻击面。如果签名验证逻辑有误,攻击者可伪造授权。

实现细节: 使用 `ecrecover` 恢复签名者地址,与授权记录中的 `owner` 比对。消息哈希按 EIP-712 标准计算,包含域分隔符和类型哈希。所有字段在哈希前按 ABI 编码,确保一致性。

**参数解码**: 从 calldata 中提取参数时,错误的偏移计算可能导致验证失败或绕过。

实现细节: 使用 Solidity 的内置 ABI 解码函数。对于动态类型 (如数组、字符串),正确处理偏移和长度字段。为每种参数约束类型编写单独的解码逻辑并进行单元测试。

**存储覆盖**: 恶意输入可能导致存储槽冲突或覆盖。

实现细节: 使用 Solidity 0.8+ 的安全数学运算,防止溢出。所有映射和数组访问前检查边界。授权 ID 使用 `keccak256` 哈希生成,避免可预测或碰撞。

**Gas 耗尽攻击**: 攻击者构造复杂的权限作用域,导致验证函数消耗过多 Gas。

实现细节: 限制白名单和约束条件的数量。单个授权最多允许 10 个目标合约、20 个函数选择器和 50 个参数约束。如果验证 Gas 超过限制,交易回滚,不影响合约状态。

### 密钥隔离

主钱包私钥和会话私钥必须严格隔离:

**主钱包**: 存储在硬件钱包或浏览器插件中,仅用于签署授权消息和撤销操作。不用于日常交易,最小化暴露。

**会话密钥**: 临时生成的密钥对,私钥存储在应用的本地存储或内存中。可能泄露,但损失可控。到期后立即销毁。

不同应用的会话密钥也应隔离。用户为 DEX 生成的会话密钥不应被游戏使用。SDK 为每个应用域生成独立密钥,防止跨应用攻击。

### 时间限定风险

授权的有效期是风险暴露的时间窗口。GoldKey 要求所有授权设置过期时间,且不允许超过 1 年。建议实践:

- 短期操作 (如单次交易): 5-15 分钟
- 中期会话 (如游戏内操作): 1-24 小时
- 长期授权 (如自动化策略): 最多 7 天

有效期越短,攻击者的时间窗口越小。但过短的有效期增加用户的授权频率,降低体验。dApp 需在安全和便利间权衡。

### 签名验证实现

签名验证代码:

```solidity
function _verifySignature(
    address owner,
    bytes32 structHash,
    bytes calldata signature
) internal view returns (bool) {
    bytes32 digest = keccak256(abi.encodePacked(
        "\x19\x01",
        DOMAIN_SEPARATOR,
        structHash
    ));
    
    address recovered = ecrecover(
        digest,
        uint8(signature[64]),
        bytes32(signature[0:32]),
        bytes32(signature[32:64])
    );
    
    return recovered == owner && recovered != address(0);
}
```

`DOMAIN_SEPARATOR` 在合约部署时计算,包含合约地址和链 ID:

```solidity
DOMAIN_SEPARATOR = keccak256(abi.encode(
    keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
    keccak256("GoldKey"),
    keccak256("1"),
    block.chainid,
    address(this)
));
```

这确保签名只能用于当前合约和链,无法跨链或跨合约重放。

### 信任假设

GoldKey 系统依赖以下信任假设:

**BNB Chain 共识**: 假设 BNB Chain 的验证者网络诚实运行,区块不会回滚或篡改。

**钱包软件**: 假设用户使用的钱包软件 (如 MetaMask) 正确实现 EIP-712 签名,不会泄露私钥或伪造签名内容。

**Solidity 编译器**: 假设编译器生成的字节码忠实于源代码,没有引入后门或漏洞。

**EVM 实现**: 假设 BNB Chain 的 EVM 实现符合规范,操作码行为一致。

**密码学原语**: 假设 `keccak256` 和 ECDSA 签名算法安全,无法在可接受时间内碰撞或伪造。

这些假设与所有以太坊兼容链的智能合约共享,不是 GoldKey 特有的风险。

## 与传统 Approve 模式的区别

ERC20 的 `approve` 和 `transferFrom` 模式存在以下问题:

**无限授权**: 用户通常授予合约无限额度 (`type(uint256).max`),允许合约随时转移任意数量的代币。一旦合约有漏洞,用户的所有代币面临风险。

**无时间限制**: 授权永久有效,直到用户主动撤销。用户容易忘记清理旧授权,导致大量无用授权积累。

**粗粒度**: 只能控制代币和额度,无法限制具体操作。合约获得授权后可执行任意 `transferFrom`,用户无法限制转账的接收地址或频率。

**无可见性**: 链上没有授权的明确记录。用户需要依赖第三方工具 (如 Revoke.cash) 扫描所有代币合约的 `allowance`,才能了解自己的授权状态。

GoldKey 解决这些问题:

**细粒度权限**: 可限制具体函数、参数、调用次数和 Gas。会话密钥只能执行明确授权的操作,超出范围的调用被拒绝。

**强制过期**: 所有授权必须设置有效期,最长 1 年。过期后自动失效,无需用户记忆和清理。

**显式撤销**: 用户可随时单方面撤销授权,无需对方同意。撤销立即生效,无延迟。

**链上可审计**: 所有授权记录存储在合约中,任何人可查询。用户可获取自己的所有授权列表,清晰了解当前状态。

**会话密钥模式**: 用户授权临时密钥而非合约地址。密钥泄露只影响有限范围和时间,主钱包安全不受影响。

对比示例:

传统模式:
```solidity
// 用户授予 DEX 无限额度
USDT.approve(DEX, type(uint256).max);

// DEX 可随时转移任意数量到任意地址
DEX.swapExactTokensForTokens(amount, path, to);
```

GoldKey 模式:
```solidity
// 用户授权会话密钥调用 swap,限制额度和次数
goldkey.registerAuthorization(
  sessionKey,
  expiresAt: now + 1 hour,
  scope: {
    contracts: [DEX],
    selectors: [swap.selector],
    constraints: [{ paramIndex: 0, type: LESS_THAN, value: 100 USDT }],
    maxCallCount: 5
  }
);

// DEX 检查权限后执行
require(goldkey.isAuthorized(authId, DEX, swap.selector, calldata));
DEX.swap(amount, path, to);
```

GoldKey 的约束在链上验证,DEX 无法绕过。即使会话密钥泄露,攻击者也只能在 1 小时内执行最多 5 次不超过 100 USDT 的交易。

## SDK 与集成方式

GoldKey 提供 JavaScript SDK 和 Solidity 库,简化集成流程。

### 前端集成

安装 SDK:

```bash
npm install @goldkey/sdk ethers
```

初始化:

```javascript
import { GoldKey } from '@goldkey/sdk';
import { ethers } from 'ethers';

const provider = new ethers.providers.Web3Provider(window.ethereum);
const goldkey = new GoldKey(provider, {
  chainId: 56, // BNB Chain
  registryAddress: '0xREGISTRY_ADDRESS'
});
```

请求授权:

```javascript
const permission = {
  contracts: ['0xDEX_ADDRESS'],
  selectors: ['0xa9059cbb'],
  constraints: [
    { type: 'LESS_THAN', paramIndex: 1, value: ethers.utils.parseEther('100') }
  ],
  maxCallCount: 10,
  expiresIn: 3600
};

const { authId, sessionKey, sessionPrivateKey } = await goldkey.requestAuthorization(permission);

// 保存会话密钥到本地存储
localStorage.setItem('goldkey_session', JSON.stringify({ authId, sessionPrivateKey }));
```

使用会话密钥执行操作:

```javascript
const session = JSON.parse(localStorage.getItem('goldkey_session'));
const sessionSigner = new ethers.Wallet(session.sessionPrivateKey, provider);

const dex = new ethers.Contract(DEX_ADDRESS, DEX_ABI, sessionSigner);
const tx = await dex.transfer(recipient, amount);
await tx.wait();
```

撤销授权:

```javascript
const tx = await goldkey.revokeAuthorization(authId);
await tx.wait();
localStorage.removeItem('goldkey_session');
```

### 后端集成

后端服务也可持有会话密钥,代表用户执行操作:

```javascript
const { GoldKey } = require('@goldkey/sdk');
const { ethers } = require('ethers');

const provider = new ethers.providers.JsonRpcProvider('https://bsc-dataseed.binance.org/');
const goldkey = new GoldKey(provider, { chainId: 56, registryAddress: '0xREGISTRY_ADDRESS' });

// 用户在前端授权后,将 authId 和 sessionPrivateKey 发送到后端
// 后端存储在数据库中,与用户账户关联

async function executeUserOperation(userId, operation) {
  const session = await db.getUserSession(userId);
  
  // 检查权限是否仍然有效
  const isValid = await goldkey.isSessionKeyValid(session.authId);
  if (!isValid) {
    throw new Error('Session expired or revoked');
  }
  
  const sessionSigner = new ethers.Wallet(session.sessionPrivateKey, provider);
  const contract = new ethers.Contract(operation.target, operation.abi, sessionSigner);
  const tx = await contract[operation.method](...operation.params);
  return await tx.wait();
}
```

后端模式适合需要自动化或批量处理的场景,如游戏内物品交易、策略执行等。

### 合约集成

目标合约需集成 GoldKey 验证逻辑:

```solidity
import "@goldkey/contracts/IGoldKeyRegistry.sol";

contract MyDEX {
    IGoldKeyRegistry public goldkey;
    
    constructor(address _goldkey) {
        goldkey = IGoldKeyRegistry(_goldkey);
    }
    
    function swap(
        uint256 amountIn,
        address[] calldata path,
        address to,
        bytes32 authId
    ) external {
        // 验证权限
        require(
            goldkey.isAuthorized(
                authId,
                address(this),
                this.swap.selector,
                msg.data
            ),
            "Not authorized"
        );
        
        // 执行业务逻辑
        _executeSwap(amountIn, path, to);
        
        // 递增调用计数
        goldkey.incrementCallCount(authId);
    }
}
```

合约可选择性要求 GoldKey 授权。对于小额操作,可允许直接调用;对于大额或敏感操作,强制检查授权。

### 权限查询工具

SDK 提供工具函数查询用户的所有授权:

```javascript
const authorizations = await goldkey.getUserAuthorizations(userAddress);

authorizations.forEach(auth => {
  console.log(`Authorization ${auth.id}:`);
  console.log(`  Session Key: ${auth.sessionKey}`);
  console.log(`  Expires: ${new Date(auth.expiresAt * 1000).toISOString()}`);
  console.log(`  Contracts: ${auth.scope.contracts}`);
  console.log(`  Status: ${auth.revoked ? 'Revoked' : auth.expiresAt < Date.now() / 1000 ? 'Expired' : 'Active'}`);
});
```

dApp 可在用户界面展示此信息,帮助用户管理授权。

## 可组合性与扩展性

GoldKey 设计为可组合的基础设施,可被多种应用和协议使用:

### DEX 集成

去中心化交易所可使用 GoldKey 实现限价单和自动交易策略:

用户授权会话密钥在特定价格区间执行交易,DEX 的链下服务监听价格,当条件满足时使用会话密钥提交交易。用户无需在线,策略自动执行。

权限约束确保会话密钥只能在指定价格范围和数量限制内交易,防止恶意行为。

### NFT 市场

NFT 市场可使用 GoldKey 实现批量上架和自动接受报价:

用户授权会话密钥调用 `setApprovalForAll` 和 `acceptOffer`。市场的前端或后端服务代表用户完成上架流程,无需多次签名。

权限限制会话密钥只能操作特定集合的 NFT,且设置价格下限,防止意外低价出售。

### 游戏内资产

链游可使用 GoldKey 管理游戏内操作权限:

玩家授权游戏服务器代表其执行战斗、交易、合成等操作。服务器持有会话密钥,在玩家离线时继续执行自动化任务。

权限限制确保服务器不能转移玩家的珍贵资产或执行未授权的操作。玩家可随时撤销授权,取回控制权。

### DAO 治理

DAO 可使用 GoldKey 实现委托投票:

代币持有者授权代表使用其投票权,代表可在提案期间代表多个持有者投票。授权可设置为仅对特定类型的提案有效,或在特定时间段内有效。

相比传统委托模式,GoldKey 的细粒度权限和可撤销性提供更灵活的治理机制。

### 跨协议授权

GoldKey 的授权可被多个协议共享:

用户授权会话密钥访问多个 DeFi 协议,聚合器使用单个会话密钥完成跨协议的复杂操作,如闪电贷、套利、流动性迁移等。

权限作用域可同时包含多个协议的合约地址和函数,实现一次授权、多处使用。

### 扩展接口

开发者可扩展 GoldKey 的参数约束类型:

```solidity
contract CustomValidator is IParameterValidator {
    function validate(bytes calldata data, bytes calldata constraint) 
        external pure returns (bool) {
        // 自定义验证逻辑
        // 例如:检查 NFT 稀有度,验证交易对手方信誉等
    }
}
```

核心合约支持注册自定义验证器,允许协议根据业务需求实现特殊约束。

## 已知限制

GoldKey 无法解决所有安全问题,存在以下限制:

**无法防范合约漏洞**: GoldKey 仅管理授权,无法防止目标合约本身的漏洞。如果 DEX 合约有重入漏洞,持有合法授权的攻击者仍可利用。

**依赖链上验证**: 权限检查必须在链上执行。如果目标合约未集成 GoldKey,用户仍面临传统授权模式的风险。

**会话密钥管理负担**: 用户和应用需管理会话密钥的生命周期。密钥泄露虽然影响可控,但仍需小心保管。应用需实现安全的密钥存储和清理机制。

**Gas 开销**: 每次操作前的权限验证增加 Gas 成本。虽然验证逻辑已优化,但仍有数万 Gas 的额外开销。对于高频小额交易,成本可能不可接受。

**不支持复杂条件**: 当前参数约束仅支持简单的比较和白名单。复杂的业务逻辑 (如依赖外部预言机、多步骤验证) 无法表达。

**撤销非原子性**: 用户撤销授权和攻击者使用密钥存在竞态。如果用户发现密钥泄露并提交撤销交易,攻击者可能在撤销确认前抢先执行操作。

**无跨链支持**: GoldKey 合约部署在单一链上,授权不能跨链使用。用户在多链环境需为每条链分别授权。

**依赖时间戳**: 过期检查依赖 `block.timestamp`,矿工可在小范围内操纵时间戳 (约 15 秒)。攻击者可能利用此延长授权有效期,但影响有限。

**无法撤销已执行操作**: GoldKey 只能防止未来操作,无法回滚已执行的交易。如果会话密钥在撤销前被滥用,损失无法恢复。

**用户教育成本**: 细粒度权限虽然安全,但增加用户理解成本。用户需学习如何设置合理的权限范围和有效期,否则可能授权过度或不足。

开发者需了解这些限制,根据具体场景评估 GoldKey 是否适用。

## 未来规划

GoldKey 的后续版本计划增加以下功能:

### 多会话支持

允许用户为同一应用授权多个会话密钥,每个密钥有不同的权限范围。例如,一个密钥用于小额交易,另一个用于大额操作,分别设置不同的额度和有效期。

实现方式: 扩展合约存储结构,支持一对多的所有者-会话映射。SDK 提供会话管理界面,用户可创建、查看、切换和删除会话。

### 策略引擎

引入可编程的权限策略,支持复杂的条件组合。例如:只在市场价格低于某值时允许购买,或只在用户余额高于某阈值时允许质押。

实现方式: 设计策略描述语言,编译为链上可执行的字节码。合约在验证时解释执行策略代码,动态决定是否授权。

### 跨应用权限共享

允许用户授权一个会话密钥被多个应用使用。应用间可安全共享会话密钥,避免重复授权。

实现方式: 引入应用域白名单,用户指定哪些应用可使用该会话密钥。合约验证调用来自授权的应用域,拒绝未授权的应用。

### 层级授权

支持授权树,用户可将部分权限委托给他人,受托人进一步细分权限。例如,DAO 创始人授权理事会,理事会再授权工作组。

实现方式: 扩展授权记录,增加父授权字段。验证时递归检查授权链,确保每一级都在上级授权范围内。

### 社交恢复

集成社交恢复机制,用户指定信任的守护者,当主钱包丢失时可恢复授权控制。

实现方式: 用户设置 N-of-M 多签守护者集合。丢失主钱包后,守护者投票批准恢复请求,合约更新授权的所有者地址。

### 批量操作

支持单次交易中批量注册、更新或撤销多个授权,降低 Gas 成本和交互次数。

实现方式: 提供 `batchRegister`、`batchRevoke` 等函数,接受授权数组。合约循环处理,共享验证逻辑。

### 链下签名聚合

支持将多个授权签名聚合为单个签名,减少链上存储和验证成本。

实现方式: 采用 BLS 签名方案,允许签名聚合。合约验证聚合签名,恢复多个授权记录。

### 跨链桥接

允许授权在多条链间同步,用户在一条链上授权,其他链自动生效。

实现方式: 部署跨链消息协议,监听授权事件,向目标链的 GoldKey 合约发送消息。目标链验证消息来源后记录授权。

### 隐私增强

引入零知识证明,隐藏授权的具体内容,仅证明权限有效性。

实现方式: 用户生成授权的 zk-SNARK 证明,合约验证证明而非明文授权数据。第三方无法从链上数据推断用户的授权范围。

这些功能将在社区反馈和实际需求驱动下逐步实现。

## 许可证

GoldKey 是开源项目,代码采用 MIT 许可证发布。合约代码、SDK 和文档均可自由使用、修改和分发。

开发者可将 GoldKey 集成到商业产品中,无需支付许可费用。鼓励社区贡献代码、报告问题和提出改进建议。

项目地址: https://github.com/goldkey/goldkey