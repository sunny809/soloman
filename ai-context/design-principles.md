# Design Principles

## 1. Zero Install First
任何功能如果需要：
- 桌面安装
- 浏览器插件
- Node.js
则默认否决

## 2. Plain Data Over Magic
- 优先可序列化的JSON
- 避免隐藏状态
- 避免隐式副作用

## 3. Browser Native Priority
有限顺序
1. 原生Web API
2. 简单polyfill
3. 明确放弃