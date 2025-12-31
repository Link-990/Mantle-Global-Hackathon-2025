# 🛡️ ParadeOS - AI驱动的DeFi智能预言机与风险防护系统

> 🏆 **Mantle Global Hackathon 2025 - AI & Oracles 赛道参赛项目**

Parade是一个结合AI智能分析与去中心化预言机的DeFi安全基础设施，专为Mantle Network生态打造。通过实时链上数据监控、AI驱动的风险预测和智能预言机服务，为DeFi用户提供全方位的安全防护和决策支持。

## ✨ 核心特色

### 🎯 AI & Oracles 赛道创新点
- 🤖 **AI智能预言机**: 结合传统价格预言机与AI风险评分，提供多维度数据源
- 🧠 **机器学习风险模型**: 集成通义千问AI，实时分析链上行为模式，预测潜在风险
- 🔮 **预测性预言机**: 不仅提供当前数据，还能基于AI模型预测未来趋势
- 📡 **去中心化数据聚合**: 从多个数据源验证和聚合，确保数据可靠性

### 💎 Mantle生态集成
- ⚡ **Mantle Network原生支持**: 优化的L2 Gas费用，zkEVM兼容
- 💰 **$MNT代币集成**: 支持MNT作为风险评估和预言机服务的支付方式
- 🔗 **Mantle DeFi生态**: 与Mantle上的Aave、USDT等协议深度集成

### 🛡️ 技术亮点
- 🔄 **实时交易监控**: <3秒延迟的链上交易实时分析
- 🌐 **多链预言机网络**: 支持以太坊、Mantle、BSC、Polygon等网络
- 📊 **Web3可视化仪表盘**: 实时风险指标和AI分析结果展示
- 🔒 **智能合约安全**: 基于OpenZeppelin的安全合约架构
- ⚡ **高性能架构**: WebSocket + Redis实现毫秒级数据推送

## 🏗️ 技术架构

### 前端
- **React 18** + **TypeScript** + **Vite**
- **Ant Design** + **TailwindCSS** + **Framer Motion**
- **Ethers.js** + **Web3** + **Zustand**

### 后端
- **Node.js** + **Express** + **Socket.IO**
- **MongoDB** + **Redis** + **Winston**
- **Web3.js** + **Ethers.js**

### 区块链与智能合约
- **Mantle Network** - 主要部署网络（L2 zkEVM）
- **Hardhat** + **Solidity 0.8.20**
- **OpenZeppelin** - 安全合约库
- **Ethers.js** - 区块链交互
- **$MNT** - 原生代币集成

### AI & Oracle 层
- **通义千问(Qwen)** - AI风险分析引擎
- **Chainlink** - 去中心化价格预言机（计划集成）
- **自研AI Oracle** - 智能风险评分预言机
- **多源数据聚合** - Etherscan, Mantle Explorer, The Graph

## 📋 环境要求

- **Node.js**: >= 18.0.0
- **pnpm**: >= 8.0.0 (推荐使用pnpm)
- **MongoDB**: >= 5.0
- **Redis**: >= 6.0 (可选，用于缓存优化)
- **Git**: 最新版本

## 🚀 快速启动

### 1. 克隆项目

```bash
git clone <项目地址>
cd ParadeOS
```

### 2. 安装依赖

```bash
# 安装根目录依赖
pnpm install

# 安装后端依赖
cd backend
pnpm install

# 安装前端依赖
cd ../frontend-react
pnpm install

# 返回根目录
cd ..
```

### 3. 环境配置

#### 后端环境配置
```bash
# 复制环境配置模板
cp backend/.env.example backend/.env
```

编辑 `backend/.env` 文件：
```env
# 数据库配置
MONGODB_URI=mongodb://localhost:27017/Hark

# 通义千问AI配置
QWEN_API_KEY=your_qwen_api_key_here
QWEN_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
QWEN_MODEL=qwen-plus

# Mantle Network配置
MANTLE_RPC_URL=https://rpc.mantle.xyz
MANTLE_TESTNET_RPC_URL=https://rpc.testnet.mantle.xyz
MANTLE_EXPLORER_API_KEY=your_mantle_explorer_api_key_here

# 其他区块链网络配置
WEB3_PROVIDER_URL=https://ethereum-holesky-rpc.publicnode.com
ETHEREUM_API_KEY=your_etherscan_api_key_here

# 服务配置
PORT=3001
NODE_ENV=development

# Redis配置 (可选)
REDIS_URL=redis://localhost:6379

# 私链配置
PRIVATE_CHAIN_URL=http://localhost:8545
CHAIN_ID=1337
PRIVATE_KEY=your_private_key_here
```

