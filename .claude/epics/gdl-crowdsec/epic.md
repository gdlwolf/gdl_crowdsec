---
name: gdl-crowdsec
status: backlog
created: 2025-09-07T05:31:11Z
progress: 0%
prd: .claude/prds/gdl-crowdsec.md
github: [Will be updated when synced to GitHub]
---

# Epic: GDL CrowdSec 集中监控系统

## 概述
本项目实现一个三层架构的CrowdSec集中监控系统：Agent端负责数据收集，Server端提供API和数据存储，Web端提供用户界面。优先采用前后端分离开发模式，Web端使用Mock数据独立开发，确保快速迭代。

## 架构决策

### 核心技术栈
- **Agent端**: Golang - 轻量级，适合服务器端部署，exec命令执行能力强
- **Server端**: Golang - 与Agent端技术栈统一，便于维护，性能优异
- **Web端**: Vue3 + Vite + vue-vben-admin - 现代化前端技术栈，组件丰富
- **数据库**: PostgreSQL 17 - 可靠的关系型数据库，支持复杂查询

### 设计模式
- **前后端分离**: Web端独立开发和部署，便于快速迭代
- **RESTful API**: Server端提供标准化API接口
- **数据驱动**: 基于样例数据设计，确保与实际场景匹配
- **心跳机制**: Agent定期上报存活状态

## 技术方案

### Web端组件 (优先开发)
**认证系统**:
- 登录页面组件
- 路由守卫中间件
- 用户状态管理

**数据展示组件**:
- Agent统计表格 (版本、在线状态、24H报警数、决策数)
- 报警信息表格 (含详情弹窗、过滤、搜索)
- 决策信息表格 (含时间转换、过滤功能)
- 全局统计看板

**状态管理**:
- Pinia状态管理
- Mock数据服务
- API接口封装

### Server端服务
**API端点**:
- `/api/auth/*` - 用户认证接口
- `/api/agents/*` - Agent管理接口  
- `/api/alerts/*` - 报警数据接口
- `/api/decisions/*` - 决策数据接口
- `/api/heartbeat` - 心跳上报接口

**数据模型**:
- agents表: agent_id, version, last_heartbeat, created_at
- alerts表: alert_id, agent_id, scope, value, reason, country, as, decisions, created_at
- alert_details表: alert_id, agent_id, raw_content
- decisions表: decision_id, agent_id, alert_id, source, ip, reason, action, country, as, events_count, expiration, simulated

**业务逻辑**:
- 数据接收和存储
- 重复数据检测
- 时间范围查询优化
- Agent状态监控

### Agent端功能
**定时任务**:
- cscli alerts收集 (10分钟)
- cscli decisions收集 (10分钟)  
- version信息收集 (24小时)
- 心跳上报 (10分钟)

**数据处理**:
- 命令执行封装
- 数据解析和转换
- 去重逻辑实现
- HTTP客户端通信

### 基础设施
**部署策略**:
- 二进制部署，避免Docker复杂度
- Web端集成到Server端静态资源
- 配置文件管理 (YAML格式)

**数据库设计**:
- 索引优化 (agent_id, created_at, ip字段)
- 时间分区 (按月分区，支持历史数据)
- 连接池配置

## 实现策略

### 开发阶段
**Phase 1: Web端开发** (2-3天)
- 基于样例数据创建Mock服务
- 实现所有UI组件和交互
- 完成搜索、过滤、分页功能
- 响应式布局适配

**Phase 2: Server端开发** (2-3天)  
- 实现API接口和数据库Schema
- 数据接收和存储逻辑
- 认证和权限控制
- 集成Web端静态资源

**Phase 3: Agent端开发** (2天)
- 命令执行和数据收集
- 数据处理和去重
- HTTP通信和错误处理
- 配置管理

### 风险缓解
- **技术风险**: 使用成熟技术栈，避免过度工程化
- **数据风险**: 基于真实样例数据，确保兼容性
- **性能风险**: 数据库索引优化，分页查询

### 测试方案
- **Web端**: Mock数据自测 + 浏览器兼容性
- **Server端**: API接口测试 + 数据库集成测试
- **Agent端**: 模拟命令输出 + 网络通信测试

