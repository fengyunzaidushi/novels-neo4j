## 1. 实现认证绕过逻辑（已还原）

- [x] 1.1 在 `apps/saas/modules/auth/lib/server.ts` 的 `getSession` 函数中添加 mock session bypass 代码块
- [x] 1.2 确保 bypass 条件为 `NODE_ENV === "development"` AND `SKIP_AUTH === "true"` 双重判断
- [x] 1.3 mock session 包含 `user.onboardingComplete: true` 跳过 onboarding 重定向
- [x] 1.4 **已还原** - bypass 代码已移除，改用真实用户登录方案

## 2. 环境变量配置

- [x] 2.1 在根目录 `.env.local` 中添加 `SKIP_AUTH=true` 以激活开发绕过模式
- [x] 2.2 在 `.env.local.example` 中添加注释说明此变量（可选，方便其他开发者）
- [x] 2.3 在 `apps/saas/.env.local` 中添加 `DATABASE_URL`、`BETTER_AUTH_SECRET`（Next.js 只读应用目录的 .env）

## 3. 创建真实开发用户（替代 mock session 方案）

- [x] 3.1 通过 `/signup` 页面注册真实账号（`POST /api/auth/sign-up/email 200`）
- [ ] 3.2 完成 onboarding 流程（如有）
- [ ] 3.3 确认可以正常登录并访问已认证页面

## 4. 上线前清理

- [x] 4.1 删除 `apps/saas/modules/auth/lib/server.ts` 中的 bypass 代码块（已还原）
- [x] 4.2 还原 `apps/saas/app/(authenticated)/layout.tsx` 中 `listPurchases` 的条件判断（已还原）
- [ ] 4.3 确认 `apps/saas/.env.local` 中没有 `SKIP_AUTH=true`
