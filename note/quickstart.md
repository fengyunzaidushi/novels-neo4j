# MVP 快速启动指南

> 基于 supastarter-nextjs 的 MVP 开发模板
> 从 GitHub Template 到本地运行，预计耗时 **10~15 分钟**

---

## 前置条件

| 工具 | 要求 |
|---|---|
| Node.js | >= 20 |
| pnpm | >= 10（`npm i -g pnpm`）|
| PostgreSQL | 本地已安装并运行，用户名/密码 `postgres/postgres` |

---

## 第一步：从 GitHub Template 创建项目

1. 打开模板仓库，点击 **"Use this template"** → **"Create a new repository"**
2. 填写仓库名，点击创建
3. 在本地 clone 新仓库：

```bash
git clone https://github.com/<你的用户名>/<新仓库名>.git
cd <新仓库名>
```

---

## 第二步：创建数据库

用 psql 或 Navicat 连接本地 PostgreSQL，创建数据库：

```sql
CREATE DATABASE supastarter;
```

如果 `psql` 不在 PATH，通常位于：
```
C:\Program Files\PostgreSQL\<版本号>\bin\psql.exe
```

---

## 第三步：配置环境变量

### 3.1 根目录 `.env`（给数据库脚本用）

在项目根目录创建 `.env` 文件：

```bash
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/supastarter
```

### 3.2 `apps/saas/.env.local`（给 Next.js 应用用）

在 `apps/saas/` 目录下创建 `.env.local` 文件：

```bash
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/supastarter
NEXT_PUBLIC_SAAS_URL=http://localhost:3002
BETTER_AUTH_SECRET=dev-secret-for-mvp-only

# (可选) AI 功能配置，支持自定义 Base URL
OPENAI_API_KEY="sk-..."
OPENAI_BASE_URL="https://api.openai.com/v1"
```

> **注意**：`apps/saas` 端口设置为 `3002`（避免与常见开发服务冲突）。
> 如需中文界面，可在 URL 后加 `?locale=zh-CN`。

---

## 第四步：安装依赖

在项目根目录执行（只需运行一次，会安装所有子包的依赖）：

```bash
pnpm install
```

---

## 第五步：初始化数据库

```bash
# 生成 Prisma Client 代码（必须，否则应用报错）
pnpm --filter @repo/database generate

# 把 Schema 推送到数据库（创建所有表）
pnpm --filter @repo/database push
```

完成后用 Navicat 可以看到数据库里已经有了所有业务表。

---

## 第六步：启动应用

```bash
pnpm --filter saas dev
```

访问 `http://localhost:3002` 。

---

## 第七步：创建第一个账号

1. 访问 `http://localhost:3002/signup`
2. 填写邮箱和密码（密码至少 8 位）注册
3. 用 Navicat 执行 SQL 跳过邮箱验证：

```sql
UPDATE "user" SET "emailVerified" = true WHERE email = '你注册的邮箱';
```

4. 访问 `http://localhost:3002/login` 登录

---

## 常用命令速查

```bash
# 启动 saas 应用（主应用，端口 3002）
pnpm --filter saas dev

# 启动 marketing 站（落地页，端口 3001）
pnpm --filter marketing dev

# 重新推送数据库 Schema（修改 schema.prisma 后执行）
pnpm --filter @repo/database push

# 重新生成 Prisma Client（修改 schema.prisma 后执行）
pnpm --filter @repo/database generate
```

---

## 架构说明

```
项目根目录/
├── apps/
│   ├── saas/          → 主应用（localhost:3002）需要登录
│   └── marketing/     → 落地页（localhost:3001）公开访问
├── packages/
│   ├── auth/          → 认证模块（better-auth）
│   ├── database/      → 数据库（Prisma + PostgreSQL）
│   ├── ui/            → UI 组件库（shadcn/radix）
│   ├── payments/      → 支付模块（MVP 阶段可忽略）
│   ├── mail/          → 邮件模块（MVP 阶段可忽略）
│   ├── storage/       → 文件存储（MVP 阶段可忽略）
│   └── ai/            → AI 功能（MVP 阶段可忽略）
├── openspec/          → AI 辅助开发记录（变更文档）
└── .agent/            → AI 工具 skills & workflows
```

---

## MVP 阶段可忽略的配置

以下环境变量在 MVP 阶段**不需要配置**，留空即可：

- 支付：`STRIPE_*`、`LEMONSQUEEZY_*` 等（`requireActiveSubscription` 默认为 `false`）
- 邮件：`MAIL_HOST`、`RESEND_API_KEY` 等
- 存储：`S3_*`（头像上传）
- 社交登录：`GITHUB_CLIENT_ID`、`GOOGLE_CLIENT_ID` 等
- AI：`OPENAI_API_KEY`
- 分析：`NEXT_PUBLIC_PIRSCH_CODE` 等

---

## 常见问题

**Q: 启动报 `DATABASE_URL is not set`**
→ 检查 `apps/saas/.env.local` 是否存在，Next.js 只读应用目录的 `.env` 文件

**Q: 登录报 403**
→ 邮箱未验证，用 Navicat 执行 `UPDATE "user" SET "emailVerified" = true WHERE email = '...'`

**Q: 端口 3002 已被占用**
→ 修改 `apps/saas/package.json` 里的 `"dev": "next dev --port 3002"` 改为其他端口，同步更新 `NEXT_PUBLIC_SAAS_URL`

**Q: 浏览器登录页面报 `insertBefore` 错误**
→ 浏览器密码管理插件冲突，使用无痕窗口登录即可