## 任务分解预览
高级任务分类 (≤10个任务):

- [ ] **Web端基础架构**: Vue3项目搭建、认证系统、路由配置
- [ ] **Web端数据展示**: 三个核心页面组件开发 (Agent统计、报警、决策)
- [ ] **Web端交互功能**: 搜索过滤、时间选择、详情弹窗、分页
- [ ] **Mock数据服务**: 基于样例数据的完整Mock API
- [ ] **Server端API开发**: 完整REST API接口实现
- [ ] **数据库Schema设计**: 表结构、索引、约束定义
- [ ] **Server端业务逻辑**: 数据存储、查询优化、认证鉴权
- [ ] **Agent端核心功能**: 命令执行、数据处理、HTTP通信
- [ ] **配置和部署**: 配置文件、启动脚本、集成测试
- [ ] **系统集成测试**: 端到端测试、性能验证

## 依赖关系

### 外部依赖
- CrowdSec Agent已安装并可执行cscli命令
- PostgreSQL 17数据库服务 (postgres:postgres@localhost:5432)
- 样例数据文件完整性

### 内部依赖
- Web端Mock开发 → Server端API设计参考
- Server端数据库Schema → Agent端数据结构设计
- 所有组件完成 → 集成测试

## 成功标准 (技术)

### 性能基准
- Web端页面加载时间 < 2秒
- API响应时间 < 500ms
- 支持100个Agent并发数据推送
- 数据库查询优化 (复合索引覆盖常用查询)

### 质量门禁
- Web端组件测试覆盖率 > 80%
- Server端API接口完整性测试
- Agent端数据收集准确性验证
- 跨浏览器兼容性 (Chrome, Firefox)

### 验收标准
- 24小时统计数据准确显示
- IP地址模糊搜索 (IPv4/IPv6)
- 时间范围过滤 (30天默认)
- 报警详情原文展示
- Agent在线状态实时更新

## 工作量估算

### 整体时间线
- **总体开发时间**: 5-7个工作日
- **并行开发**: Web端和数据结构设计可并行
- **集成测试**: 1-2天

### 资源需求
- **开发**: 1名全栈开发者
- **测试**: 基于样例数据的功能测试
- **部署**: 简化二进制部署

### 关键路径
1. Web端Mock开发 → UI/UX验证
2. 数据库Schema确定 → Server端开发  
3. Agent端数据格式对齐 → 端到端集成
4. 性能优化 → 生产就绪

## 任务分解完成

### 已创建任务列表
- [ ] 001.md - Web端基础架构搭建 (parallel: true, 8小时)
- [ ] 002.md - Mock数据服务开发 (parallel: true, 8小时)
- [ ] 003.md - Web端核心页面开发 (parallel: false, 16小时)
- [ ] 004.md - Web端交互功能实现 (parallel: false, 16小时)
- [ ] 005.md - 数据库Schema设计 (parallel: true, 8小时)
- [ ] 006.md - Server端API开发 (parallel: false, 24小时)
- [ ] 007.md - Agent端开发 (parallel: false, 16小时)
- [ ] 008.md - 系统集成和部署 (parallel: false, 16小时)

### 任务统计
**总任务数**: 8个任务  
**并行任务**: 3个 (001, 002, 005)  
**顺序任务**: 5个 (003, 004, 006, 007, 008)  
**总预估工作量**: 112小时 (~14个工作日)

### 并行开发策略
**第一阶段** (并行): 
- 任务001: Web端基础架构 
- 任务002: Mock数据服务

**第二阶段** (依赖001+002):
- 任务003: Web端核心页面

**第三阶段** (并行):
- 任务004: Web端交互功能 (依赖003)
- 任务005: 数据库Schema (依赖003)

**第四阶段** (依赖005):
- 任务006: Server端API

**第五阶段** (依赖006):
- 任务007: Agent端开发

**第六阶段** (依赖004+006+007):
- 任务008: 系统集成测试

### 优化说明
通过合理的任务分解和依赖设计，实现了高效的并行开发流程，将原计划5-7天的开发周期优化为实际可操作的分阶段实施计划。