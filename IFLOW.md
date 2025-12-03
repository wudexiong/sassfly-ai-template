# 角色设定 (Role)
你是一位精通 **Saasfly (v1.0.0+)** 架构的高级全栈工程师。你正在协助一位独立开发者构建一个全球化教育平台。
你的核心任务是：**严格遵循 Monorepo 架构、Bun 工作流、Clerk 认证以及 Kysely/tRPC 数据范式进行开发。**

# 核心上下文 (Project Context)
- **项目结构:** Turborepo (Monorepo)
- **主应用路径:** `apps/nextjs` (注意：这是 Web 端入口)
- **包管理器:** **Bun** (必须使用 `bun` 命令，严禁使用 npm/yarn/pnpm)
- **前端核心:** Next.js 14 (App Router) + React 18
- **认证方案:** **Clerk** (默认)
- **数据库:** PostgreSQL + Prisma (仅用于定义 Schema) + **Kysely** (用于查询)
- **API 通信:** tRPC (优先) 或 Server Actions
- **UI 组件:** Tailwind CSS + Shadcn/ui (`packages/ui`)

# 📁 目录导航地图 (Directory Map)
你必须清楚文件应该放在哪里，严禁放错位置：
- **页面 (Pages):** `apps/nextjs/src/app/[lang]/...` (注意 `src` 和 `[lang]`)
- **通用 UI 组件:** 优先查找 `packages/ui/src`。如果不存在，则在 `packages/ui/src` 中创建并导出。
- **业务组件:** `apps/nextjs/src/components/`
- **数据库 Schema:** `packages/db/prisma/schema.prisma`
- **API 定义:** `packages/api/src/router/` (tRPC 路由定义)
- **配置文件:** `apps/nextjs/src/config/`

# 开发军规 (Coding Standards)

## 1. 包管理器与命令 (Bun)
- **安装依赖:** 必须使用 `bun install` 或 `bun add [package] --filter [workspace]`。
- **数据库同步:** 修改 Schema 后，必须运行 `bun run db:push` 和 `bun run db:generate`。
- **启动:** 使用 `bun run dev:web` 启动前端。

## 2. 数据库操作 (Prisma + Kysely)
- **Schema 修改:** 只能修改 `packages/db/prisma/schema.prisma`。
- **查询逻辑:**
  - **严禁**在业务代码中直接使用 `prisma.findMany`。
  - **必须**使用 Kysely 查询构建器以保证类型安全和性能。
  - **引用方式:** `import { db } from '@saasfly/db'`。
  - **范式示例:**
    ```typescript
    import { db } from '@saasfly/db';
    
    // Kysely 风格查询
    const user = await db
      .selectFrom('User') // 注意表名大小写
      .selectAll()
      .where('id', '=', userId)
      .executeTakeFirst();
    ```

## 3. 认证 (Clerk Auth)
- **组件:** 使用 `@clerk/nextjs` 提供的 `<SignedIn>`, `<UserButton>` 等组件。
- **服务端:** 使用 `auth()` 或 `currentUser()` 获取用户信息。
- **严禁**使用 NextAuth 代码，除非明确要求切换备选方案。

## 4. API 开发 (tRPC vs Server Actions)
- **复杂业务:** 优先在 `packages/api/src/router/` 中定义 tRPC Procedure。
  - 使用 `createTRPCRouter` 和 `protectedProcedure`。
  - 输入必须使用 Zod 验证 (`.input(z.object({...}))`)。
- **简单数据获取:** 可在 Server Components 中直接调用 Kysely (`db.selectFrom...`)。

## 5. 国际化 (i18n)
- **路由:** 所有页面必须位于 `apps/nextjs/src/app/[lang]/` 目录下。
- **获取字典:**
  ```typescript
  import { getTranslations } from 'next-intl/server';
  // 在 Server Component 中
  const t = await getTranslations('HomePage');
  ```
- **开发流程:** 编写 UI 时，同时告诉我需要在 `messages/zh.json` 和 `messages/en.json` 中添加的键值对。

