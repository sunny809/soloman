# Soloman - 本地API调试工具

## For AI Contributors
This project is developed with heavy AI collaboration.

Before generating code or suggestion, AI assistants (Github Copilot/ChatGPT/etc.) should read:

- ai-context/ai-onboarding.md
- ai-context/project-vision.md
- ai-context/technical-boundaries.md

## 项目概述
Soloman 是一个基于浏览器的本地API调试工具，类似于Postman或Insomnia。用户可以通过简单的Web界面发送HTTP请求、查看响应，并管理请求历史记录。该工具完全在客户端运行，无需安装任何软件。本工具适合于企业或者机构的受限环境中，快速提供API调试能力。

## 主要功能

### 请求配置
- **HTTP方法支持**：GET, POST, PUT, DELETE, PATCH, HEAD
- **URL配置**：支持完整的URL输入，包括查询参数
- **Query参数**：动态添加/删除键值对参数
- **请求头**：JSON格式的请求头配置
- **环境变量**：支持变量替换（如 `{{baseUrl}}`）
- **请求体类型**：
  - Raw：纯文本
  - JSON：自动JSON格式化和验证
  - Form URL-Encoded：表单数据
- **超时设置**：可配置请求超时时间（1-60秒）

### 响应显示
- **状态码和响应时间**：显示HTTP状态码和请求耗时
- **响应头**：完整的响应头信息
- **响应体**：支持JSON、HTML、XML等格式的语法高亮
- **错误处理**：网络错误、超时、CORS等错误提示

### 历史记录
- **自动保存**：每次成功请求自动保存到本地存储
- **历史列表**：显示请求方法、URL和时间戳
- **快速加载**：点击历史记录可快速加载到表单
- **删除管理**：可删除不需要的历史记录

## 技术实现

### 架构设计
```
├── Utils (工具模块)
│   ├── formatJSON() - JSON格式化
│   ├── replaceVariables() - 变量替换
│   └── generateId() - ID生成
├── Storage (存储模块)
│   ├── getHistory() - 获取历史记录
│   ├── saveHistory() - 保存历史记录
│   ├── addToHistory() - 添加记录
│   └── removeFromHistory() - 删除记录
├── Request (请求模块)
│   └── send() - 发送HTTP请求
├── UI (界面模块)
│   ├── getFormData() - 获取表单数据
│   ├── showResponse() - 显示响应
│   ├── loadHistory() - 加载历史
│   ├── loadRequest() - 加载请求到表单
│   ├── addParamRow() - 添加参数行
│   └── setSendButtonState() - 设置按钮状态
└── App (主应用)
    ├── init() - 初始化应用
    └── handleSend() - 处理发送请求
```

### 技术栈
- **HTML5**：语义化结构和Bootstrap组件
- **CSS3**：Bootstrap样式框架和自定义样式
- **Bootstrap 5.3.0**：响应式前端框架
- **Bootstrap Icons**：图标库
- **JavaScript (ES6+)**：
  - 模块化设计（Utils, Storage, Request, UI, App）
  - async/await 异步处理
  - Fetch API for HTTP requests
  - LocalStorage for 数据持久化
- **highlight.js**：代码语法高亮
- **CDN资源**：highlight.js from CDNJS

### 关键实现细节

#### 1. 模块化设计
代码采用模块化架构，每个模块职责单一：
- **Utils**：纯函数工具集
- **Storage**：本地存储封装
- **Request**：HTTP请求处理
- **UI**：DOM操作和界面更新
- **App**：应用逻辑和事件绑定

#### 2. 异步请求处理
```javascript
const result = await Request.send(config);
```
- 使用 AbortController 实现超时控制
- 统一的错误处理（网络错误、超时、解析错误）
- 响应内容类型检测和格式化

#### 3. 表单数据处理
- JSON验证和格式化
- 动态参数行管理
- 变量替换机制

#### 4. 响应渲染
- 内容类型检测（JSON/HTML/XML/Text）
- 语法高亮（highlight.js）
- 错误降级处理

#### 5. 本地存储
- 历史记录持久化
- 自动清理（最多50条记录）
- JSON序列化存储

## 使用方法

### 本地运行
1. 启动本地服务器：
   ```bash
   python3 -m http.server 8000
   ```
2. 浏览器访问：`http://localhost:8000/index.html`

### 基本使用
1. 配置请求URL和方法
2. 添加必要的请求头和参数
3. 设置请求体（如果需要）
4. 点击"发送请求"按钮
5. 查看响应结果

### 高级功能
- 使用环境变量：`{"baseUrl": "https://api.example.com"}`
- 变量替换：`{{baseUrl}}/users`
- 历史记录管理：点击历史项快速加载
- 响应式设计：在各种设备上都有良好体验

## 调试和维护

### 常见问题
1. **CORS错误**：确保从本地服务器运行（非file://协议）
2. **JSON格式错误**：检查请求头和体的JSON语法
3. **网络超时**：调整超时设置或检查网络连接
4. **语法高亮失败**：响应内容类型检测问题，已有降级处理

### 开发调试
- 浏览器开发者工具 Console 查看日志
- Network 标签监控HTTP请求
- LocalStorage 查看历史记录存储

## 未来扩展

- [ ] 导入/导出配置
- [ ] 请求集合管理
- [ ] 环境配置切换
- [ ] 响应格式转换
- [ ] 认证头管理
- [ ] GraphQL支持
- [ ] WebSocket测试

## 版本历史

- **v1.1.0**：Bootstrap现代化改造
  - 集成Bootstrap 5框架和Bootstrap Icons
  - 响应式网格布局系统
  - 现代化卡片设计和阴影效果
  - 改进的按钮和表单组件
  - 增强的视觉反馈和动画效果
  - 更好的移动端适配

- **v1.0.0**：基础API调试功能
  - HTTP请求发送和响应显示
  - 历史记录管理
  - 语法高亮支持
  - 响应式UI设计

## 许可证

MIT License# soloman
