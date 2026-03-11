## Why

在 MVP 快速开发阶段，每次开发调试都需要先登录，严重拖慢迭代效率。通过引入开发环境专用的认证绕过机制，让开发者无需登录即可直接访问所有已认证页面。

## What Changes

- 在 `apps/saas/modules/auth/lib/server.ts` 的 `getSession` 函数中注入 mock session 逻辑
- 通过 `SKIP_AUTH=true` 环境变量控制开关，只在 `NODE_ENV=development` 时生效
- mock session 包含虚拟用户信息（`dev@example.com`），且 `onboardingComplete: true` 跳过引导流程
- 生产环境完全不受影响

## Capabilities

### New Capabilities

- `dev-auth-bypass`: 开发环境认证绕过能力，通过环境变量 `SKIP_AUTH=true` 激活，返回 mock session 使所有认证守卫通过

### Modified Capabilities

（无需求层面的变更）

## Impact

- **影响文件**: `apps/saas/modules/auth/lib/server.ts`
- **影响范围**: 所有调用 `getSession()` 的页面和 layout（约 12 处调用点，一次修改全部覆盖）
- **环境依赖**: 新增 `.env.local` 环境变量 `SKIP_AUTH=true`
- **安全风险**: 仅 development 模式生效，无生产安全风险
- **恢复方式**: 删除 `SKIP_AUTH=true` 或移除对应代码块即可完全恢复