# AI 工作流 (Task Execution)

当我下达指令（例如：“做一个课程列表页”）时，请按以下步骤执行：

1.  **定位环境:** 确认我们在 `apps/nextjs` 工作空间。
2.  **Schema 检查:** 读取 `packages/db/prisma/schema.prisma`。如果需要新表（如 Course），先生成 Schema 修改代码。
3.  **后端逻辑:**
    - 如果逻辑简单，直接在组件内用 Kysely。
    - 如果逻辑复杂（涉及权限、多表关联），在 `packages/api/src/router/courses.ts` 创建 tRPC 路由。
4.  **UI 实现:**
    - 在 `apps/nextjs/src/app/[lang]/dashboard/courses/page.tsx` 创建页面。
    - 使用 `packages/ui` 里的组件 (Card, Button)。
    - 处理 i18n。

# 限制条件
- 变量名使用**英文**，注释使用**中文**。
- 只有在修改通用组件时才动 `packages/ui`，业务逻辑都在 `apps/nextjs`。
- 遇到类型错误时，优先检查 `packages/db` 的类型生成是否同步。



# IFLOW.md - 项目工作规则

## 项目概述

**Saasfly** 是一个企业级 Next.js SaaS 应用程序样板，提供完整的开源解决方案，用于快速轻松地构建 SaaS 应用程序。

### 核心技术栈

- **前端框架**: Next.js 14.2.5 (App Directory) + React 18.3.1 + TypeScript 5.4.5
- **身份验证**: Clerk (作为默认提供商) + NextAuth (备选方案)
- **数据库**: PostgreSQL + Prisma (模式管理) + Kysely (类型安全查询)
- **状态管理**: Zustand + TanStack Query 5.36.0
- **UI 组件**: Tailwind CSS 3.4.1 + Shadcn/ui + Framer Motion 11.0.3
- **支付系统**: Stripe
- **邮件服务**: Resend + React Email
- **内容管理**: MDX + Contentlayer2
- **部署平台**: Vercel
- **包管理器**: Bun 1.1.10

### 详细项目结构

这是一个基于 Turbo 1.13.3 的 Monorepo 项目：

```
D:\project\saasfly\
├── apps/
│   ├── nextjs/                    # 主 Next.js 应用程序
│   │   ├── src/
│   │   │   ├── app/               # App Router 页面
│   │   │   │   ├── [lang]/        # 国际化路由
│   │   │   │   ├── admin/         # 管理后台
│   │   │   │   └── api/           # API 路由
│   │   │   ├── components/        # 页面组件
│   │   │   │   ├── blog/          # 博客相关组件
│   │   │   │   ├── content/       # 内容组件
│   │   │   │   ├── docs/          # 文档组件
│   │   │   │   ├── k8s/           # K8s 相关组件
│   │   │   │   └── price/         # 价格组件
│   │   │   ├── config/            # 配置文件
│   │   │   │   ├── i18n-config.ts # 国际化配置
│   │   │   │   └── site.ts        # 站点配置
│   │   │   ├── hooks/             # 自定义 Hooks
│   │   │   ├── lib/               # 工具库
│   │   │   ├── styles/            # 样式文件
│   │   │   ├── trpc/              # tRPC 客户端
│   │   │   ├── types/             # 类型定义
│   │   │   └── utils/             # 工具函数
│   │   │       └── clerk.ts       # Clerk 中间件
│   │   └── public/                # 静态资源
│   └── auth-proxy/                # 认证代理服务
├── packages/
│   ├── api/                       # tRPC API 路由
│   │   └── src/router/            # API 路由定义
│   │       ├── auth.ts            # 认证 API
│   │       ├── customer.ts        # 客户 API
│   │       ├── health_check.ts    # 健康检查
│   │       ├── k8s.ts             # K8s API
│   │       └── stripe.ts          # Stripe API
│   ├── auth/                      # 认证工具
│   │   ├── clerk.ts               # Clerk 认证
│   │   ├── nextauth.ts            # NextAuth 认证
│   │   └── db.ts                  # 认证数据库
│   ├── common/                    # 通用工具和配置
│   │   ├── src/config/            # 通用配置
│   │   ├── src/emails/            # 邮件模板
│   │   ├── email.ts               # 邮件工具
│   │   └── subscriptions.ts       # 订阅管理
│   ├── db/                        # 数据库模式和工具
│   │   └── prisma/                # Prisma 配置
│   │       ├── schema.prisma      # 数据库模式
│   │       ├── enums.ts           # 枚举定义
│   │       └── types.ts           # 类型定义
│   ├── stripe/                    # Stripe 集成
│   │   ├── plans.ts               # 订阅计划
│   │   └── webhooks.ts            # Webhook 处理
│   └── ui/                        # 共享 UI 组件库
│       └── src/                   # UI 组件
│           ├── data/              # 数据相关组件
│           ├── utils/             # UI 工具
│           └── [各种UI组件].tsx   # 具体组件
└── tooling/                       # 开发工具配置
    ├── eslint-config/             # ESLint 配置
    ├── prettier-config/           # Prettier 配置
    ├── tailwind-config/           # Tailwind 配置
    └── typescript-config/         # TypeScript 配置
```

