## Context

本项目是一个基于 Next.js 的 SaaS 模板（supastarter），使用 `better-auth` 处理认证。所有已认证页面的入口 layout（`app/(authenticated)/layout.tsx`）调用 `getSession()` 判断用户是否登录，未登录时强制跳转到 `/login`。

在 MVP 阶段，频繁的登录流程严重影响开发速度。`getSession` 函数在 `modules/auth/lib/server.ts` 中集中定义，所有调用点共用同一个实现。

## Goals / Non-Goals

**Goals:**
- 允许开发者通过单一环境变量 `SKIP_AUTH=true` 跳过登录，直接访问所有已认证页面
- 改动最小化：只修改一个文件（`server.ts`），覆盖所有调用点
- 生产环境绝对安全：bypass 逻辑有双重保护（`NODE_ENV === "development"` AND `SKIP_AUTH === "true"`）

**Non-Goals:**
- 不修改 API 路由的认证逻辑（只影响 Server Component 层的 `getSession`）
- 不永久移除认证系统
- 不影响客户端 session 状态管理

## Decisions

### 决策 1：在 `getSession` 函数中注入，而非修改各个 layout

**选择**：修改 `modules/auth/lib/server.ts` 中的 `getSession` 函数。

**原因**：`getSession` 是单一来源，所有 layout 和页面都调用它。若在各个 layout 分别修改，需改动 12+ 处，恢复时也需逐一还原，风险更高。

**替代方案**：在 `app/(authenticated)/layout.tsx` 中注释掉 `redirect`。缺点是只能解决入口 layout，内层 page 级别的 `getSession` 调用仍会有问题。

### 决策 2：使用独立环境变量 `SKIP_AUTH` 而非复用 `NODE_ENV`

**选择**：`process.env.SKIP_AUTH === "true"` + `process.env.NODE_ENV === "development"` 双重判断。

**原因**：`NODE_ENV=development` 不足以区分意图（开发环境也可能需要测试真实登录流程）。独立变量给开发者明确的控制权，默认不激活。

## Risks / Trade-offs

- **[风险] mock session 字段不完整** → mock 对象包含了所有 layout 和 page 实际用到的字段，用 `as any` 规避 TypeScript 严格类型检查
- **[风险] IDE 显示 `process` 类型错误** → tsconfig 的 `lib` 未包含 node 类型，属于 IDE 误报，不影响 Next.js 实际编译运行
- **[权衡] bypass 只覆盖 Server Component 的 `getSession`，不覆盖 API 路由** → MVP 阶段 API 路由可暂时不受影响，后续按需扩展
