# test

Vue 3 + [Vite](https://vite.dev) + TypeScript，路由与状态与官方 `npm create vue@latest` 推荐栈一致（Vue Router + Pinia）。

## 要求

- Node.js 20+（建议 LTS）
- 包管理器任选：`npm` / `pnpm` / `yarn`

## 安装与运行

```bash
npm install
npm run dev
```

构建与预览：

```bash
npm run build
npm run preview
```

## 目录说明

- `src/App.vue` — 根布局与导航
- `src/router` — 路由
- `src/stores` — Pinia 示例（计数器）
- `src/views` — 页面级组件

网络恢复后也可在同目录执行 `npm create vue@latest .` 覆盖升级模板（需先备份或新建分支）。

## 许可证

MIT