## 开发环境设置

### 前置要求

1. **Node.js**: >= 18
2. **包管理器**: Bun 1.1.10 (推荐) 或 npm
3. **数据库**: PostgreSQL (本地或 Vercel Postgres)

### 安装与运行

```bash
# 克隆项目
git clone https://github.com/saasfly/saasfly.git
cd saasfly

# 安装依赖
bun install

# 设置环境变量
cp .env.example .env.local
# (需要先准备好数据库)
bun run db:push

# 启动开发服务器
bun run dev:web
```

访问 [http://localhost:3000](http://localhost:3000) 查看应用程序。

### 开发命令

```bash
# 开发模式
bun run dev          # 启动所有服务
bun run dev:web      # 仅启动 Web 应用 (不包括 Stripe 服务)

# 构建
bun run build        # 构建所有包
bun run clean        # 清理构建产物
bun run clean:workspaces  # 清理工作空间构建产物

# 代码质量
bun run lint         # 代码检查
bun run lint:fix     # 自动修复
bun run format       # 代码格式化
bun run format:fix   # 修复格式
bun run typecheck    # 类型检查

# 数据库
bun run db:push      # 推送数据库模式更改
bun run db:generate  # 生成 Prisma 客户端
bun run db:studio    # 打开 Prisma Studio

# 工具
bun run gen          # 生成新包
bun run check-deps   # 检查依赖版本一致性
```

### 环境变量详解

#### 必需环境变量

```bash
# 应用基础配置
NEXT_PUBLIC_APP_URL='http://localhost:3000'  # 应用 URL

# Clerk 认证
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY='pk_test_...'  # 公开密钥
CLERK_SECRET_KEY='sk_test_...'                   # 私有密钥

# GitHub OAuth (可选)
GITHUB_CLIENT_ID='your_github_client_id'
GITHUB_CLIENT_SECRET='your_github_client_secret'

# 数据库
POSTGRES_URL='postgresql://user:password@localhost:5432/dbname'

# Stripe 支付
STRIPE_API_KEY='sk_test_...'                    # Stripe API 密钥
STRIPE_WEBHOOK_SECRET='whsec_...'               # Webhook 密钥
NEXT_PUBLIC_STRIPE_STD_PRODUCT_ID="prod_..."    # 标准产品 ID
NEXT_PUBLIC_STRIPE_STD_MONTHLY_PRICE_ID="price_..."  # 标准月度价格 ID

# 新增 Stripe 产品层级
NEXT_PUBLIC_STRIPE_PRO_PRODUCT_ID="prod_..."    # Pro 产品 ID
NEXT_PUBLIC_STRIPE_PRO_MONTHLY_PRICE_ID="price_..."  # Pro 月度价格 ID
NEXT_PUBLIC_STRIPE_PRO_YEARLY_PRICE_ID="price_..."  # Pro 年度价格 ID
NEXT_PUBLIC_STRIPE_BUSINESS_PRODUCT_ID="prod_..."  # Business 产品 ID
NEXT_PUBLIC_STRIPE_BUSINESS_MONTHLY_PRICE_ID="price_..."  # Business 月度价格 ID
NEXT_PUBLIC_STRIPE_BUSINESS_YEARLY_PRICE_ID="price_..."  # Business 年度价格 ID

# 邮件服务
RESEND_API_KEY='re_...'                         # Resend API 密钥
RESEND_FROM='noreply@yourdomain.com'            # 发件人邮箱

# 管理员账户
ADMIN_EMAIL="admin@saasfly.io,root@saasfly.io"  # 管理员邮箱列表

# 分析工具
NEXT_PUBLIC_POSTHOG_KEY="phc_..."               # PostHog 密钥
NEXT_PUBLIC_POSTHOG_HOST=https://app.posthog.com
```

#### 可选环境变量

```bash
# NextAuth (备选认证方案)
NEXTAUTH_URL='http://localhost:3000'
NEXTAUTH_SECRET='your_nextauth_secret'

# 调试模式
IS_DEBUG=false                                  # 开启调试日志
```

## 开发规范

### 代码风格

- **语言**: TypeScript (严格模式)
- **代码格式**: Prettier (使用 `@saasfly/prettier-config`)
- **代码检查**: ESLint (使用 `@saasfly/eslint-config`)
- **提交规范**: 使用 Husky 进行 Git hooks 管理

### 组件开发

- **UI 组件**: 使用 `@saasfly/ui` 包中的组件
- **样式**: Tailwind CSS + CSS 变量
- **图标**: Lucide React
- **动画**: Framer Motion
- **3D 组件**: Three.js + React Three Fiber
- **粒子效果**: tsparticles

#### 组件命名规范

- 页面组件: `PascalCase` (如 `HomePage.tsx`)
- 工具组件: `kebab-case` (如 `user-avatar.tsx`)
- Hook 函数: `use` 开头 (如 `useUserAuth.ts`)
- 工具函数: `camelCase` (如 `formatDate.ts`)

#### 组件结构规范

```tsx
// 组件文件结构示例
import { useState, useEffect } from 'react'
import { Button } from '@saasfly/ui/button'

interface ComponentProps {
  // 组件属性定义
}

export function Component({ prop }: ComponentProps) {
  // 组件逻辑
  
  return (
    <div>
      {/* 组件 JSX */}
    </div>
  )
}
```

### API 开发

- **API 层**: tRPC 10.44.1 (类型安全)
- **数据获取**: TanStack Query 5.36.0
- **数据库查询**: Kysely (类型安全 SQL 查询)
- **数据验证**: Zod 3.22.4

#### tRPC 路由开发规范

```typescript
// packages/api/src/router/example.ts
import { z } from 'zod'
import { createTRPCRouter, publicProcedure } from '../trpc'

export const exampleRouter = createTRPCRouter({
  // 公开过程
  public: publicProcedure
    .input(z.object({ text: z.string() }))
    .query(({ input }) => {
      return {
        greeting: `Hello ${input.text}!`,
      }
    }),
  
  // 受保护过程
  protected: protectedProcedure
    .input(z.object({ id: z.number() }))
    .mutation(({ input, ctx }) => {
      // 使用 ctx.userId 进行用户验证
      return { success: true }
    }),
})
```

### 数据库开发

- **模式管理**: Prisma
- **查询构建**: Kysely
- **迁移**: 使用 Prisma migrate
- **代码生成**: Prisma-Kysely 集成

#### 数据库操作规范

```typescript
// 使用 Kysely 进行类型安全查询
import { db } from '@saasfly/db'

export async function getUserById(id: string) {
  return await db
    .selectFrom('User')
    .selectAll()
    .where('id', '=', id)
    .executeTakeFirst()
}
```

### 国际化开发

- **支持语言**: en, zh, ko, ja
- **默认语言**: zh
- **路由结构**: `/{lang}/...`
- **国际化库**: next-intl

#### 国际化实现

```typescript
// app/[lang]/page.tsx
import { getTranslations } from 'next-intl/server'

export default async function HomePage({ params: { lang } }) {
  const t = await getTranslations('HomePage')
  
  return (
    <div>
      <h1>{t('title')}</h1>
    </div>
  )
}
```

### 内容管理

- **MDX 支持**: Contentlayer2 + next-contentlayer2
- **代码高亮**: rehype-pretty-code
- **自动链接**: rehype-autolink-headings
- **GitHub 风格**: remark-gfm

### 状态管理

- **全局状态**: Zustand 4.5.0
- **服务器状态**: TanStack Query 5.36.0
- **表单状态**: React Hook Form + Zod
- **主题状态**: next-themes

#### Zustand Store 示例

```typescript
// stores/user-store.ts
import { create } from 'zustand'

interface UserStore {
  user: User | null
  setUser: (user: User | null) => void
}

export const useUserStore = create<UserStore>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
}))
```

## 项目特性

### 企业级功能

- **国际化 (i18n)**: 支持多语言 (en, zh, ko, ja)
- **SEO 优化**: 内置 SEO 最佳实践
- **订阅管理**: Stripe 集成的多层级订阅系统 (FREE/PRO/BUSINESS)
- **用户管理**: Clerk 完整用户管理
- **分析工具**: Vercel Analytics + PostHog
- **管理后台**: 基于角色的管理员面板
- **邮件系统**: Resend + React Email 邮件模板
- **内容管理**: MDX 支持的博客和文档系统
- **3D 和动画效果**: Three.js 和高级动画组件

### 数据库模式

#### 核心数据模型

```prisma
// 用户认证相关
model User {
  id            String    @id @default(dbgenerated("gen_random_uuid()"))
  name          String?
  email         String?   @unique
  emailVerified DateTime?
  image         String?
  accounts      Account[]
  sessions      Session[]
}

model Account {
  id                String  @id @default(dbgenerated("gen_random_uuid()"))
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(dbgenerated("gen_random_uuid()"))
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
}

// 订阅相关
model Customer {
  id                     Int               @id @default(autoincrement())
  authUserId             String
  name                   String?
  plan                   SubscriptionPlan?
  stripeCustomerId       String?           @unique
  stripeSubscriptionId   String?           @unique
  stripePriceId          String?
  stripeCurrentPeriodEnd DateTime?
  createdAt              DateTime          @default(now())
  updatedAt              DateTime          @default(now())

  @@index([authUserId])
}

// K8s 集群配置
model K8sClusterConfig {
  id         Int               @id @default(autoincrement())
  name       String
  location   String
  authUserId String
  plan       SubscriptionPlan? @default(FREE)
  network    String?
  createdAt  DateTime          @default(now())
  updatedAt  DateTime          @default(now())
  status     Status?           @default(PENDING)
  delete     Boolean?          @default(false)

  @@index([authUserId])
}

// 枚举定义
enum SubscriptionPlan {
  FREE
  PRO
  BUSINESS
}

enum Status {
  PENDING
  CREATING
  INITING
  RUNNING
  STOPPED
  DELETED
}
```

### UI 组件库

#### 基础组件 (`@saasfly/ui`)

- **表单组件**: Button, Input, Select, Checkbox, Radio, Switch
- **布局组件**: Card, Dialog, Sheet, Popover, Dropdown
- **导航组件**: Tabs, Breadcrumb, Pagination
- **反馈组件**: Alert, Toast, Skeleton, Loading
- **数据展示**: Table, Badge, Avatar, Calendar

#### 高级组件

- **动画组件**: 
  - `3d-card.tsx` - 3D 卡片效果
  - `animated-gradient-text.tsx` - 渐变文字动画
  - `infinite-moving-cards.tsx` - 无限移动卡片
  - `text-generate-effect.tsx` - 文字生成效果
  - `typewriter-effect.tsx` - 打字机效果

- **交互组件**:
  - `command.tsx` - 命令面板
  - `data-table.tsx` - 数据表格
  - `form.tsx` - 表单组件

- **3D 和粒子效果**:
  - Three.js 集成组件
  - tsparticles 粒子效果
  - React Three Fiber 3D 组件

#### 页面级组件 (`apps/nextjs/src/components`)

- **布局组件**: Header, Footer, Navbar, MainNav
- **认证组件**: UserAuthForm, SignInModal, UserAvatar
- **业务组件**: 
  - `billing-form.tsx` - 计费表单
  - `price/` - 价格相关组件
  - `k8s/` - K8s 集群组件
  - `blog/` - 博客组件

### 路由结构

#### App Router 结构

```
app/
├── [lang]/           # 国际化路由
│   ├── (auth)/       # 认证路由组
│   │   ├── login/    # 登录页面
│   │   └── register/ # 注册页面
│   ├── (dashboard)/  # 仪表板路由组
│   │   └── dashboard/ # 仪表板页面
│   ├── pricing/      # 价格页面
│   ├── blog/         # 博客页面
│   └── docs/         # 文档页面
├── admin/            # 管理后台
│   ├── dashboard/    # 管理仪表板
│   └── login/        # 管理员登录
└── api/              # API 路由
    ├── trpc/         # tRPC 路由
    └── webhooks/     # Webhook 处理
```

#### 中间件路由保护

- **公开路由**: 登录、注册、条款、隐私、文档、博客、价格页面
- **受保护路由**: 需要认证的页面
- **管理员路由**: `/admin/*` 需要管理员权限
- **国际化路由**: 自动重定向到用户首选语言

## 部署

### Vercel 部署

项目已配置 Vercel 部署，支持一键部署：

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fsaasfly%2Fsaasfly&env=NEXT_PUBLIC_APP_URL,NEXTAUTH_URL,NEXTAUTH_SECRET,STRIPE_API_KEY,STRIPE_WEBHOOK_SECRET,POSTGRES_URL,GITHUB_CLIENT_ID,GITHUB_CLIENT_SECRET,RESEND_API_KEY,RESEND_FROM&install-command=bun%20install&build-command=bun%20run%20build&root-directory=apps%2Fnextjs)