#### 前端环境配置
```bash
# 复制环境配置模板
cp frontend-react/.env.example frontend-react/.env
```

编辑 `frontend-react/.env` 文件：
```env
VITE_API_URL=http://localhost:3001
VITE_WS_URL=ws://localhost:3001
VITE_MANTLE_CHAIN_ID=5000
VITE_MANTLE_TESTNET_CHAIN_ID=5001
```

### 4. 启动数据库服务

#### MongoDB
```bash
# 使用Docker启动MongoDB
docker run -d --name mongodb -p 27017:27017 mongo:latest

# 或者使用本地安装的MongoDB
mongod --dbpath /path/to/your/db
```

#### Redis (可选)
```bash
# 使用Docker启动Redis
docker run -d --name redis -p 6379:6379 redis:latest

# 或者使用本地安装的Redis
redis-server
```

### 5. 编译智能合约

```bash
# 编译合约
pnpm run compile

# 启动本地区块链节点 (新终端)
pnpm run node

# 部署合约到本地网络 (新终端)
pnpm run deploy:local
```

### 6. 部署到Mantle Network

```bash
# 部署到Mantle测试网
pnpm run deploy:mantle-testnet

# 部署到Mantle主网
pnpm run deploy:mantle
```

### 7. 启动应用

#### 方式一：同时启动前后端 (推荐)
```bash
pnpm run dev
```

#### 方式二：分别启动
```bash
# 启动后端 (终端1)
pnpm run backend:dev

# 启动前端 (终端2)  
pnpm run frontend:dev
```

### 8. 访问应用

- **前端界面**: http://localhost:5174
- **后端API**: http://localhost:3001
- **API文档**: http://localhost:3001/api
- **健康检查**: http://localhost:3001/health

## 🔧 开发指南

### 项目结构
```
ParadeOS/
├── contracts/                 # 智能合约
├── backend/                  # 后端服务
│   ├── src/
│   │   ├── services/        # 核心服务
│   │   ├── routes/         # API路由
│   │   ├── models/         # 数据模型
│   │   └── config/         # 配置文件
│   └── server.js           # 服务器入口
├── frontend-react/          # React前端
│   ├── src/
│   │   ├── components/     # React组件
│   │   ├── hooks/         # 自定义Hooks
│   │   ├── services/      # API服务
│   │   └── stores/        # 状态管理
│   └── vite.config.ts     # Vite配置
└── scripts/               # 部署脚本
```

### 可用脚本

#### 根目录脚本
```bash
pnpm run dev              # 同时启动前后端开发服务器
pnpm run build            # 构建前后端项目
pnpm run test             # 运行所有测试
pnpm run compile          # 编译智能合约
pnpm run deploy:local     # 部署合约到本地网络
pnpm run deploy:private   # 部署合约到私链
pnpm run node             # 启动Hardhat本地节点
```

#### 后端脚本
```bash
cd backend
pnpm run dev              # 启动开发服务器
pnpm run start            # 启动生产服务器
pnpm run test             # 运行测试
pnpm run backup           # 备份数据
pnpm run restore          # 恢复数据
```

#### 前端脚本
```bash
cd frontend-react
pnpm run dev              # 启动开发服务器
pnpm run build            # 构建生产版本
pnpm run preview          # 预览构建结果
pnpm run lint             # 代码检查
```

## 🔌 API接口

### 主要API端点

#### AI预言机服务
- `GET /api/oracle/risk-score/:address` - 获取地址AI风险评分
- `GET /api/oracle/price-prediction/:token` - AI价格趋势预测
- `POST /api/oracle/validate-transaction` - 交易安全验证
- `GET /api/oracle/market-sentiment` - AI市场情绪分析

#### AI监控相关
- `GET /api/ai-monitoring/status` - 获取监控状态
- `POST /api/ai-monitoring/start` - 启动监控
- `POST /api/ai-monitoring/stop` - 停止监控
- `POST /api/ai-monitoring/analyze-transaction` - 分析交易
- `GET /api/ai-monitoring/realtime` - 获取实时数据

