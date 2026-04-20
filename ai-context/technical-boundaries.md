# Technical Boundaries

## 禁止项目
- Node.js
- npm/yarn/pnpm
- Vite/Webpack/Rollup
- Electron
- Service Worker作为核心依赖

## 谨慎引入
- IndexedDB （需要封装）
- Web Worker （必须可降级）

## 明确接受的限制
- CORS 无法绕过
- 浏览器证书行为不可控