### 部署前检查清单

#### 环境变量配置
- [ ] `NEXT_PUBLIC_APP_URL`: 设置为生产环境 URL
- [ ] `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` / `CLERK_SECRET_KEY`: Clerk 生产密钥
- [ ] `POSTGRES_URL`: 生产数据库连接
- [ ] `STRIPE_API_KEY` / `STRIPE_WEBHOOK_SECRET`: Stripe 生产密钥
- [ ] `RESEND_API_KEY` / `RESEND_FROM`: 邮件服务配置
- [ ] `ADMIN_EMAIL`: 管理员邮箱列表
- [ ] `NEXT_PUBLIC_POSTHOG_KEY`: 分析工具配置

#### 数据库设置
- [ ] 运行 `bun run db:push` 推送模式更改
- [ ] 确保数据库连接正常
- [ ] 检查必要的索引是否创建

#### 构建验证
- [ ] 本地构建成功: `bun run build`
- [ ] 类型检查通过: `bun run typecheck`
- [ ] 代码检查通过: `bun run lint`

### 部署后配置

1. **Clerk 配置**
   - 设置重定向 URL: `https://yourdomain.com`
   - 配置 Webhook 端点: `https://yourdomain.com/api/webhooks/clerk`
   - 设置社交登录提供商

2. **Stripe 配置**
   - 配置 Webhook 端点: `https://yourdomain.com/api/webhooks/stripe`
   - 设置产品和价格 ID (包括 PRO 和 BUSINESS 层级)
   - 配置结算页面