#### 风险分析相关
- `POST /api/risk-analysis/analyze-contract` - 分析合约风险
- `GET /api/risk-analysis/history` - 获取分析历史

#### 聊天相关
- `POST /api/chat/send` - 发送消息给AI
- `GET /api/chat/history` - 获取聊天历史

### WebSocket实时事件
- `oracleUpdate` - AI预言机数据更新
- `riskScoreChange` - 风险评分变化
- `newTransaction` - 新交易检测
- `riskAlert` - 高风险预警
- `aiPrediction` - AI预测结果推送
- `monitoringUpdate` - 监控状态更新

## 🧪 测试

### 运行测试
```bash
# 运行所有测试
pnpm run test

# 运行后端测试
cd backend && pnpm test

# 运行前端测试
cd frontend-react && pnpm test
```

### API测试
```bash
# 测试后端API
cd backend
node test-api.js

# 测试AI集成
node test-qwen-blockchain.js

# 测试监控服务
node test-monitoring-service.js
```

## 📦 部署

### 生产环境部署

#### 1. 构建项目
```bash
pnpm run build
```

#### 2. 环境配置
更新生产环境的环境变量：
- 数据库连接字符串
- AI服务API密钥
- 区块链网络配置
- 安全密钥等

#### 3. 部署到服务器
```bash
# 使用PM2部署后端
cd backend
pm2 start ecosystem.config.js

# 部署前端静态文件到CDN或静态服务器
cd frontend-react
pnpm run build
# 将dist目录内容部署到Web服务器
```

### Docker部署 (推荐)
```bash
# 构建Docker镜像
docker-compose build

# 启动所有服务
docker-compose up -d
```

## 🛠️ 故障排除

### 常见问题

#### 1. 依赖安装失败
```bash
# 清理缓存重新安装
pnpm store prune
rm -rf node_modules
pnpm install
```

#### 2. 数据库连接失败
- 检查MongoDB服务是否启动
- 验证连接字符串是否正确
- 检查防火墙设置

#### 3. 智能合约部署失败
- 确保本地节点正在运行
- 检查账户余额是否充足
- 验证网络配置

#### 4. AI服务调用失败
- 检查通义千问API密钥
- 验证网络连接
- 查看API调用限制

### 日志查看
```bash
# 查看后端日志
tail -f backend/logs/combined.log

# 查看错误日志
tail -f backend/logs/error.log
```

## 🎯 Mantle Global Hackathon 2025

### 赛道定位：AI & Oracles
本项目专注于将人工智能与预言机技术深度结合，为Mantle生态提供：

1. **智能风险预言机**: 不仅提供价格数据，还提供AI驱动的风险评分
2. **预测性数据服务**: 基于机器学习的趋势预测和异常检测
3. **多源数据验证**: 结合链上、链下和AI分析的综合数据源
4. **实时决策支持**: 为DeFi用户提供毫秒级的安全建议

### 创新亮点
- ✅ 首个集成AI的DeFi风险预言机
- ✅ Mantle Network原生优化（低Gas、高速度）
- ✅ 开源可组合的预言机服务
- ✅ 真实用户场景和MVP验证

### 路线图
- **Q1 2025**: ✅ 核心AI风险模型开发
- **Q2 2025**: ✅ Mantle测试网集成
- **Q3 2025**: 🔄 预言机网络去中心化
- **Q4 2025**: 🎯 Mantle主网部署

## 🤝 贡献指南

1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 提交规范
使用约定式提交格式：
```
feat: 添加新功能
fix: 修复bug
docs: 更新文档
style: 代码格式调整
refactor: 代码重构
test: 添加测试
chore: 构建过程或辅助工具的变动
```

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

- [Mantle Network](https://www.mantle.xyz/) - L2基础设施支持
- [通义千问](https://tongyi.aliyun.com/) - AI引擎支持
- [OpenZeppelin](https://openzeppelin.com/) - 智能合约安全库
- [Hardhat](https://hardhat.org/) - 以太坊开发环境
- [Ant Design](https://ant.design/) - React UI组件库
- Mantle Global Hackathon 2025 组委会

## 🏆 Hackathon信息

- **活动**: Mantle Global Hackathon 2025
- **赛道**: AI & Oracles
- **时间**: 2025年10月15日 - 12月31日
- **团队**: ParadeOS Team
- **联系**: [GitHub Issues](https://github.com/your-repo/issues)


---

⭐ 如果这个项目对你有帮助，请给我们一个星标！