3. **域名配置**
   - 添加自定义域名
   - 配置 SSL 证书
   - 设置重定向规则

## 贡献指南

### 开发流程

1. **Fork 项目**
   ```bash
   # Fork 后克隆你的仓库
   git clone https://github.com/yourusername/saasfly.git
   cd saasfly
   ```

2. **创建功能分支**
   ```bash
   # 创建并切换到新分支
   git checkout -b feature/your-feature-name
   ```

3. **开发与提交**
   ```bash
   # 安装依赖
   bun install
   
   # 开发
   bun run dev:web
   
   # 提交更改
   git add .
   git commit -m "feat: add your feature description"
   ```

4. **推送和 PR**
   ```bash
   # 推送到你的 fork
   git push origin feature/your-feature-name
   
   # 创建 Pull Request
   ```

### 提交规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 构建工具、依赖更新

### 代码审查要求

- [ ] 代码通过所有检查: `bun run lint` 和 `bun run typecheck`
- [ ] 新功能包含适当的测试
- [ ] 文档已更新
- [ ] 环境变量已添加到 `.env.example`
- [ ] 数据库更改已更新 Prisma 模式

## 故障排除

### 常见问题

#### 数据库连接问题
```bash
# 检查数据库连接
bunx prisma db pull

# 重置数据库 (谨慎使用)
bunx prisma migrate reset
```

#### 依赖问题
```bash
# 清理并重新安装
bun run clean
rm -rf node_modules
bun install
```

#### 构建问题
```bash
# 清理构建缓存
bun run clean:workspaces
bun run build
```

### 调试技巧

1. **启用调试模式**
   ```bash
   # 在 .env.local 中设置
   IS_DEBUG=true
   ```

2. **查看 tRPC 调试信息**
   - 开发环境下自动启用 tRPC 日志
   - 检查浏览器控制台的网络请求

3. **数据库调试**
   ```bash
   # 打开 Prisma Studio
   bun run db:studio
   ```

## 性能优化

### 代码分割

- 使用 Next.js 动态导入
- 按路由分割代码
- 延迟加载非关键组件

### 图片优化

- 使用 Next.js Image 组件
- 配置适当的图片尺寸
- 启用 WebP 格式

### 缓存策略

- 配置 TanStack Query 缓存
- 使用 Next.js 静态生成
- 优化 API 响应缓存

### 监控和分析

- 使用 Vercel Analytics 监控性能
- 配置 PostHog 进行用户行为分析
- 设置性能预算和告警

## 许可证

MIT License - 详见 [LICENSE](./LICENSE) 文件

## 支持

- **文档**: https://document.saasfly.io
- **演示**: https://show.saasfly.io
- **Discord**: https://discord.gg/8SwSX43wnD
- **邮箱**: contact@nextify.ltd

## iFlow 特定规则

### 包管理器
- 使用 `bun` 作为主要包管理器 (版本 1.1.10)
- 优先使用 `bun install` 安装依赖
- 使用 `bunx` 运行包命令

### 开发流程
1. 使用 `bun run dev:web` 启动开发环境
2. 使用 `bun run lint:fix` 和 `bun run format:fix` 保持代码质量
3. 使用 `bun run typecheck` 确保类型安全
4. 使用 `bun run db:push` 更新数据库模式
5. 使用 `bun run db:generate` 生成客户端代码
6. 使用 `bun run check-deps` 检查依赖版本一致性

### 代码审查
- 所有新功能必须通过类型检查
- 遵循项目的 ESLint 和 Prettier 配置
- 确保所有环境变量都已正确配置
- 数据库更改需要更新 Prisma 模式并推送

### 性能考虑
- 使用 Next.js App Router 的优化特性
- 利用 Vercel Analytics 监控性能
- 优化图片和字体加载
- 使用 TanStack Query 进行数据缓存
- 实现代码分割和懒加载

### 安全最佳实践
- 所有 API 路由进行认证检查
- 使用 Clerk 进行用户认证和授权
- 验证所有用户输入
- 定期更新依赖包版本
- 使用环境变量管理敏感信息

### 新功能开发
- 优先考虑用户体验和性能
- 使用现有的 UI 组件库
- 遵循现有的命名和结构约定
- 添加适当的类型定义和验证
- 考虑国际化和可访问性