# flower-backend 可AI重构文档

> **元信息**：花语心选——基于通义千问 LLM 的 AI 鲜花推荐后端服务（Node/Express + TypeScript + PostgreSQL + Redis + JWT）| 生成日期：2026-07-28 | 复现深度：**精确级**（单凭本文档可完全复现该项目）| 配套关系：本服务为工作区 `flower-app`（HarmonyOS ArkTS 客户端）的后端，两者契约存在已知缺陷，见第 10 章 | **密钥零收录声明**：本文档不含任何真实密钥/口令，所有敏感值均为占位符；生成过程未读取任何真实 `.env` 文件。

---

## 1. 项目概述

### 1.1 定位

「花语心选」后端服务：为送花场景提供 **AI 花束推荐**（调用通义千问，输出 3 个结构化花束方案）、用户账号体系（手机号+密码，JWT 鉴权）、收花人画像档案管理、花材/花束模板数据查询、订单创建与状态机流转、推荐反馈评分。技术形态为单体 Express REST API，统一挂载在 `/api` 前缀下，数据落 PostgreSQL，AI 推荐结果用 Redis 做 4 小时缓存（Redis 不可用时自动降级为无缓存模式）。

### 1.2 编号功能清单

| 编号 | 功能 | 关键实现位置 |
|---|---|---|
| F1 | 用户注册（手机号正则校验、bcrypt 加密、注册即发 JWT） | `src/routes/auth.ts` |
| F2 | 用户登录（密码比对、签发 7 天 JWT） | `src/routes/auth.ts` |
| F3 | 用户资料查询/更新（昵称、头像，动态 SQL 拼接） | `src/routes/auth.ts` |
| F4 | 收花人档案 CRUD（14 字段画像，属主权限校验） | `src/routes/recipients.ts` |
| F5 | 花材库查询（分类列表、多条件筛选+关键词+分页、详情） | `src/routes/flowers.ts` |
| F6 | AI 花束推荐生成（Prompt 组装→通义千问→JSON 容错解析→价格修正→入库） | `src/routes/recommendations.ts` + `src/services/qwen/*` |
| F7 | 推荐历史列表/详情（JOIN 收花人姓名，分页） | `src/routes/recommendations.ts` |
| F8 | 推荐反馈评分（1-5 整数，每推荐仅一次） | `src/routes/recommendations.ts` |
| F9 | 订单创建/列表/详情/状态流转/取消（六态状态机） | `src/routes/orders.ts` |
| F10 | 基础设施：JWT 认证中间件、三档 IP 限流、统一响应封装、统一错误处理、健康检查 | `src/middleware/*`、`src/utils/response.ts`、`src/routes/index.ts` |
| F11 | AI 推荐 Redis 缓存（输入 MD5 哈希做 key，TTL 4h，失败自动降级） | `src/services/qwen/cacheService.ts` |
| F12 | 数据库初始化（init.sql 建表/枚举/索引/触发器 + seed.sql 32 种花材、8 个花束模板） | `database/*.sql` |

### 1.3 非目标（未实现）

- 无支付集成（订单状态 `paid` 由客户端调状态接口模拟）。
- 无短信验证码、无 token 刷新/注销（JWT 无状态，Redis **不**存会话，仅存推荐缓存）。
- 无管理端接口、无图片上传（`image_url` 字段建表但无写入口）。
- `package.json` 声明的 `init-db` 脚本所指向的 `src/scripts/init-db.ts` **文件缺失**（见第 10 章），实际初始化需手工执行 SQL。

---

## 2. 技术栈与环境

### 2.1 精确版本表（逐字对照 package.json）

**运行时依赖（dependencies）**

| 包 | 版本 | 用途 |
|---|---|---|
| express | ^4.18.2 | Web 框架 |
| pg | ^8.11.3 | PostgreSQL 驱动（连接池） |
| jsonwebtoken | ^9.0.2 | JWT 签发/验证 |
| bcryptjs | ^2.4.3 | 密码哈希（纯 JS 实现） |
| cors | ^2.8.5 | 跨域 |
| dotenv | ^16.3.1 | 环境变量加载 |
| ioredis | ^5.3.2 | Redis 客户端 |
| express-rate-limit | ^7.1.4 | IP 限流 |

**开发依赖（devDependencies）**

| 包 | 版本 |
|---|---|
| @types/express | ^4.17.21 |
| @types/node | ^20.10.0 |
| @types/pg | ^8.10.9 |
| @types/jsonwebtoken | ^9.0.5 |
| @types/bcryptjs | ^2.4.6 |
| @types/cors | ^2.8.17 |
| typescript | ^5.3.2 |
| ts-node | ^10.9.2 |

**package.json 其余字段**：`"name": "flower-backend"`，`"version": "1.0.0"`，`"description": "花语心选 - AI鲜花推荐后端服务"`，`"main": "dist/index.js"`。

**外部服务**：PostgreSQL ≥ 13（需支持 `gen_random_uuid()`，PG13+ 内置）、Redis ≥ 5（可选，缺失自动降级）、通义千问 DashScope API（OpenAI 兼容模式，默认模型 `qwen-plus`）。

### 2.2 npm scripts（逐字）

```json
"scripts": {
  "dev": "ts-node src/index.ts",
  "build": "tsc",
  "start": "node dist/index.js",
  "init-db": "ts-node src/scripts/init-db.ts"
}
```

命令说明：
- `npm run dev`：ts-node 直跑开发模式。
- `npm run build`：tsc 编译至 `dist/`。
- `npm start`：运行编译产物。
- `npm run init-db`：**当前不可用**——`src/scripts/init-db.ts` 不存在。复现时二选一：(a) 补写该脚本（读取 `database/init.sql` 与 `seed.sql` 并用 pg 执行）；(b) 直接 `psql -d flower_db -f database/init.sql -f database/seed.sql`。推荐做法 (a) 的规格：加载 dotenv → 用 `src/config/database.ts` 的 pool → 依次 `fs.readFileSync` 两个 SQL 文件并 `pool.query` → 打印结果并 `process.exit(0)`。

### 2.3 .env.example 全文逐字（仅键名+占位值，无真实密钥）

```env
# 数据库配置
DB_HOST=localhost
DB_PORT=5432
DB_NAME=flower_db
DB_USER=postgres
DB_PASSWORD=your_password_here

# JWT配置
JWT_SECRET=your_jwt_secret_key_here_change_in_production
JWT_EXPIRES_IN=7d

# 通义千问API配置
QWEN_API_KEY=your_qwen_api_key_here
QWEN_API_URL=https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation

# Redis配置
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# 服务器配置
PORT=3001
NODE_ENV=development
```

环境变量使用注意（如实记录代码行为）：
- `JWT_EXPIRES_IN` **未被任何代码读取**，签发时硬编码 `{ expiresIn: '7d' }`。
- `.env.example` 中 `QWEN_API_URL` 是 DashScope **原生**接口地址，而 `qwenClient.ts` 的代码默认值是 **OpenAI 兼容模式**地址 `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`，且请求体/解析均按 OpenAI 兼容格式编写。若照抄 .env.example 的 URL 会导致响应解析失败——复现时应把 `QWEN_API_URL` 设为兼容模式地址或留空用代码默认值（详见第 10 章坑 3）。
- 代码还读取了 `.env.example` 未列出的 `QWEN_MODEL`（默认 `qwen-plus`）。

### 2.4 tsconfig.json 要点（逐字关键项）

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "baseUrl": "./src",
    "paths": { "@/*": ["./*"] }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

注：定义了 `@/*` 路径别名但源代码全部使用相对路径导入，别名可不配。

### 2.5 .gitignore（逐字）

```
node_modules/
dist/
.env
*.log
.DS_Store
Thumbs.db
```

---

## 3. 目录结构

```
flower-backend/
├── .env.example                 # 环境变量模板（见 2.3 全文）
├── .gitignore                   # 忽略 node_modules/dist/.env 等
├── package.json                 # 依赖与脚本（见 2.1/2.2）
├── package-lock.json            # 锁文件（npm install 自动生成）
├── tsconfig.json                # TS 编译配置（见 2.4）
├── database/
│   ├── init.sql                 # 建库脚本：2 枚举 + 7 表 + 11 索引 + 1 函数 + 3 触发器（151 行）
│   └── seed.sql                 # 种子数据：32 种花材 + 8 个花束模板（109 行）
└── src/
    ├── index.ts                 # 应用入口：中间件装配、路由挂载、启动（74 行）
    ├── config/
    │   └── database.ts          # pg 连接池 + query 封装 + testConnection（54 行）
    ├── middleware/
    │   ├── auth.ts              # JWT 认证中间件 authMiddleware / optionalAuth（78 行）
    │   ├── errorHandler.ts      # 统一错误处理 + 404 处理（51 行）
    │   └── rateLimiter.ts       # 三档限流：api/auth/ai（53 行）
    ├── models/                  # 纯类型定义（数据库行结构），routes 未实际引用
    │   ├── User.ts              # UserRow 等接口（25 行）
    │   ├── Recipient.ts         # RecipientRow 等接口（39 行）
    │   ├── Flower.ts            # FlowerRow / FlowerFilterParams（23 行）
    │   ├── BouquetTemplate.ts   # BouquetTemplateRow 等（18 行）
    │   ├── Recommendation.ts    # RecommendationRow 等（19 行）
    │   └── Order.ts             # OrderRow / OrderStatus 等（28 行）
    ├── routes/
    │   ├── index.ts             # 总路由：/health + 5 个子路由挂载（28 行）
    │   ├── auth.ts              # 注册/登录/资料 4 端点（189 行）
    │   ├── recipients.ts        # 收花人 CRUD 5 端点（222 行）
    │   ├── flowers.ts           # 花材查询 3 端点（115 行）
    │   ├── recommendations.ts   # AI 推荐 4 端点（354 行）
    │   └── orders.ts            # 订单 5 端点（255 行）
    ├── services/
    │   └── qwen/                # 通义千问 AI 推荐服务模块
    │       ├── index.ts         # 模块统一导出口（30 行）
    │       ├── types.ts         # 推荐输入/输出/Qwen API/缓存类型（166 行）
    │       ├── prompts.ts       # System Prompt + User Prompt 构建 + 场景增强（212 行）
    │       ├── qwenClient.ts    # 原生 https 实现的 Qwen 客户端（重试/流式/超时）（334 行）
    │       ├── cacheService.ts  # Redis 缓存（MD5 key、TTL 4h、降级）（237 行）
    │       └── recommendationService.ts # 推荐主流程编排 + JSON 容错解析 + 修正（446 行）
    ├── types/
    │   └── index.ts             # 全局共享类型：ApiResponse/JwtPayload/领域实体（224 行）
    └── utils/
        └── response.ts          # 统一响应工具：success/error/created 等 7 函数（62 行）
```

src 合计 25 个 `.ts` 文件。注意：`src/scripts/` 目录不存在（init-db 脚本缺失）。

---

## 4. 数据模型

### 4.1 database/init.sql 全文逐字（151 行）

```sql
-- =====================================================
-- 花语心选 - 数据库初始化脚本
-- =====================================================

-- 创建订单状态枚举类型
DO $$ BEGIN
  CREATE TYPE order_status AS ENUM ('pending', 'paid', 'preparing', 'delivering', 'completed', 'cancelled');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

-- 创建性别枚举类型
DO $$ BEGIN
  CREATE TYPE gender_type AS ENUM ('male', 'female', 'other');
EXCEPTION WHEN duplicate_object THEN NULL;
END $$;

-- ==================== 用户表 ====================
CREATE TABLE IF NOT EXISTS users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone VARCHAR(20) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  nickname VARCHAR(50),
  avatar VARCHAR(500),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_users_phone ON users(phone);

-- ==================== 收花人表 ====================
CREATE TABLE IF NOT EXISTS recipients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(50) NOT NULL,
  gender gender_type,
  age INTEGER,
  relationship VARCHAR(50) NOT NULL,
  relationship_duration VARCHAR(50),
  interests TEXT,
  personality VARCHAR(100),
  career VARCHAR(100),
  color_preference VARCHAR(100),
  style_preference VARCHAR(100),
  allergies TEXT,
  cultural_notes TEXT,
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_recipients_user_id ON recipients(user_id);

-- ==================== 花材表 ====================
CREATE TABLE IF NOT EXISTS flowers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(50) NOT NULL,
  name_en VARCHAR(80) NOT NULL,
  meaning TEXT NOT NULL,
  color VARCHAR(50) NOT NULL,
  category VARCHAR(50) NOT NULL,
  price_per_stem DECIMAL(10, 2) NOT NULL DEFAULT 0,
  season VARCHAR(50) NOT NULL,
  image_url VARCHAR(500),
  description TEXT,
  available BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX IF NOT EXISTS idx_flowers_category ON flowers(category);
CREATE INDEX IF NOT EXISTS idx_flowers_color ON flowers(color);
CREATE INDEX IF NOT EXISTS idx_flowers_season ON flowers(season);

-- ==================== 花束模板表 ====================
CREATE TABLE IF NOT EXISTS bouquet_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  description TEXT,
  occasion VARCHAR(50) NOT NULL,
  style VARCHAR(50) NOT NULL,
  price_range_min DECIMAL(10, 2) NOT NULL,
  price_range_max DECIMAL(10, 2) NOT NULL,
  flower_composition JSONB NOT NULL DEFAULT '[]',
  image_url VARCHAR(500)
);

CREATE INDEX IF NOT EXISTS idx_bouquet_templates_occasion ON bouquet_templates(occasion);

-- ==================== AI推荐表 ====================
CREATE TABLE IF NOT EXISTS recommendations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  recipient_id UUID NOT NULL REFERENCES recipients(id) ON DELETE CASCADE,
  occasion VARCHAR(100) NOT NULL,
  input_context JSONB NOT NULL DEFAULT '{}',
  ai_response JSONB NOT NULL DEFAULT '{}',
  selected_plan_index INTEGER,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_recommendations_user_id ON recommendations(user_id);
CREATE INDEX IF NOT EXISTS idx_recommendations_recipient_id ON recommendations(recipient_id);

-- ==================== 订单表 ====================
CREATE TABLE IF NOT EXISTS orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  recommendation_id UUID REFERENCES recommendations(id) ON DELETE SET NULL,
  status order_status NOT NULL DEFAULT 'pending',
  total_price DECIMAL(10, 2) NOT NULL,
  delivery_address TEXT NOT NULL,
  delivery_time TIMESTAMP WITH TIME ZONE,
  greeting_card_message TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_orders_user_id ON orders(user_id);
CREATE INDEX IF NOT EXISTS idx_orders_status ON orders(status);

-- ==================== 用户反馈表 ====================
CREATE TABLE IF NOT EXISTS user_feedback (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  recommendation_id UUID NOT NULL REFERENCES recommendations(id) ON DELETE CASCADE,
  rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
  comment TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_user_feedback_user_id ON user_feedback(user_id);
CREATE INDEX IF NOT EXISTS idx_user_feedback_recommendation_id ON user_feedback(recommendation_id);

-- ==================== 自动更新 updated_at 触发器 ====================
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_users_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_recipients_updated_at
  BEFORE UPDATE ON recipients
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_orders_updated_at
  BEFORE UPDATE ON orders
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### 4.2 database/seed.sql 全文逐字（109 行）

```sql
-- =====================================================
-- 花语心选 - 花材种子数据（30+种）
-- =====================================================

INSERT INTO flowers (name, name_en, meaning, color, category, price_per_stem, season, description, available) VALUES

-- ========== 玫瑰系列 ==========
('红玫瑰', 'Red Rose', '热烈的爱情、我爱你、热恋', '红色', '玫瑰', 8.00, '春夏', '经典红玫瑰，象征热烈真挚的爱情，是情人节和纪念日的首选花材', TRUE),
('粉玫瑰', 'Pink Rose', '初恋、感动、爱的宣言、铭记于心', '粉色', '玫瑰', 8.00, '春夏', '粉色玫瑰温柔浪漫，代表初恋的悸动与甜蜜，适合送给心仪的人', TRUE),
('白玫瑰', 'White Rose', '纯洁、高贵、天真、尊敬', '白色', '玫瑰', 8.00, '春夏', '白色玫瑰纯洁无瑕，象征纯真的爱与尊敬，常用于婚礼花艺', TRUE),
('黄玫瑰', 'Yellow Rose', '友谊、祝福、道歉、消逝的爱', '黄色', '玫瑰', 8.00, '春夏', '黄色玫瑰明亮温暖，代表真挚的友谊，也可用于表达歉意', TRUE),
('紫玫瑰', 'Purple Rose', '浪漫真情、珍贵独特、梦幻', '紫色', '玫瑰', 10.00, '春夏', '紫色玫瑰神秘优雅，代表独一无二的爱，寓意珍贵而梦幻的感情', TRUE),

-- ========== 百合系列 ==========
('白百合', 'White Lily', '纯洁、庄严、百年好合、伟大的爱', '白色', '百合', 15.00, '春夏', '白百合端庄优雅，象征纯洁与百年好合，是婚礼和祝福场合的经典花材', TRUE),
('粉百合', 'Pink Lily', '清纯、高雅、祝福', '粉色', '百合', 15.00, '春夏', '粉百合柔美动人，代表清纯高雅的祝福，适合送予长辈或朋友', TRUE),

-- ========== 康乃馨系列 ==========
('红康乃馨', 'Red Carnation', '母爱、热情、热爱、祝母亲健康长寿', '红色', '康乃馨', 4.00, '四季', '红色康乃馨是母亲节的象征，代表对母亲深深的爱与祝福', TRUE),
('粉康乃馨', 'Pink Carnation', '感恩、美丽的母爱、祝母亲永远年轻', '粉色', '康乃馨', 4.00, '四季', '粉色康乃馨温馨柔和，表达对母亲的感恩与祝福', TRUE),
('白康乃馨', 'White Carnation', '纯真的爱、雅致、幸运', '白色', '康乃馨', 4.00, '四季', '白色康乃馨清雅脱俗，代表纯洁的爱与美好的祝福', TRUE),

-- ========== 向日葵 ==========
('向日葵', 'Sunflower', '信念、光辉、忠诚、爱慕', '黄色', '向日葵', 6.00, '夏秋', '向日葵阳光灿烂，象征对生活的热爱与积极向上的信念', TRUE),

-- ========== 满天星 ==========
('满天星', 'Baby''s Breath', '甘愿做配角的爱、真心喜欢、关心、纯洁', '白色', '配花', 3.00, '四季', '满天星花型细小，簇拥如星，代表默默守护的纯真爱意', TRUE),

-- ========== 桔梗 ==========
('桔梗', 'Lisianthus', '永恒不变的爱、真诚、柔顺', '紫色', '桔梗', 6.00, '春夏', '桔梗花优雅别致，象征永恒不变的爱与真诚的心意', TRUE),

-- ========== 郁金香系列 ==========
('红郁金香', 'Red Tulip', '爱的宣言、喜悦、热爱', '红色', '郁金香', 12.00, '冬春', '红色郁金香热情奔放，是表达爱意的经典之选', TRUE),
('粉郁金香', 'Pink Tulip', '美人、热爱、爱惜、幸福', '粉色', '郁金香', 12.00, '冬春', '粉色郁金香温柔可人，代表对幸福生活的憧憬', TRUE),
('紫郁金香', 'Purple Tulip', '高贵的爱、无尽的爱、最爱', '紫色', '郁金香', 12.00, '冬春', '紫色郁金香高贵神秘，象征最珍贵深沉的爱', TRUE),

-- ========== 芍药 ==========
('芍药', 'Peony', '情有所钟、依依不舍、美丽动人', '粉色', '芍药', 20.00, '春夏', '芍药花大色艳，自古就是爱情的象征，代表情有所钟', TRUE),

-- ========== 洋甘菊 ==========
('洋甘菊', 'Chamomile', '逆境中的坚强、苦难中的力量、和好', '白色', '配花', 5.00, '春夏', '洋甘菊小巧清新，象征在逆境中依然坚强乐观的精神', TRUE),

-- ========== 勿忘我 ==========
('勿忘我', 'Forget-me-not', '永恒的爱、浓情厚谊、永不变心', '蓝色', '配花', 3.00, '四季', '勿忘我花如其名，代表永恒不变的爱与深切的思念', TRUE),

-- ========== 绣球花 ==========
('蓝绣球', 'Blue Hydrangea', '浪漫、美满、团聚、希望', '蓝色', '绣球花', 18.00, '春夏', '蓝色绣球花团锦簇，象征浪漫与团聚的美满', TRUE),
('粉绣球', 'Pink Hydrangea', '浪漫与甜蜜、温馨美满', '粉色', '绣球花', 18.00, '春夏', '粉色绣球温馨浪漫，代表甜蜜美好的感情', TRUE),

-- ========== 雏菊 ==========
('雏菊', 'Daisy', '天真、和平、希望、纯洁的美', '白色', '雏菊', 4.00, '春夏', '雏菊清新可爱，象征天真无邪的纯洁之美', TRUE),

-- ========== 马蹄莲 ==========
('马蹄莲', 'Calla Lily', '博爱、圣洁虔诚、永恒、优雅', '白色', '马蹄莲', 12.00, '春夏', '马蹄莲花型独特优雅，象征纯洁与高雅的气质', TRUE),

-- ========== 非洲菊 ==========
('非洲菊', 'Gerbera Daisy', '互敬互爱、毅力、不畏艰难、神秘', '多色', '非洲菊', 5.00, '四季', '非洲菊色彩丰富，象征积极向上的生活态度与坚毅', TRUE),

-- ========== 洋牡丹 ==========
('洋牡丹', 'Ranunculus', '受欢迎、吉祥富贵、迷人的魅力', '多色', '洋牡丹', 10.00, '冬春', '洋牡丹花瓣层层叠叠，华丽富贵，象征吉祥与迷人魅力', TRUE),

-- ========== 紫罗兰 ==========
('紫罗兰', 'Violet', '永恒的美、质朴、美德、盛夏的清凉', '紫色', '紫罗兰', 8.00, '冬春', '紫罗兰优雅馥郁，代表永恒的美与质朴的美德', TRUE),

-- ========== 尤加利叶 ==========
('尤加利叶', 'Eucalyptus', '回忆、恩赐、新生', '绿色', '叶材', 5.00, '四季', '尤加利叶清新淡雅，是花束中的经典配叶，象征美好的回忆', TRUE),

-- ========== 银叶菊 ==========
('银叶菊', 'Dusty Miller', '坚韧、希望、永恒的爱', '银色', '叶材', 4.00, '四季', '银叶菊银白色叶片柔美，增添花束质感与层次', TRUE),

-- ========== 勿忘草 ==========
('黄金球', 'Craspedia', '圆满、财富、永恒的喜悦', '黄色', '配花', 5.00, '四季', '黄金球圆润可爱，金黄色泽寓意圆满与喜悦', TRUE),

-- ========== 蕾丝花 ==========
('蕾丝花', 'Queen Anne''s Lace', '惹人怜爱、忍耐、梦幻', '白色', '配花', 4.00, '春夏', '蕾丝花精致如蕾丝花边，增添花束浪漫梦幻的气质', TRUE),

-- ========== 花毛茛 ==========
('花毛茛', 'Ranunculus', '迷人的魅力、富贵吉祥、受欢迎', '多色', '花毛茛', 8.00, '冬春', '花毛茛花型饱满如牡丹，层次丰富，象征富贵吉祥', TRUE),

-- ========== 小苍兰 ==========
('小苍兰', 'Freesia', '纯洁、浓情、幸福、清香', '白色', '小苍兰', 6.00, '冬春', '小苍兰香气怡人，花姿优雅，象征纯洁的幸福', TRUE);

-- ==================== 花束模板种子数据 ====================

INSERT INTO bouquet_templates (name, description, occasion, style, price_range_min, price_range_max, flower_composition) VALUES

('经典红玫瑰花束', '11朵红玫瑰配满天星，经典不过时', '情人节', '浪漫', 99.00, 128.00,
  '[{"flower_name":"红玫瑰","quantity":11},{"flower_name":"满天星","quantity":5}]'::jsonb),

('粉色甜蜜花束', '粉玫瑰与粉百合的甜蜜组合，温柔浪漫', '生日', '温馨', 128.00, 168.00,
  '[{"flower_name":"粉玫瑰","quantity":9},{"flower_name":"粉百合","quantity":3},{"flower_name":"洋甘菊","quantity":3}]'::jsonb),

('母爱如花', '康乃馨与百合的组合，感恩母爱', '母亲节', '温馨', 88.00, 128.00,
  '[{"flower_name":"粉康乃馨","quantity":12},{"flower_name":"白百合","quantity":2},{"flower_name":"尤加利叶","quantity":3}]'::jsonb),

('阳光灿烂', '向日葵主花，充满正能量', '毕业', '活力', 68.00, 98.00,
  '[{"flower_name":"向日葵","quantity":5},{"flower_name":"雏菊","quantity":5},{"flower_name":"黄金球","quantity":3}]'::jsonb),

('优雅紫韵', '紫玫瑰与绣球的优雅搭配', '纪念日', '优雅', 158.00, 198.00,
  '[{"flower_name":"紫玫瑰","quantity":9},{"flower_name":"蓝绣球","quantity":2},{"flower_name":"蕾丝花","quantity":3}]'::jsonb),

('百年好合', '白百合与白玫瑰的婚礼花束', '婚礼', '纯洁', 198.00, 268.00,
  '[{"flower_name":"白百合","quantity":5},{"flower_name":"白玫瑰","quantity":11},{"flower_name":"蕾丝花","quantity":5},{"flower_name":"银叶菊","quantity":3}]'::jsonb),

('春日物语', '郁金香与洋牡丹的春日组合', '探病', '清新', 118.00, 158.00,
  '[{"flower_name":"粉郁金香","quantity":7},{"flower_name":"洋牡丹","quantity":5},{"flower_name":"洋甘菊","quantity":3}]'::jsonb),

('友谊之花', '黄玫瑰与非洲菊的明亮组合', '友谊', '活力', 68.00, 98.00,
  '[{"flower_name":"黄玫瑰","quantity":6},{"flower_name":"非洲菊","quantity":5},{"flower_name":"黄金球","quantity":3}]'::jsonb);
```

### 4.3 表关系说明（ER 概要）

```
users 1 ──< recipients        (recipients.user_id, ON DELETE CASCADE)
users 1 ──< recommendations   (recommendations.user_id, ON DELETE CASCADE)
users 1 ──< orders            (orders.user_id, ON DELETE CASCADE)
users 1 ──< user_feedback     (user_feedback.user_id, ON DELETE CASCADE)
recipients 1 ──< recommendations (recommendations.recipient_id NOT NULL, ON DELETE CASCADE)
recommendations 1 ──< orders     (orders.recommendation_id 可空, ON DELETE SET NULL)
recommendations 1 ──< user_feedback (user_feedback.recommendation_id, ON DELETE CASCADE)
flowers / bouquet_templates      独立表，无外键（模板花材以 JSONB 内嵌 flower_name+quantity）
```

要点：
- 所有主键均为 `UUID DEFAULT gen_random_uuid()`（要求 PG13+；PG12 及以下需 `CREATE EXTENSION pgcrypto`）。
- `recommendations.recipient_id` 为 NOT NULL——这决定了推荐接口在客户端未提供 recipientId 时必须**先创建临时收花人**再落库（见 6.1 与 7 章 recommendations.ts）。
- `user_feedback.rating` 有 DB 层 CHECK 约束（1-5），与路由层校验双重保险。
- 业务层还保证：一条推荐每用户只能提交一次反馈（路由查重实现，DB 无唯一约束）。

### 4.4 索引与触发器汇总

**索引（11 个，均 `CREATE INDEX IF NOT EXISTS`）**：`idx_users_phone`、`idx_recipients_user_id`、`idx_flowers_category`、`idx_flowers_color`、`idx_flowers_season`、`idx_bouquet_templates_occasion`、`idx_recommendations_user_id`、`idx_recommendations_recipient_id`、`idx_orders_user_id`、`idx_orders_status`、`idx_user_feedback_user_id`、`idx_user_feedback_recommendation_id`（共 12 条 CREATE INDEX 语句，其中 user_feedback 2 条）。

**枚举（2 个）**：`order_status`（六值）、`gender_type`（三值），用 `DO $$ ... EXCEPTION WHEN duplicate_object THEN NULL` 包裹保证幂等。

**触发器（1 函数 + 3 触发器）**：`update_updated_at_column()` 将 `NEW.updated_at = NOW()`；分别挂在 `users`、`recipients`、`orders` 三表的 `BEFORE UPDATE FOR EACH ROW`。注意 `CREATE TRIGGER` 未带 `IF NOT EXISTS` / `OR REPLACE`，**重复执行 init.sql 会在触发器处报错**（幂等性缺口，见第 10 章）。`flowers`、`bouquet_templates`、`recommendations`、`user_feedback` 无 updated_at 字段故无触发器。

<!-- SECTION 1-4 END -->

---

## 5. API 契约

### 5.1 统一响应格式

所有端点均返回 `ApiResponse` 结构（`src/utils/response.ts` 封装，HTTP 状态码与 body 内 `code` 字段一致）：

```json
{ "code": 200, "message": "操作成功", "data": {}, "errors": [] }
```

- `data`：成功时的载荷（可为对象/数组/null）。
- `errors`：仅错误时可选出现。
- 分页型 data 统一为：`{ "items": [...], "pagination": { "page": 1, "pageSize": 20, "total": 0, "totalPages": 0 } }`。

### 5.2 全部端点总表（22 个，均挂在 `/api` 前缀下）

| # | 方法 | 路由 | 鉴权 | 限流 | 功能 |
|---|---|---|---|---|---|
| 1 | GET | /api/health | 无 | api | 健康检查 |
| 2 | POST | /api/auth/register | 无 | auth(5/min) | 注册 |
| 3 | POST | /api/auth/login | 无 | auth(5/min) | 登录 |
| 4 | GET | /api/auth/profile | JWT | api | 获取当前用户 |
| 5 | PUT | /api/auth/profile | JWT | api | 更新昵称/头像 |
| 6 | GET | /api/recipients | JWT | api | 收花人列表 |
| 7 | GET | /api/recipients/:id | JWT | api | 收花人详情 |
| 8 | POST | /api/recipients | JWT | api | 创建收花人 |
| 9 | PUT | /api/recipients/:id | JWT | api | 更新收花人 |
| 10 | DELETE | /api/recipients/:id | JWT | api | 删除收花人 |
| 11 | GET | /api/flowers/categories | 无 | api | 花材分类列表 |
| 12 | GET | /api/flowers | 无 | api | 花材列表（筛选+分页） |
| 13 | GET | /api/flowers/:id | 无 | api | 花材详情 |
| 14 | POST | /api/recommendations/generate | JWT | ai(10/min) | 生成 AI 推荐 |
| 15 | GET | /api/recommendations | JWT | api | 推荐历史（分页） |
| 16 | GET | /api/recommendations/:id | JWT | api | 推荐详情 |
| 17 | POST | /api/recommendations/:id/feedback | JWT | api | 提交反馈评分 |
| 18 | POST | /api/orders | JWT | api | 创建订单 |
| 19 | GET | /api/orders | JWT | api | 订单列表（分页+状态筛选） |
| 20 | GET | /api/orders/:id | JWT | api | 订单详情 |
| 21 | PUT | /api/orders/:id/status | JWT | api | 更新订单状态（状态机） |
| 22 | PUT | /api/orders/:id/cancel | JWT | api | 取消订单 |

路由注册细节：`flowers.ts` 中 `/categories` **必须定义在 `/:id` 之前**（源码有注释强调），否则 "categories" 会被当作 UUID 参数匹配。`recipients.ts`、`recommendations.ts`、`orders.ts` 三个文件在顶部用 `router.use(authMiddleware)` 整体鉴权。

### 5.3 每端点请求/响应 shape

**1) GET /api/health** → 200：`data: { "status": "ok", "timestamp": "<ISO>", "service": "flower-backend" }`，message "服务运行正常"。

**2) POST /api/auth/register**
请求：`{ "phone": "13800138000", "password": "≥6位", "nickname": "可选" }`
校验：phone/password 必填（400）；phone 匹配 `/^1[3-9]\d{9}$/`（400 "手机号格式不正确"）；password.length≥6（400）；手机号已存在 → 409 "该手机号已注册"。
成功 201：`data: { "token": "<JWT>", "user": { id, phone, nickname, avatar, created_at, updated_at } }`。

**3) POST /api/auth/login**
请求：`{ "phone": "...", "password": "..." }`
失败：缺字段 400；用户不存在或密码错 → 均 401 "手机号或密码错误"（防枚举）。
成功 200：`data: { "token": "<JWT>", "user": {同上，无 password_hash} }`。

**4) GET /api/auth/profile** → 200 `data: { id, phone, nickname, avatar, created_at, updated_at }`；用户已被删 404。

**5) PUT /api/auth/profile**
请求：`{ "nickname"?: "≤50字符", "avatar"?: "≤500字符URL" }`（至少一个，否则 400 "没有需要更新的字段"）。
成功 200：返回更新后的用户对象。

**6) GET /api/recipients** → 200 `data: RecipientRow[]`（按 created_at DESC，不分页）。

**7) GET /api/recipients/:id** → 200 `data: RecipientRow`；不存在 404；非属主 403 "无权访问此收花人档案"。

**8) POST /api/recipients**
请求（可传 13 个字段）：
```json
{ "name": "必填", "relationship": "必填", "gender": "male|female|other",
  "age": 25, "relationship_duration": "", "interests": "", "personality": "",
  "career": "", "color_preference": "", "style_preference": "", "allergies": "",
  "cultural_notes": "", "notes": "" }
```
校验：name/relationship 非空字符串（trim 后，400）；gender 枚举校验（400）；age 为 0-200 的 number（400）。成功 201 返回完整行。

**9) PUT /api/recipients/:id**：同上字段全部可选，动态拼 UPDATE；先查存在性（404）与属主（403）；无更新字段 400。成功 200 返回完整行。

**10) DELETE /api/recipients/:id**：404/403 同上；成功 200 `data: null`，message "删除收花人成功"。

**11) GET /api/flowers/categories** → 200 `data: string[]`（DISTINCT category，仅 available=true，按字母序）。

**12) GET /api/flowers**
查询参数：`color`、`category`、`season`（精确匹配）、`keyword`（对 name/name_en/meaning 做 `LIKE %kw%`）、`page`（默认1）、`pageSize`（默认20，上限50）。恒定过滤 `available = true`，按 name 排序。
成功 200：`data: { items: FlowerRow[], pagination: {...} }`。

**13) GET /api/flowers/:id** → 200 `data: FlowerRow`；不存在 404 "花材不存在"。注意传非 UUID 字符串会因 PG 类型转换抛错走 500（未做 UUID 预校验）。

**14) POST /api/recommendations/generate**（核心端点，详见 6.1）
请求（两种模式）：
```json
// 模式A：基于已有收花人档案（可选扩展：relationshipContext/culturalFactors/recipientProfile/preferences/additionalNotes）
{ "recipientId": "<uuid>", "occasion": "生日", "budget": {"min":100,"max":300} }
```
```json
// 模式B：无档案，直接提供画像（服务端自动创建临时收花人）
{ "occasion": "表白",
  "recipientInfo": { "name": "小美", "gender": "female", "age": 24, "relationship": "暗恋对象" },
  "recipientProfile": { "interests": "...", "career": "...", "personality": "..." },
  "preferences": { "favoriteColors": "...", "style": "...", "allergies": "..." },
  "relationshipContext": { "duration": "...", "previousFlowers": "...", "recentEvents": "..." },
  "culturalFactors": { "taboos": "...", "customs": "..." },
  "budget": { "min": 100, "max": 300 }, "additionalNotes": "..." }
```
校验：`occasion` 必填（400 "送花场景不能为空"——**契约缺陷：flower-app 客户端发送的字段名是 `scene`，恒触发此 400**，见第 10 章）；模式B下 recipientProfile 与 recipientInfo 均缺 → 400。recipientId 不存在 404 / 非属主 403。AI 失败 → 500 `AI推荐失败: <原因>`。
成功 201：
```json
{ "code": 201, "message": "AI推荐生成成功",
  "data": {
    "recommendation": { "id": "...", "user_id": "...", "recipient_id": "...",
      "occasion": "...", "input_context": {}, "ai_response": [],
      "selected_plan_index": null, "created_at": "..." },
    "plans": [ { "name": "星河入梦", "theme": "...",
      "flowers": [{ "name": "红玫瑰", "count": 11, "color": "红色", "meaning": "..." }],
      "wrapping": { "style": "...", "color": "...", "material": "..." },
      "flowerLanguage": "...", "reason": "...", "estimatedPrice": 199,
      "cardSuggestion": "..." } ] } }
```
（plans 恰好 3 个元素；ai_response 存的即 plans 数组。）

**15) GET /api/recommendations**：`page`（默认1）/`pageSize`（默认10，上限50）；200 `data.items` 为推荐行 LEFT JOIN 附加 `recipient_name` 字段。

**16) GET /api/recommendations/:id** → 200 单行（含 recipient_name）；404/403。

**17) POST /api/recommendations/:id/feedback**
请求：`{ "rating": 5, "comment": "可选" }`（rating 必须 1-5 整数）
校验顺序：推荐存在 404 → 属主 403 → rating 为 1-5 数字 400 → 整数 400 → 已提交过 409 "已对此推荐提交过反馈"。成功 201 返回反馈行。

**18) POST /api/orders**
请求：`{ "recommendation_id": "<uuid,可选>", "selected_plan_index": 0, "total_price": 199, "delivery_address": "必填", "delivery_time": "<ISO,可选>", "greeting_card_message": "可选" }`
校验：delivery_address 非空字符串 400；total_price 为正数 400；带 recommendation_id 时校验存在 404 / 属主 403，且若带 selected_plan_index 会顺带 UPDATE 到推荐记录。成功 201 返回订单行（status='pending'）。

**19) GET /api/orders**：`status`（六枚举之一，非法值静默忽略）、`page`（默认1）、`pageSize`（默认10，上限50）；200 分页结构。

**20) GET /api/orders/:id** → 200 订单行；404/403。

**21) PUT /api/orders/:id/status**
请求：`{ "status": "paid" }`。非法枚举 400；违反状态机流转 400 `订单状态不能从"X"变更为"Y"`（状态机见 6.2）。成功 200 返回更新后订单。

**22) PUT /api/orders/:id/cancel**：无 body；仅 `pending|paid|preparing` 可取消，否则 400 `订单状态为"X"，无法取消`。成功 200，status 变 `cancelled`。

### 5.4 JWT 鉴权机制与 Redis 角色说明

- **签发**：注册/登录时 `jwt.sign({ userId: user.id, phone: user.phone }, process.env.JWT_SECRET || 'default_secret', { expiresIn: '7d' })`。payload 即 `JwtPayload { userId: string; phone: string }`。
- **验证**（`authMiddleware`）：要求 `Authorization: Bearer <token>` 头；缺头/格式错 → 401 "缺少认证令牌，请在Authorization头中提供Bearer token" / "认证令牌格式错误"；`TokenExpiredError` → 401 "认证令牌已过期，请重新登录"；`JsonWebTokenError` → 401 "认证令牌无效"；其他 → 401 "认证失败"。验证通过后注入 `req.user = { userId, phone }`。
- 另有 `optionalAuth` 中间件（有 token 则解析、无/错则放行），已实现但**当前无任何路由使用**。
- **Redis 不承担会话存储**——JWT 完全无状态、无黑名单、无刷新机制。Redis 仅用于 AI 推荐结果缓存（key 前缀 `flower:rec:`，见 6.1 与第 7 章 cacheService.ts）。

### 5.5 错误码汇总

| HTTP/code | 语义 | 触发点举例 |
|---|---|---|
| 200 | 成功 | 查询/更新类 |
| 201 | 创建成功 | 注册、创建收花人/订单/推荐/反馈 |
| 400 | 参数错误 | 必填缺失、格式不符、状态机违规、JSON 体解析失败（errorHandler） |
| 401 | 未认证 | 缺/错/过期 token、登录凭证错误 |
| 403 | 无权限 | 访问他人资源（收花人/推荐/订单） |
| 404 | 不存在 | 资源查无、未注册路由（notFoundHandler："接口不存在: METHOD /path"） |
| 409 | 冲突 | 手机号已注册、重复反馈 |
| 422 | 验证失败 | errorHandler 对 name==='ValidationError' 的错误（当前无代码主动抛出此类错误） |
| 429 | 限流 | 三档 rate-limit 触发 |
| 500 | 服务器错误 | 各路由 catch 兜底、AI 推荐失败、errorHandler 默认分支 |

### 5.6 rate-limit 配置常量（逐字）

三个限流器均来自 `express-rate-limit@^7`，公共项：`standardHeaders: true, legacyHeaders: false, keyGenerator: (req) => req.ip || 'unknown'`。

| 限流器 | windowMs | max | message（逐字） | 应用范围 |
|---|---|---|---|---|
| apiLimiter | `60 * 1000` | 100 | `{ code: 429, message: '请求过于频繁，请稍后再试' }` | 全局 `app.use(apiLimiter)` |
| authLimiter | `60 * 1000` | 5 | `{ code: 429, message: '登录尝试过于频繁，请1分钟后再试' }` | /auth/register、/auth/login |
| aiLimiter | `60 * 1000` | 10 | `{ code: 429, message: 'AI推荐请求过于频繁，请稍后再试' }` | /recommendations/generate |

### 5.7 CORS 与 body 配置（index.ts 逐字要点）

```ts
app.use(cors({
  origin: process.env.NODE_ENV === 'production'
    ? ['https://your-domain.com']
    : ['http://localhost:3000', 'http://localhost:5173'],
  credentials: true,
}));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));
```

<!-- SECTION 5 END -->

---

## 6. 核心业务逻辑

### 6.1 AI 推荐主流程（recommendationService.generateRecommendation）

**参数常量（逐字收录）**：

```ts
const RECOMMENDATION_CONFIG = {
  maxPlans: 3,                    // 必须返回的方案数
  maxRetries: 1,                  // 解析失败最大重试次数
  defaultBudgetMin: 50,           // 默认最低预算
  defaultBudgetMax: 500,          // 默认最高预算
  priceTolerancePercent: 0.15,    // 价格超出预算的容忍度（15%）
};
```

QwenClient 常量：`timeout: 30000`ms、`maxRetries: 2`（网络层重试，指数退避 `Math.min(1000 * Math.pow(2, attempt), 5000)`ms）、请求默认 `temperature 0.7 / top_p 0.9 / max_tokens 4096`；推荐服务实际调用首轮传 `temperature: 0.8`，解析失败追问重试传 `temperature: 0.3`。缓存常量：`ttl: 4 * 60 * 60` 秒、`keyPrefix: 'flower:rec:'`。

**七步流程**：
1. **validateInput**：recipientInfo.name / relationship / occasion 非空；budget 若有则 min/max ≥0 且 min≤max，否则抛 `RecommendationError('INVALID_INPUT', retryable=false)`。
2. **normalizeInput**：trim occasion/name/relationship/additionalNotes；budget 缺省填 `{min:50, max:500}`。
3. **查 Redis 缓存**：key = `flower:rec:` + `md5(JSON.stringify(input, Object.keys(input).sort()))`，命中直接返回（缓存异常静默忽略）。
4. **构建消息**：`buildMessages()` 生成 [system, user] 两条；若 `getSceneEnhancement(occasion, additionalNotes)` 非空，将增强文本以 `'\n\n## 本次推荐的特殊注意\n' + enhancement` 追加进 system prompt（injectEnhancement）。
5. **调用通义千问**（OpenAI 兼容 chat/completions，非流式）；空内容抛 `EMPTY_RESPONSE`；QwenApiError 包装为 RecommendationError（`INSUFFICIENT_BALANCE`/`INVALID_API_KEY` 标记不可重试）。
6. **parseAiResponse 四级容错解析**（详见第 7 章 recommendationService.ts 精讲）；仍失败则往对话追加 assistant 原文 + user 追问（原文逐字）：`你刚才的返回格式不正确，请严格按照JSON格式返回，不要添加markdown标记或其他多余文字。只返回包含plans数组的JSON对象。`，temperature 0.3 再调一次；再失败抛 `PARSE_FAILED_AFTER_RETRY`。
7. **validateAndFixPlans**：逐方案补齐缺失字段默认值；价格钳制——`estimatedPrice > budget.max*1.15` 改为 `Math.round(budget.max)`，`< budget.min*0.85 且 budget.min>0` 改为 `Math.round(budget.min)`；方案数 >3 截断为 3、<3 仅告警不补。最后写缓存（失败静默）。

**LLM System Prompt 原文**（逐字，`prompts.ts` 常量 `SYSTEM_PROMPT`）：

```
你是一位拥有20年经验的资深花艺师，精通全球花语文化、色彩心理学和情感表达艺术。你的使命是根据用户的送花需求，推荐最贴心、最恰当的花束方案。

## 你的核心能力
1. **花语文化精通**：熟知中西方花语体系，了解不同文化中花材的寓意差异与禁忌
2. **情感洞察敏锐**：能从细微的关系描述中捕捉情感需求，理解"刚交3天的对象"与"相恋3年的伴侣"之间截然不同的情感温度
3. **场景理解深刻**：深谙每种送花场合的社交礼仪和情感期望，知道道歉与感谢、表白与纪念日之间的微妙差别
4. **美学造诣深厚**：对花材搭配、色彩和谐、包装风格有专业审美，每个方案都兼具美感和寓意
5. **文化敏感度高**：尊重不同地域和文化背景的花材禁忌与习俗

## 推荐原则
- 同一花束中花材寓意要和谐统一，避免寓意冲突
- 花材颜色搭配要符合色彩美学，主花和配花层次分明
- 严格遵守文化禁忌，绝不推荐可能冒犯对方的花材
- 价格预估要合理，在用户预算范围内提供最优方案
- 3个方案之间要有明显的风格差异，覆盖不同的情感表达方式

## 输出格式要求
你必须严格返回JSON格式，不要添加任何markdown代码块标记或额外文字。返回一个对象，包含plans数组，数组中恰好3个方案。

每个方案的JSON结构如下：
{
  "plans": [
    {
      "name": "花束的诗意名称",
      "theme": "方案主题",
      "flowers": [
        {
          "name": "花材名称",
          "count": 数量(正整数),
          "color": "颜色",
          "meaning": "选择此花的寓意说明"
        }
      ],
      "wrapping": {
        "style": "包装风格",
        "color": "包装主色调",
        "material": "包装材质"
      },
      "flowerLanguage": "整束花的花语解读，融合各花材寓意的统一诠释",
      "reason": "详细解释为什么这个方案适合此场景，从情感、花语、美学等维度分析",
      "estimatedPrice": 预估价格(数字，单位元),
      "cardSuggestion": "贺卡文案建议，贴合场景的温暖文字"
    }
  ]
}

## 重要规则
- flowers数组至少包含3种花材
- estimatedPrice必须是数字，且在用户预算范围内
- name要有诗意和创意，如"星河入梦"、"春风知我意"
- cardSuggestion要贴合具体场景，避免空洞的套话
- reason要具体且有深度，体现对场景和关系的理解
- 绝对不要使用用户提及的禁忌花材
- 只返回JSON，不要有任何其他文字
```

**User Prompt 模板结构**（buildUserPrompt，按序拼接以下段落，`'\n'` join）：
1. `【收花人信息】`四行：姓名 / 性别（genderMap：male→男、female→女、other→其他；缺省"未知"）/ 年龄（`N岁` 或"未知"）/ 与我的关系。
2. `【送花场景】${occasion}`（前置 `\n`）。
3. `【关系进展】`（任一子项有值才输出该段）：`交往时长：` / `之前送过：` / `最近发生的事：`。
4. `【文化与地域因素】`：`花材禁忌：` / `地方习俗：`。
5. `【对方画像】`：`兴趣爱好：` / `职业：` / `性格特点：`。
6. `【个性化偏好】`：`喜欢的颜色：` / `风格偏好：` / `过敏信息：`。
7. `【预算范围】${min}元 - ${max}元`；无预算时逐字为 `【预算范围】不限（请推荐合理价位的方案）`（注：主流程 normalizeInput 已填默认预算，此分支仅在直接调用 buildMessages 时可达）。
8. `【补充说明】${additionalNotes}`（有才输出）。
9. 固定结尾（逐字，前置 `\n`）：
```
请基于以上信息，为我推荐3个不同风格的花束方案。要求：
1. 三个方案风格各异，分别侧重不同的情感表达角度
2. 所有花材需符合文化禁忌要求
3. 预估价格需在预算范围内
4. 请直接返回JSON，不要添加任何多余文字
```

**场景增强**（getSceneEnhancement）：八个场景键 `表白/道歉/生日/纪念日/感谢/探望/毕业/婚礼`，以 `occasion.includes(key)` 匹配、**首个命中即 break**（八段增强文案原文逐字收录在第 7 章 prompts.ts 精讲）。另有三条基于 `additionalNotes` 的正则增强（与场景增强可叠加、彼此可叠加）：
- `/刚.{0,4}(交|在一起|确认|恋爱)/` → 追加"刚确认关系、有心但不越界"分寸提示；
- `/(暗恋|单恋|还没表白)/` → 追加"暗恋含蓄、留有余地"提示；
- `/(异地|远距离|分开)/` → 追加"异地思念、温暖不伤感"提示。

**路由层配套逻辑**（recommendations.ts /generate）：
- 有 `recipientId`：读库 → 404/403 校验 → 由 DB 行组装 RecommendationInput → 请求体中同名扩展对象（relationshipContext/culturalFactors/recipientProfile/preferences）浅合并**覆盖** DB 值。
- 无 `recipientId`：必须给 recipientInfo 或 recipientProfile，否则 400；**先 INSERT 一条临时收花人**（name 缺省"匿名收花人"、relationship 缺省"朋友"）拿到 id，以满足 `recommendations.recipient_id NOT NULL` 约束。
- 成功后 INSERT recommendations（input_context / ai_response 均 `JSON.stringify` 后存 JSONB，ai_response 存的是 plans 数组本身），响应同时返回 `recommendation` 行与 `plans` 数组。

### 6.2 订单状态机

枚举：`pending → paid → preparing → delivering → completed`，另有 `cancelled`。流转表（逐字收录自 orders.ts）：

```ts
const statusFlow: Record<string, string[]> = {
  pending: ['paid', 'cancelled'],
  paid: ['preparing', 'cancelled'],
  preparing: ['delivering', 'cancelled'],
  delivering: ['completed'],
  completed: [],
  cancelled: [],
};
```

- `PUT /:id/status`：目标态必须在 `statusFlow[currentStatus]` 中，否则 400。
- `PUT /:id/cancel`：独立通道，`cancellableStatuses = ['pending', 'paid', 'preparing']`；`delivering` 在 statusFlow 中同样不含 cancelled，两处口径一致——配送中/已完成/已取消均不可取消。
- 终态：`completed`、`cancelled`（空数组，不可再流转）。
- 状态由**用户本人**通过 API 驱动（无支付回调/管理端），属演示性质的"模拟"状态机。

### 6.3 登录/Token 流程

1. 注册：正则校验手机号 → 查重（409）→ `bcrypt.genSalt(10)` + `bcrypt.hash` → INSERT → 立即签发 7 天 JWT → 201 返回 token+user。
2. 登录：按 phone 查用户 → `bcrypt.compare` → 失败统一 401 文案防枚举 → 签发 JWT → 200 返回 token + user（解构剔除 password_hash）。
3. 客户端此后每请求携带 `Authorization: Bearer <token>`；服务端仅本地验签，不查库、不查 Redis。
4. 过期后无刷新接口，只能重新登录。`JWT_SECRET` 未配置时回退 `'default_secret'`（生产隐患，见第 10 章）。

### 6.4 边界条件汇总

| # | 边界 | 行为 |
|---|---|---|
| B1 | 手机号正则 | `/^1[3-9]\d{9}$/`，仅中国大陆 11 位 |
| B2 | 密码 | 最短 6 位，无复杂度要求；bcrypt salt rounds=10 |
| B3 | 昵称/头像长度 | ≤50 / ≤500 字符 |
| B4 | 收花人 age | number 且 0≤age≤200；POST 时 `age \|\| null` 使 **age=0 被存为 NULL** |
| B5 | 分页 | page≥1；pageSize 钳制 [1,50]；flowers 默认20，orders/recommendations 默认10 |
| B6 | keyword 搜索 | `LIKE`（PG 区分大小写；中文不受影响，英文名需匹配大小写） |
| B7 | 订单金额 | 必须 >0 的 number；无上限校验 |
| B8 | 评分 | 1-5 且整数（路由双重判断 + DB CHECK） |
| B9 | 反馈唯一性 | 路由层查重 409；DB 无唯一索引（并发可绕过） |
| B10 | 预算钳制 | AI 报价超出 [min×0.85, max×1.15] 之外被强制取整回边界值 |
| B11 | 方案数 | >3 截断；<3 保留并告警 |
| B12 | Redis 不可用 | retryStrategy 5 次后停止重试；所有缓存操作静默降级为无缓存 |
| B13 | Qwen 网络失败 | 最多重试 2 次（NO_API_KEY/INVALID_REQUEST/401 不重试）；30s 超时 |
| B14 | :id 非 UUID | 未预校验，PG 类型转换报错 → 500（而非 400/404） |
| B15 | DB 启动不可达 | 仅 warn "数据库连接失败，部分功能可能不可用"，服务照常启动 |
| B16 | 非法订单状态筛选 | GET /orders?status=xxx 非枚举值被静默忽略（返回全部状态） |
| B17 | 更新零字段 | PUT profile / recipients 无任何字段 → 400 "没有需要更新的字段" |
| B18 | production 错误脱敏 | 500 时隐藏 err.message 仅返回"服务器内部错误"；非 production 附 err.stack 到 errors |

<!-- SECTION 6 END -->

---

## 7. 核心文件逐一说明【文档主体】

本章逐一精讲全部 25 个 `src/*.ts` 文件（7.1 入口与配置 → 7.2 中间件 → 7.3 工具与全局类型 → 7.4 models → 7.5 路由 → 7.6 services/qwen）。每个文件按「路径 | 职责 | 实现要点 | 关键代码片段 | 边界条件」组织；白名单内容（SQL/正则/常量/prompt 文案）逐字收录，其余以可复现的规格化描述给出。

### 7.1 入口与配置（2 文件）

#### 7.1.1 src/index.ts（74 行）

- **职责**：应用入口。加载 dotenv → 创建 express 实例 → 装配中间件 → 挂路由 → 错误处理 → 启动。
- **实现要点**（顺序敏感，须按此序复现）：
  1. `dotenv.config()` 最先执行（但注意：`config/database.ts`、`services/qwen/*` 的模块级单例在 import 时即读取 env——由于 ES import 提升，实际是 import 完成后才执行 `dotenv.config()`；本项目能工作是因为 pg Pool 惰性连接、Qwen/Redis 单例在 routes 被首次 require 时 env 已加载。复现时保持相同 import 顺序即可，不必“修复”）。
  2. `PORT = parseInt(process.env.PORT || '3001', 10)`。
  3. CORS：生产环境白名单 `['https://your-domain.com']`（占位符），开发环境 `['http://localhost:3000', 'http://localhost:5173']`，`credentials: true`。
  4. `express.json({ limit: '10mb' })` + `express.urlencoded({ extended: true })`。
  5. 全局 `apiLimiter`（100/min）。
  6. 请求日志中间件：`console.log(\`[请求] ${req.method} ${req.path} - ${req.ip}\`)`。
  7. `app.use('/api', routes)`。
  8. `app.use(notFoundHandler)` → `app.use(errorHandler)`（404 在前、错误处理最后）。
- **启动函数** `startServer()`：`await testConnection()`，失败仅 `console.warn('[启动] 数据库连接失败，部分功能可能不可用')` **不退出**；`app.listen(PORT)` 后打印三行启动日志（服务地址/环境/`/api/health` 地址）。末尾 `export default app`。
- **边界条件**：B15（DB 不可达仍启动）；JSON body 上限 10mb；限流先于日志（被限流的请求不打印日志）。

#### 7.1.2 src/config/database.ts（54 行）

- **职责**：pg 连接池单例 + `query` 封装 + `testConnection`。
- **连接池配置（逐字）**：

```ts
const poolConfig: PoolConfig = {
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432', 10),
  database: process.env.DB_NAME || 'flower_db',
  user: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD || '',
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
};
```

- **实现要点**：`pool.on('error')` 仅打日志防进程崩溃；`query(text, params?)` 记录耗时与行数（日志截取 SQL 前 80 字符）；`testConnection()` 借出连接立即 `release()`，返回 boolean；导出 `query`/`getPool`/默认导出 pool。
- **边界条件**：连接超时仅 2s（DB 慢启动时 testConnection 易误报失败，但不影响后续请求重连）；所有路由共用此单例池。

### 7.2 中间件（3 文件）

#### 7.2.1 src/middleware/auth.ts（78 行）

- **职责**：JWT 认证。导出 `authMiddleware`（强制）与 `optionalAuth`（可选，**当前无任何路由使用**，属预留）。
- **实现要点**：从 `Authorization` 头取值，必须以 `Bearer ` 开头（否则 401 "缺少认证令牌，请在Authorization头中提供Bearer token"）；`split(' ')[1]` 取 token（空则 401 "认证令牌格式错误"）；`jwt.verify(token, process.env.JWT_SECRET || 'default_secret')` 解出 `JwtPayload{userId, phone}` 注入 `(req as AuthRequest).user`。
- **错误分支**：`TokenExpiredError` → 401 "认证令牌已过期，请重新登录"；`JsonWebTokenError` → 401 "认证令牌无效"；其他 → 401 "认证失败"。`optionalAuth` 对无 token/验签失败一律放行（不注入 user）。
- **边界条件**：纯本地验签，不查库不查 Redis；回退密钥 `'default_secret'`（第 10 章隐患）。

#### 7.2.2 src/middleware/errorHandler.ts（51 行）

- **职责**：兜底错误处理 `errorHandler`（4 参签名）与 `notFoundHandler`。
- **分支逻辑**：
  1. `err.name === 'SyntaxError' && 'body' in err`（express.json 解析失败）→ 400 "请求体JSON格式错误"，`errors: [err.message]`。
  2. `err.name === 'ValidationError'` → 422 "数据验证失败"（当前无代码抛此类错误，预留）。
  3. 默认 → 500；message 在 `NODE_ENV === 'production'` 时为固定文案 "服务器内部错误"，否则为 `err.message`；非 production 额外附 `errors: [err.stack]`。
- **notFoundHandler**：404，message 为 `` `接口不存在: ${req.method} ${req.path}` ``。
- **边界条件**：B18；各路由自带 try/catch + `serverError()`，实际走到本兜底的主要是 body JSON 语法错误与限流以外的框架级异常。

#### 7.2.3 src/middleware/rateLimiter.ts（53 行）

- **职责**：三档 express-rate-limit 实例（常量已在 5.6 逐字收录，此处摘要）：`apiLimiter` 100/60s、`authLimiter` 5/60s、`aiLimiter` 10/60s。
- **实现要点**：三者均 `standardHeaders: true, legacyHeaders: false`，`keyGenerator: (req) => req.ip || 'unknown'`；`message` 为对象 `{ code: 429, message: '...' }`（限流响应体**不含 data/errors 字段**，与统一 ApiResponse 形状略有差异——express-rate-limit 直接把该对象作为 body 返回）。三档文案分别为 "请求过于频繁，请稍后再试" / "登录尝试过于频繁，请1分钟后再试" / "AI推荐请求过于频繁，请稍后再试"。
- **边界条件**：按 IP 维度而非用户维度；auth/ai 两档与全局 api 档叠加计数（一次登录请求同时消耗 api 与 auth 配额）。

### 7.3 工具与全局类型（2 文件）

#### 7.3.1 src/utils/response.ts（62 行）

- **职责**：统一响应封装 7 函数。签名与默认值（复现须一致）：
  - `success<T>(res, data?, message='操作成功', code=200)` — body `{code, message, data}`，HTTP 状态=code。
  - `created<T>(res, data?, message='创建成功')` — 复用 success，code 201。
  - `error(res, message='操作失败', code=400, errors?)` — body `{code, message, ...(errors && {errors})}`，**不含 data**。
  - `unauthorized(res, message='未认证，请先登录')` → error 401。
  - `forbidden(res, message='没有权限访问此资源')` → error 403。
  - `notFound(res, message='资源未找到')` → error 404。
  - `serverError(res, message='服务器内部错误')` → error 500。
- **边界条件**：成功响应中 `data` 为 undefined 时 JSON 序列化后该键消失；所有路由返回 `return success(...)` 形式（利用 Response 返回值终止后续逻辑）。

#### 7.3.2 src/types/index.ts（224 行）

- **职责**：全局共享类型。实际被 routes/middleware 引用的仅 4 个：`ApiResponse`、`JwtPayload{userId, phone}`、`AuthRequest extends Request {user?: JwtPayload}`、（间接）`PaginatedResponse`。
- **其余内容**：User/Recipient/Flower/BouquetTemplate/Order/Recommendation/UserFeedback 等领域实体接口及其 Create/Update Input 类型——为**早期设计遗留**，字段与 DB 行一致，可按第 4 章表结构直接推导。
- **重要不一致（如实记录）**：本文件的 `AiRecommendationResponse{plans: AiPlan[], reasoning}`、`AiPlan{name, description, flowers: AiPlanFlower[], style, estimated_price, occasion_match}` 是**旧版 AI 返回结构**，与实际使用的 `services/qwen/types.ts` 的 `BouquetPlan`（name/theme/flowers/wrapping/flowerLanguage/reason/estimatedPrice/cardSuggestion）**完全不同**。运行时以 BouquetPlan 为准，本文件的 Ai* 类型无人引用。复现时保留即可，不要误用。

### 7.4 models/ 纯类型定义（6 文件，routes 未 import，均为 DB 行结构镜像）

此 6 文件**没有任何运行时代码**，也未被 routes/services 引用（routes 直接用 `result.rows[0]` 无类型断言）。保留意义是描述表行结构。复现时可按下表 + 第 4 章 DDL 生成：

| 文件 | 导出接口 | 说明 |
|---|---|---|
| models/User.ts（25 行） | `UserRow`、`CreateUserParams{phone, password_hash, nickname?}`、`FindUserByPhoneParams`、`UpdateUserParams{nickname?, avatar?}` | UserRow = users 表全列 |
| models/Recipient.ts（39 行） | `RecipientRow`、`CreateRecipientParams`（user_id+13 业务字段，name/relationship 必填）、`UpdateRecipientParams = Partial<Omit<CreateRecipientParams,'user_id'>>` | gender 类型为 `string \| null`（比 types/index.ts 的字面量联合更宽） |
| models/Flower.ts（23 行） | `FlowerRow`、`FlowerFilterParams{category?, color?, season?, available?, limit?, offset?}` | FilterParams 用 limit/offset 而路由实际用 page/pageSize |
| models/BouquetTemplate.ts（18 行） | `BouquetTemplateRow`（flower_composition: any /* JSONB */）、`FlowerCompositionItem{flower_id, flower_name, quantity}` | 注意 seed 数据 JSONB 中实际只有 flower_name+quantity，无 flower_id |
| models/Recommendation.ts（19 行） | `RecommendationRow`（input_context/ai_response 均 any /* JSONB */）、`CreateRecommendationParams` | — |
| models/Order.ts（28 行） | `OrderStatus`（六值联合）、`OrderRow`、`CreateOrderParams`、`UpdateOrderStatusParams{status}` | OrderStatus 与 types/index.ts 重复定义 |

<!-- SECTION 7a END -->

### 7.5 路由（6 文件）

#### 7.5.1 src/routes/index.ts（28 行）

- **职责**：总路由。定义 `GET /health`（直接返回 `{status:'ok', timestamp: new Date().toISOString(), service:'flower-backend'}`，message "服务运行正常"）；依次 `router.use` 挂载五个子路由：`/auth`、`/recipients`、`/flowers`、`/recommendations`、`/orders`。默认导出 router。
- **router.\* 计数**：本文件 1 个端点（health）。

#### 7.5.2 src/routes/auth.ts（189 行，4 端点）

- **职责**：注册/登录/资料查询/资料更新。register 与 login 单独挂 `authLimiter`，profile 两端点单独挂 `authMiddleware`（本文件**不**用 `router.use(authMiddleware)`）。
- **关键 SQL（逐字）**：

```sql
-- 注册查重
SELECT id FROM users WHERE phone = $1
-- 注册插入
INSERT INTO users (phone, password_hash, nickname) VALUES ($1, $2, $3)
  RETURNING id, phone, nickname, avatar, created_at, updated_at
-- 登录查用户
SELECT id, phone, password_hash, nickname, avatar, created_at, updated_at FROM users WHERE phone = $1
-- 获取资料
SELECT id, phone, nickname, avatar, created_at, updated_at FROM users WHERE id = $1
-- 更新资料（动态拼接）
UPDATE users SET ${updates.join(', ')} WHERE id = $${paramIndex}
  RETURNING id, phone, nickname, avatar, created_at, updated_at
```

- **实现要点**：
  - 注册：校验链见 5.3-2；`bcrypt.genSalt(10)` → `bcrypt.hash`；`jwt.sign({userId: user.id, phone: user.phone}, JWT_SECRET || 'default_secret', {expiresIn: '7d'})`；`created(res, {token, user}, '注册成功')`。
  - 登录：`bcrypt.compare`；失败统一 401 "手机号或密码错误"；成功时 `const {password_hash, ...userInfo} = user` 解构剔除敏感字段。
  - PUT profile：动态 UPDATE 拼接模式（本项目通用写法）：`updates: string[]` + `values: any[]` + `paramIndex` 自增；字段 `!== undefined` 才参与；nickname 限 string 且 ≤50 字符、avatar 限 string 且 ≤500 字符；无字段 400；末尾 push userId 作 WHERE 参数。
- **边界条件**：每个 handler 外层 try/catch，catch 内 `console.error` + `serverError(res, '注册失败'/'登录失败'/...)`；token 中不含昵称/头像；同一手机号并发注册靠 users.phone UNIQUE 约束兜底（违反时进 catch 返回 500 而非 409）。

#### 7.5.3 src/routes/recipients.ts（222 行，5 端点）

- **职责**：收花人 CRUD。顶部 `router.use(authMiddleware)` 整体鉴权。
- **关键 SQL（逐字）**：

```sql
-- 列表
SELECT * FROM recipients WHERE user_id = $1 ORDER BY created_at DESC
-- 详情/存在性检查
SELECT * FROM recipients WHERE id = $1
SELECT user_id FROM recipients WHERE id = $1
-- 创建（14 列）
INSERT INTO recipients (user_id, name, gender, age, relationship, relationship_duration,
  interests, personality, career, color_preference, style_preference, allergies, cultural_notes, notes)
 VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14)
 RETURNING *
-- 更新（动态拼接）
UPDATE recipients SET ${updates.join(', ')} WHERE id = $${paramIndex} RETURNING *
-- 删除
DELETE FROM recipients WHERE id = $1
```

- **实现要点**：
  - 详情/更新/删除均为“先查后判”两段式：不存在 404 → `row.user_id !== userId` 则 403（文案分别为无权 访问/修改/删除 “此收花人档案”）。
  - 创建参数归一化：`name.trim()`、`relationship.trim()`，其余 11 字段用 `字段 || null` 落库（→ B4：age=0 变 NULL；空字符串也变 NULL）。
  - 更新的动态拼接通过中间对象 `fields: Record<string, any>` 收集 13 个可选字段（name/relationship 若为 string 先 trim），遍历 `value !== undefined` 才拼入；age 校验允许显式 null（`age !== undefined && age !== null` 才验类型），即**可用 null 清空年龄**。
- **边界条件**：gender 枚举校验用 `gender && !['male','female','other'].includes(gender)`（空字符串绕过校验但落库时 `|| null`）；删除级联：recipients 行被删后其 recommendations 级联删除（DDL ON DELETE CASCADE）。

#### 7.5.4 src/routes/flowers.ts（115 行，3 端点，无鉴权）

- **职责**：花材只读查询。**路由定义顺序强制：`/categories` 在 `/:id` 之前**（源码注释：“必须在 /:id 之前定义，避免路由冲突”）。
- **关键 SQL（逐字）**：

```sql
-- 分类
SELECT DISTINCT category FROM flowers WHERE available = true ORDER BY category
-- 列表 count
SELECT COUNT(*) as total FROM flowers ${whereClause}
-- 列表分页
SELECT * FROM flowers ${whereClause} ORDER BY name LIMIT $${paramIndex++} OFFSET $${paramIndex}
-- 详情
SELECT * FROM flowers WHERE id = $1
```

- **筛选拼接规则**：`conditions` 初始为 `['available = true']`；color/category/season 各自 `= $n` 精确匹配；keyword 拼 `(name LIKE $n OR name_en LIKE $n OR meaning LIKE $n)`，参数值 `%${keyword}%`，**三处复用同一个占位符**（paramIndex 只自增一次）。分页：`page = Math.max(1, parseInt||1)`，`pageSize = Math.min(50, Math.max(1, parseInt||20))`，`offset = (page-1)*pageSize`。
- **边界条件**：B6（LIKE 区分大小写）、B14（:id 非 UUID → 500）；total 用 `parseInt(rows[0].total, 10)`（PG COUNT 返回字符串）。

#### 7.5.5 src/routes/recommendations.ts（354 行，4 端点）

- **职责**：AI 推荐生成/历史/详情/反馈。顶部 `router.use(authMiddleware)`；`/generate` 额外挂 `aiLimiter`。
- **/generate 主流程**（与 6.1 互补，此处为路由层视角）：
  1. 解构 `{recipientId, occasion, relationshipContext, culturalFactors, recipientProfile, preferences, budget, additionalNotes}`；`!occasion` → 400 "送花场景不能为空"（**字段名为 occasion，flower-app 传 scene 会直接命中此 400，见第 10 章缺陷 1**）。
  2. 有 recipientId：`SELECT * FROM recipients WHERE id = $1` → 404/403 → 由 DB 行映射 RecommendationInput（映射关系：relationship_duration→relationshipContext.duration；cultural_notes→culturalFactors.customs；interests/career/personality→recipientProfile；color_preference→preferences.favoriteColors；style_preference→preferences.style；allergies→preferences.allergies；notes 作 additionalNotes 候选：`additionalNotes || recipient.notes || undefined`）。
  3. 无 recipientId：`!recipientProfile && !req.body.recipientInfo` → 400 "请提供recipientId或recipientProfile/recipientInfo"；组装 recipientInfo（缺省 name '匿名收花人'、relationship 取 `relationshipContext?.relationship || '朋友'`）；执行与 recipients.ts 相同的 14 列 INSERT（仅 `RETURNING id`）创建**临时收花人**，cultural_notes 取 `taboos || customs`。
  4. 有 recipientId 时，请求体同名四对象（relationshipContext/culturalFactors/recipientProfile/preferences）以展开合并**覆盖** DB 值。
  5. `recommendationService.generateRecommendation(input)`；`RecommendationError` → 500，message 为 `` `AI推荐失败: ${aiErr.message}` ``。
  6. 落库 SQL（逐字）：

```sql
INSERT INTO recommendations (user_id, recipient_id, occasion, input_context, ai_response)
 VALUES ($1, $2, $3, $4, $5)
 RETURNING id, user_id, recipient_id, occasion, input_context, ai_response, selected_plan_index, created_at
```

     参数：`[userId, recipientIdToSave, occasion, JSON.stringify(inputContext), JSON.stringify(plans)]`，其中 inputContext 为 `{occasion, relationshipContext, culturalFactors, recipientProfile, preferences, budget, additionalNotes}`（均取合并后的值）。
  7. `created(res, {recommendation, plans}, 'AI推荐生成成功')`。
- **历史/详情 SQL（逐字，JOIN 收花人姓名）**：

```sql
SELECT r.*, rec.name as recipient_name
 FROM recommendations r
 LEFT JOIN recipients rec ON r.recipient_id = rec.id
 WHERE r.user_id = $1
 ORDER BY r.created_at DESC
 LIMIT $2 OFFSET $3
-- 详情同构，WHERE r.id = $1，查后再比对 user_id 做 403
```

  分页默认 pageSize=10（上限 50）；count 语句 `SELECT COUNT(*) as total FROM recommendations WHERE user_id = $1`。
- **/:id/feedback**：先验推荐存在（`SELECT user_id FROM recommendations WHERE id = $1`，404）与属主（403 "无权对此推荐记录提交反馈"）；rating 校验两段：`!rating || typeof rating !== 'number' || rating < 1 || rating > 5` → 400 "评分必须为1-5的整数"，再 `!Number.isInteger(rating)` → 400 "评分必须为整数"；查重 `SELECT id FROM user_feedback WHERE recommendation_id = $1 AND user_id = $2` → 409 "已对此推荐提交过反馈"；插入：

```sql
INSERT INTO user_feedback (user_id, recommendation_id, rating, comment)
 VALUES ($1, $2, $3, $4)
 RETURNING id, user_id, recommendation_id, rating, comment, created_at
```

- **边界条件**：B8/B9；/generate 内层 AI 失败后**临时收花人已落库不回滚**（无事务包裹，产生孤儿 recipients 行）；rating=0 被 `!rating` 拦截。

#### 7.5.6 src/routes/orders.ts（255 行，5 端点）

- **职责**：订单创建/列表/详情/状态流转/取消。顶部 `router.use(authMiddleware)`。
- **关键 SQL（逐字）**：

```sql
-- 创建（状态硬编码 'pending'）
INSERT INTO orders (user_id, recommendation_id, status, total_price, delivery_address, delivery_time, greeting_card_message)
 VALUES ($1, $2, 'pending', $3, $4, $5, $6)
 RETURNING *
-- 列表（动态 status 筛选）
SELECT COUNT(*) as total FROM orders o ${whereClause}
SELECT o.* FROM orders o ${whereClause} ORDER BY o.created_at DESC LIMIT $${paramIndex++} OFFSET $${paramIndex}
-- 详情/存在性
SELECT * FROM orders WHERE id = $1
SELECT user_id, status FROM orders WHERE id = $1
-- 状态更新/取消
UPDATE orders SET status = $1 WHERE id = $2 RETURNING *
-- 创建时回写推荐选中方案
UPDATE recommendations SET selected_plan_index = $1 WHERE id = $2
```

- **实现要点**：
  - 创建校验：delivery_address 非空 string（trim 后）→ 400 "配送地址不能为空"；total_price 必须 number 且 >0 → 400 "订单金额必须大于0"。若传 recommendation_id：验存在（404）/属主（403 "无权使用此推荐记录"）；若同时传 `selected_plan_index !== undefined` 则回写推荐表。落库值：`recommendation_id || null`、`delivery_address.trim()`、`delivery_time || null`、`greeting_card_message || null`。
  - 列表：`validStatuses = ['pending','paid','preparing','delivering','completed','cancelled']`，非法 status 静默忽略（B16）；分页默认 pageSize=10 上限 50。
  - 状态更新：先验存在/属主，再验枚举（400 带可选值清单文案），再查 `statusFlow[currentStatus]`（6.2 逐字表），非法迁移 400 `` `订单状态不能从"${currentStatus}"变更为"${status}"` ``。
  - 取消：`cancellableStatuses = ['pending','paid','preparing']`，否则 400 `` `订单状态为"${currentStatus}"，无法取消` ``；成功后 UPDATE 为 'cancelled'。
- **边界条件**：B7/B16；selected_plan_index 未校验范围（可写入越界 index 甚至负数）；updated_at 由触发器自动刷新；total_price 与推荐方案价格无一致性校验。

<!-- SECTION 7b END -->

### 7.6 services/qwen/ AI 推荐模块（6 文件）

#### 7.6.1 src/services/qwen/index.ts（30 行）

- **职责**：模块统一导出口。`export type` 转发 types.ts 全部 16 个类型；导出 `QwenClient/QwenApiError/qwenClient`、`StreamCallback`（type）、`buildMessages/getSceneEnhancement/getSystemPrompt`、`CacheService/cacheService`、`RecommendationService/RecommendationError/recommendationService`。routes/recommendations.ts 从此入口 import `recommendationService, RecommendationError`。

#### 7.6.2 src/services/qwen/types.ts（166 行）

- **职责**：推荐模块全部类型（运行时实际生效的契约，与 types/index.ts 旧版无关）。完整结构：
  - 输入侧：`RecipientInfo{name, gender?('male'|'female'|'other'), age?, relationship}`；`RelationshipContext{duration?, previousFlowers?, recentEvents?}`；`CulturalFactors{taboos?, customs?}`；`RecipientProfile{interests?, career?, personality?}`；`Preferences{favoriteColors?, style?, allergies?}`；`BudgetRange{min, max}`；`RecommendationInput{recipientInfo, occasion, relationshipContext?, culturalFactors?, recipientProfile?, preferences?, budget?, additionalNotes?}`。
  - 输出侧：`FlowerItem{name, count, color, meaning}`；`WrappingInfo{style, color, material}`；`BouquetPlan{name, theme, flowers: FlowerItem[], wrapping: WrappingInfo, flowerLanguage, reason, estimatedPrice, cardSuggestion}`。
  - Qwen API（OpenAI 兼容格式）：`ChatMessage{role:'system'|'user'|'assistant', content}`；`QwenChatRequest{model, messages, temperature?, top_p?, max_tokens?, stream?}`；`QwenResponse{id, object, created, model, choices: QwenChoice[]{index, message, finish_reason}, usage: {prompt_tokens, completion_tokens, total_tokens}}`；`QwenStreamResponse`（choices[].delta{role?, content?}）；`QwenErrorResponse{error:{message, type, code}}`。
  - 缓存：`CacheEntry{plans: BouquetPlan[], cachedAt: number, inputHash: string}`。

#### 7.6.3 src/services/qwen/prompts.ts（212 行）

- **职责**：SYSTEM_PROMPT 常量（已在 6.1 全文逐字收录）+ `buildUserPrompt`（九段模板，见 6.1）+ `buildMessages`（返回 `[{role:'system', content: SYSTEM_PROMPT}, {role:'user', content: buildUserPrompt(input)}]`）+ `getSystemPrompt`（调试用）+ `getSceneEnhancement(occasion, additionalNotes?)`。
- **八段场景增强文案原文（逐字，兑现第 6 章承诺）**：

```ts
const sceneEnhancements: Record<string, string> = {
  '表白': '这是表白场景，花束需要传达含蓄而坚定的爱意，不宜过于张扬但必须让对方感受到真心。红色和粉色系为主，玫瑰是经典但可以考虑更有新意的主花。',
  '道歉': '道歉场景需要真诚和谦逊，花语要表达悔意和珍惜。避免过于热烈的颜色，选择温和的色调。白色和淡色系更合适，黄玫瑰在道歉中有特殊含义。',
  '生日': '生日花束要体现祝福和喜悦，可以根据对方性格选择活泼或优雅的风格。考虑年龄因素，年轻人可能更喜欢清新创意，长辈更注重传统花语的庄重。',
  '纪念日': '纪念日需要回顾和展望，花语要有时间感和延续感。可以融入"长久"、"永恒"的寓意，百合、桔梗都是好选择。',
  '感谢': '感谢花束要温暖而不越界，特别是异性之间要注意分寸。花语以感恩、敬意为主，避免容易产生误解的花材。',
  '探望': '探望病人或老人需要注意：避免浓烈香气、不用白色菊花（中国丧葬用花）、不选花粉多的花材。选择寓意健康、平安的花，颜色以温暖明亮为宜。',
  '毕业': '毕业是告别也是启程，花束要兼顾留念和期许。向日葵、雏菊象征光明未来，可以加入对方学校代表色的花材。',
  '婚礼': '婚礼用花讲究吉祥、圆满，红色和白色为主。注意不要使用在婚俗中有忌讳的花材。',
};
```

- **场景匹配规则**：`for...of Object.entries(sceneEnhancements)`，`occasion.includes(key)` 命中即拼接 `value + '\n'` 并 `break`（**只取第一个命中项**，按对象字面量顺序）。
- **三条 additionalNotes 正则增强（正则与输出文案均逐字）**：

```ts
if (/刚.{0,4}(交|在一起|确认|恋爱)/.test(notes)) {
  enhancement += '注意：这是刚确认的关系，感情基础尚浅。推荐方案要把握"有心但不越界"的分寸感，花束不宜过于隆重或昂贵，避免给对方压力。清新、自然、有小心思的方案更合适。\n';
}
if (/(暗恋|单恋|还没表白)/.test(notes)) {
  enhancement += '注意：这是暗恋场景，花束的寓意要含蓄，不宜过于直白。可以选择花语有"默默守护"、"初见倾心"等含义的花材，为日后表白留有余地。\n';
}
if (/(异地|远距离|分开)/.test(notes)) {
  enhancement += '注意：异地关系需要特别的花语表达，花束要传达思念和坚守。可以考虑加入"跨越距离"寓意的花材，整体感觉要温暖而不伤感。\n';
}
```

- **边界条件**：场景增强与正则增强可叠加（场景最多 1 段 + 正则最多 3 段）；返回空字符串时 recommendationService 不注入增强段；buildUserPrompt 中 gender 映射 `{male:'男', female:'女', other:'其他'}`，未知值回退原样输出；age 用 `真值 ? age+'岁' : '未知'`（age=0 显示"未知"）。

#### 7.6.4 src/services/qwen/qwenClient.ts（334 行）

- **职责**：用 Node 原生 https/http 模块实现的通义千问客户端（不依赖 axios/fetch），支持非流式 `chat` 与流式 `chatStream`。
- **配置常量（逐字）**：

```ts
this.config = {
  apiKey: process.env.QWEN_API_KEY || '',
  apiUrl: process.env.QWEN_API_URL || 'https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions',
  model: process.env.QWEN_MODEL || 'qwen-plus',
  timeout: 30000,
  maxRetries: 2,
};
```

  构造时若无 apiKey：`console.warn('[通义千问] 未配置QWEN_API_KEY，AI推荐功能将不可用')`（不抛错，调用时才抛）。
- **QwenApiError**：`extends Error`，字段 `code: string`（默认 'UNKNOWN'）、`statusCode: number`（默认 500）。
- **请求默认参数**：`temperature ?? 0.7`、`top_p ?? 0.9`、`max_tokens ?? 4096`（推荐主流程传入 temperature 0.8 / 重试 0.3 覆盖默认值）。
- **重试策略** `requestWithRetry`：循环 `attempt = 0..maxRetries`（共最多 3 次发送）；`QwenApiError` 且 `code ∈ {NO_API_KEY, INVALID_REQUEST}` 或 `statusCode === 401` 直接抛出不重试；退避延时 `Math.min(1000 * 2^attempt, 5000)` ms；耗尽后抛最后一个错误或 `('请求失败，已达到最大重试次数', 'MAX_RETRIES', 500)`。
- **非流式发送** `sendRequest`：`new URL(apiUrl)` 拆解 hostname/port(默认 443)/path；POST + `Content-Type: application/json` + `Authorization: Bearer ${apiKey}` + `Content-Length: Buffer.byteLength(postData)`；协议按 `url.protocol === 'https:'` 选 https/http 模块。响应聚合后 JSON.parse；若含 `parsed.error` 按下表映射（逐条对照）：

| 判定条件 | 抛出的 QwenApiError |
|---|---|
| `error.code === 'InsufficientBalance'` 或 message 含"余额" | ('通义千问API余额不足，请充值后重试', 'INSUFFICIENT_BALANCE', 402) |
| HTTP 429 | ('API请求频率超限，请稍后重试', 'RATE_LIMITED', 429) |
| HTTP 401 | ('API Key无效或已过期', 'INVALID_API_KEY', 401) |
| 其他 | (errorMsg, errorCode 或 'API_ERROR', res.statusCode 或 500) |
| 响应非 JSON | (`API响应解析失败: ...`, 'PARSE_ERROR', 500) |
| `req.setTimeout(30000)` 触发 | (`请求超时（30秒）`, 'TIMEOUT', 408)，并 `req.destroy()` |
| `req.on('error')` | (`网络请求失败: ...`, 'NETWORK_ERROR', 503) |

- **流式** `streamRequest`（当前无路由使用，保留能力）：SSE 按行解析：`buffer += chunk` 后 `split('\n')`，`lines.pop()` 回存不完整尾行；跳过空行与 `data: [DONE]`；`data: ` 前缀行 `slice(6)` 后 JSON.parse，取 `choices[0].delta.content` 累加并回调 `onChunk(content, false)`；解析失败的行静默忽略；`end` 时处理残留 buffer 后回调 `onChunk('', true)` 并 resolve 全文；流内 error 对象 → reject + `req.destroy()`。
- **边界条件**：B13；单例 `export const qwenClient = new QwenClient()` 在模块加载时实例化（env 必须届时已加载）。

#### 7.6.5 src/services/qwen/cacheService.ts（237 行）

- **职责**：AI 推荐结果的 Redis 缓存层，Redis 不可用时全部操作静默降级。
- **配置与连接选项（逐字）**：

```ts
this.config = {
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379', 10),
  password: process.env.REDIS_PASSWORD || '',
  db: parseInt(process.env.REDIS_DB || '0', 10),
  ttl: 4 * 60 * 60,  // 4小时，单位秒
  keyPrefix: 'flower:rec:',
};
const redisOptions: any = {
  host, port, db,
  retryStrategy: (times: number) => {
    if (times > 5) { console.warn('[Redis缓存] 连接重试次数已达上限，降级为无缓存模式'); return null; }
    return Math.min(times * 1000, 5000);
  },
  maxRetriesPerRequest: 2,
  enableReadyCheck: true,
  lazyConnect: true,
};
// 有密码时才设置 redisOptions.password
```

- **实现要点**：构造即 `initConnection()`：监听 `ready`（置 isConnected=true）/`error`/`close`；`redis.connect().catch()` 捕获首连失败只 warn。公开方法 `get/set/delete/clearAll/isAvailable/disconnect`，所有方法入口先判 `!this.redis || !this.isConnected` 直接短路（get 返 null，set/delete 静默返回）。
  - `get`：取 key 后 JSON.parse 为 CacheEntry，**双重过期检查**：`Date.now() - entry.cachedAt > ttl*1000` 则 del 并返 null；命中日志 `[Redis缓存] 命中缓存: ${key}`。
  - `set`：`redis.setex(key, ttl, JSON.stringify({plans, cachedAt: Date.now(), inputHash}))`。
  - `clearAll`：`keys('flower:rec:*')` 后批量 del（仅运维兼容，无路由暴露）。
  - **Key 生成**：`hashInput = md5(JSON.stringify(input, Object.keys(input).sort()))`，key = `flower:rec:${hash}`。注意 `JSON.stringify` 的 replacer 只排序**顶层键**且仅保留顶层存在的键名集合，嵌套对象键序不参与归一化——同语义不同序的嵌套输入可能产生不同 key（可接受：仅影响命中率不影响正确性）。
- **边界条件**：B12；单例在模块加载时即发起 lazy 连接；所有 catch 均 warn 不抛出（缓存永不阻断主流程）。

#### 7.6.6 src/services/qwen/recommendationService.ts（446 行）

- **职责**：推荐主流程编排（七步流程见 6.1）。本节补充解析/修复/验证的精确规格。
- **RECOMMENDATION_CONFIG（逐字，与 6.1 一致）**：`{maxPlans: 3, maxRetries: 1, defaultBudgetMin: 50, defaultBudgetMax: 500, priceTolerancePercent: 0.15}`。
- **RecommendationError**：`extends Error`，字段 `code: string`、`retryable: boolean`（默认 false）。QwenApiError 转换时 `retryable = code ∉ {INSUFFICIENT_BALANCE, INVALID_API_KEY}`。
- **validateInput**：缺 name/relationship/occasion 分别抛 'INVALID_INPUT'（文案："收花人姓名不能为空"/"与收花人的关系不能为空"/"送花场景不能为空"）；budget 负数或 min>max 也抛 'INVALID_INPUT'。
- **normalizeInput**：trim occasion/name/relationship；`budget || {min: 50, max: 500}`；`additionalNotes?.trim() || undefined`。
- **injectEnhancement**：对 system 消息拼接 `'\n\n## 本次推荐的特殊注意\n' + enhancement`。
- **四级容错解析 parseAiResponse**（每级成功条件：`parsed.plans` 为数组，或 parsed 本身为数组）：
  1. 直接 `JSON.parse(content)`。
  2. 代码块提取，正则（逐字）：`/```(?:json)?\s*\n?([\s\S]*?)\n?\s*```/`，取第 1 捕获组 parse。
  3. `extractOutermostBraces`：首个 `{` 到末个 `}` 的切片；若无效则退回首个 `[` 到末个 `]`；均无则 null。
  4. `attemptJsonRepair`，修复链（逐字正则，按序执行）：去 markdown 标记 `/```(?:json)?\s*/g` 与 `/```\s*/g` → 去 BOM `/^\uFEFF/` → 去控制字符 `/[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]/g` → 修尾逗号 `/,\s*([}\]])/g → '$1'` → 补键名引号 `/([{,]\s*)(\w+)(\s*:)/g → '$1"$2"$3'` → 单引号转双引号 `/'/g → '"'` → 再过 extractOutermostBraces。
  5. 全部失败 → 抛 ('无法从AI响应中解析出有效的花束推荐方案', 'PARSE_ERROR', retryable=true) → 触发主流程的 temperature 0.3 追问重试（追问消息原文逐字："你刚才的返回格式不正确，请严格按照JSON格式返回，不要添加markdown标记或其他多余文字。只返回包含plans数组的JSON对象。"，以 `[...messages, {role:'assistant', content: rawContent}, {role:'user', content: 追问}]` 为上下文）；重试仍失败 → 'PARSE_FAILED_AFTER_RETRY'（retryable=false）。
- **validateSinglePlan 默认值表**（字段缺失/类型错误时填充，逐字）：

| 字段 | 默认值 |
|---|---|
| name | `花束方案${index+1}` |
| theme | '温馨花束' |
| flowers（缺失） | `[{name:'玫瑰', count:9, color:'红色', meaning:'爱情'}]` |
| flowers[i].name / count / color / meaning | `花材${fi+1}` / 3（非正数时）/ '混合' / '美好祝福' |
| wrapping | `{style:'简约', color:'素雅', material:'韩式包装纸'}`（逐字段兼容部分缺失） |
| flowerLanguage | '美好的祝福与心意' |
| reason | '精心搭配的花束方案' |
| estimatedPrice | 200（非 number 或 ≤0 时） |
| cardSuggestion | '愿你每天如花般灿烂' |

  `validatePlansStructure`：空数组抛 'EMPTY_PLANS'（retryable）；单方案验证异常时仅 warn 并原样保留。
- **validateAndFixPlans**：价格钳制 `maxAllowed = budget.max * 1.15`、`minAllowed = budget.min * 0.85`；超上限 → `Math.round(budget.max)`；低于下限且 `budget.min > 0` → `Math.round(budget.min)`；方案数 >3 截断 `slice(0, 3)`，<3 仅 warn。
- **边界条件**：B10/B11；缓存读写均 try/catch 包裹不影响主流程；命中缓存时**不重新验证/钳制**直接返回。

<!-- SECTION 7 END -->

---

## 8. UI 与交互 —— 不适用

本项目为纯后端 REST API 服务，无任何前端页面、模板引擎或静态资源（无 views/、public/ 目录，未安装模板/SSR 依赖），唯一“界面”是 JSON API。UI 与交互由配套的 HarmonyOS 客户端 `flower-app`（同工作区独立项目，另有其自身的可 AI 重构文档）承担。因此本章无内容可收录。

<!-- SECTION 8 END -->

---

## 9. 从零复现步骤

### 9.1 编号步骤

1. **环境准备**：安装 Node.js ≥ 18（@types/node 20）、PostgreSQL ≥ 13、Redis ≥ 5（可选，不装则自动无缓存降级）。
2. **创建项目骨架**：按第 3 章目录树建目录；按 2.1/2.2 写 package.json（依赖版本逐字），按 2.4 写 tsconfig.json，按 2.5 写 .gitignore，按 2.3 写 .env.example；`npm install`。
3. **写数据库脚本**：按 4.1/4.2 逐字创建 `database/init.sql` 与 `database/seed.sql`。
4. **建库并初始化**（init-db 脚本缺失，用 psql 替代）：
   ```bash
   psql -U postgres -c "CREATE DATABASE flower_db;"
   psql -U postgres -d flower_db -f database/init.sql
   psql -U postgres -d flower_db -f database/seed.sql
   ```
   （若选择补写 `src/scripts/init-db.ts`，规格见 2.2；注意 init.sql 重复执行会在 CREATE TRIGGER 处报错，见第 10 章坑 5。）
5. **配置环境**：`copy .env.example .env`，修改 `DB_PASSWORD`、`JWT_SECRET`（随机长字符串）、`QWEN_API_KEY`（DashScope 控制台申请）；**将 `QWEN_API_URL` 改为兼容模式地址 `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions` 或直接删除该行用代码默认值**（坑 3）；可选追加 `QWEN_MODEL=qwen-plus`。
6. **编写源码**：按第 7 章逐文件实现 25 个 .ts 文件（建议顺序：types → utils → config → middleware → services/qwen → routes → index.ts）；白名单内容（SQL/正则/常量/prompt）必须逐字一致。
7. **启动**：开发模式 `npm run dev`；或 `npm run build && npm start`。预期控制台输出 `[数据库] 连接成功`、`[Redis缓存] 连接成功`（若有 Redis）、`[启动] 花语心选后端服务运行在 http://localhost:3001`。
8. **（可选）对接 flower-app**：需同时修复第 10 章缺陷 1/2（scene→occasion、端口 3000→3001）才能联调。

### 9.2 验收标准（curl 冒烟清单）

按序执行，全部符合预期即验收通过（PowerShell 下建议用 `curl.exe`）：

```bash
# 1. 健康检查 → 200，data.status=ok
curl http://localhost:3001/api/health

# 2. 注册 → 201，返回 token+user
curl -X POST http://localhost:3001/api/auth/register -H "Content-Type: application/json" ^
  -d "{\"phone\":\"13800138000\",\"password\":\"123456\",\"nickname\":\"测试\"}"

# 3. 重复注册 → 409；错误手机号 → 400

# 4. 登录 → 200，取 data.token 记为 $TOKEN
curl -X POST http://localhost:3001/api/auth/login -H "Content-Type: application/json" ^
  -d "{\"phone\":\"13800138000\",\"password\":\"123456\"}"

# 5. 无 token 访问受保护路由 → 401
curl http://localhost:3001/api/auth/profile

# 6. 带 token 获取资料 → 200
curl http://localhost:3001/api/auth/profile -H "Authorization: Bearer $TOKEN"

# 7. 花材分类（无鉴权）→ 200，data 为字符串数组（seed 后应含 玫瑰/百合/康乃馨 等）
curl http://localhost:3001/api/flowers/categories

# 8. 花材列表 → 200，pagination.total=32（seed 全量）
curl "http://localhost:3001/api/flowers?page=1&pageSize=50"

# 9. 创建收花人 → 201，记 data.id 为 $RID
curl -X POST http://localhost:3001/api/recipients -H "Authorization: Bearer $TOKEN" ^
  -H "Content-Type: application/json" -d "{\"name\":\"小美\",\"relationship\":\"女朋友\"}"

# 10. AI 推荐（需有效 QWEN_API_KEY）→ 201，data.plans 长度 3
#     未配 key 时 → 500 "AI推荐失败: 通义千问API调用失败: 未配置QWEN_API_KEY..."
curl -X POST http://localhost:3001/api/recommendations/generate -H "Authorization: Bearer $TOKEN" ^
  -H "Content-Type: application/json" ^
  -d "{\"recipientId\":\"$RID\",\"occasion\":\"生日\",\"budget\":{\"min\":100,\"max\":300}}"
#     缺 occasion → 400 "送花场景不能为空"（验证契约缺陷 1 的行为）

# 11. 创建订单 → 201，status=pending，记 data.id 为 $OID
curl -X POST http://localhost:3001/api/orders -H "Authorization: Bearer $TOKEN" ^
  -H "Content-Type: application/json" ^
  -d "{\"total_price\":199,\"delivery_address\":\"北京市海淀区x路1号\"}"

# 12. 状态流转 pending→paid → 200；再试 pending → 400（非法回退）
curl -X PUT http://localhost:3001/api/orders/$OID/status -H "Authorization: Bearer $TOKEN" ^
  -H "Content-Type: application/json" -d "{\"status\":\"paid\"}"

# 13. 取消订单（paid 可取消）→ 200，status=cancelled
curl -X PUT http://localhost:3001/api/orders/$OID/cancel -H "Authorization: Bearer $TOKEN"

# 14. 限流：1 分钟内第 6 次登录 → 429 "登录尝试过于频繁，请1分钟后再试"

# 15. 404 兜底 → 404 "接口不存在: GET /api/nothing"
curl http://localhost:3001/api/nothing
```

附加验收：有 Redis 时，相同参数重发步骤 10，第二次应明显变快且控制台打印 `[Redis缓存] 命中缓存: flower:rec:<md5>`。

<!-- SECTION 9 END -->

---

## 10. 不可文本化资产与已知问题

### 10.1 不可文本化资产（外部依赖）

| 资产 | 说明 | 获取方式 |
|---|---|---|
| PostgreSQL 实例 | ≥13（gen_random_uuid）；PG12- 需 `CREATE EXTENSION pgcrypto` | 本地安装/Docker |
| Redis 实例 | 可选；缺失时自动降级无缓存 | 本地安装/Docker |
| 通义千问 API Key | `QWEN_API_KEY`，无则 F6 推荐功能返 500，其余功能正常 | 阿里云 DashScope 控制台 |
| JWT_SECRET | 任意随机长字符串，不能用默认值上生产 | 自行生成 |
| 花材图片 | flowers.image_url 全部为 NULL（seed 未提供），无图片资产 | — |

### 10.2 与 flower-app 的契约缺陷（已实证，如实记录）

1. **字段名不匹配：scene vs occasion**。后端 `/api/recommendations/generate` 必填 `occasion`（缺失直接 400 "送花场景不能为空"）；而 flower-app 的 `RecommendModel.ets` 请求体用 `scene: SceneType` 字段。后果：app 的推荐请求 100% 失败。修复方向任选其一：(a) app 改发 `occasion`；(b) 后端在 /generate 入口加 `const occasion = req.body.occasion || req.body.scene`。
2. **端口不匹配：3000 vs 3001**。后端默认 `PORT=3001`（.env.example 与代码默认值一致）；flower-app `Constants.ets` 中 `BASE_URL = 'http://localhost:3000/api'`。后果：app 所有请求连不上后端（另注意真机/模拟器访问 PC 主机不能用 localhost）。修复：统一为 3001 或把后端 PORT 设为 3000。
3. 巧合：后端 CORS 开发白名单包含 `http://localhost:3000`，但那是“允许来自 3000 的浏览器页面跨域”，与 app 误配的目标端口 3000 无关（HarmonyOS 原生请求也不受 CORS 约束）。

### 10.3 坑与 TODO（后端自身）

| # | 问题 | 影响/建议 |
|---|---|---|
| 坑 1 | `npm run init-db` 指向的 `src/scripts/init-db.ts` 不存在 | 命令报错；用 psql 替代或按 2.2 规格补写 |
| 坑 2 | `JWT_EXPIRES_IN` 声明了但代码未读取，硬编码 '7d' | 改配置不生效；如需可配，改 jwt.sign 第三参 |
| 坑 3 | .env.example 的 `QWEN_API_URL` 是 DashScope 原生地址，代码按 OpenAI 兼容格式解析 | 照抄会导致响应解析失败；用兼容模式地址或留空 |
| 坑 4 | 代码读 `QWEN_MODEL` 但 .env.example 未列 | 默认 qwen-plus；如需换模型需自行追加 |
| 坑 5 | init.sql 的 CREATE TRIGGER 无 IF NOT EXISTS，重复执行报错 | 重建库或先 DROP TRIGGER；其余语句均幂等 |
| 坑 6 | JWT 回退密钥 `'default_secret'` | 生产必须设 JWT_SECRET，否则 token 可伪造 |
| 坑 7 | 收花人 `age \|\| null`：age=0/空字符串字段被存为 NULL | B4；如需保留 0 改用 `age ?? null` |
| 坑 8 | `:id` 非 UUID 时 PG 类型错误 → 500 而非 400 | B14；可加 UUID 正则预校验 |
| 坑 9 | /generate 无事务：AI 失败后临时收花人成孤儿行 | 可用 pg 事务包裹“建临时收花人+推荐落库” |
| 坑 10 | user_feedback 无 (user_id, recommendation_id) 唯一索引，并发可重复反馈 | B9；可加唯一约束 |
| 坑 11 | seed.sql 注释写“勿忘草”实为黄金球；花毛莨与洋牡丹英文名重复 'Ranunculus' | 仅数据瘦疵，不影响功能 |
| 坑 12 | types/index.ts 的 Ai* 旧类型与实际 BouquetPlan 结构不一致 | 无人引用；勿误用（见 7.3.2） |
| 坑 13 | 限流存内存，多实例部署不共享；反向代理后 req.ip 需 trust proxy | 单实例演示可忽略 |
| TODO | 无支付回调/管理端/图片上传/token 刷新；streamRequest 与 optionalAuth 已实现未接入 | 预留能力，复现时保留即可 |

### 10.4 复现缺口清单（本文档无法 100% 文本化的部分）

- `package-lock.json` 未收录（体积大）：依赖树以 ^ 版本范围重装，理论上存在小版本漂移风险（影响极低）。
- LLM 输出具有随机性：相同输入的推荐文案不可逐字复现（结构由 SYSTEM_PROMPT + 验证层保障）。
- `src/scripts/init-db.ts` 在原项目中就不存在，无法“忠实复现”，只能按 2.2 规格补写或用 psql 替代。
- 除上述三项外，全部代码行为、SQL、常量、prompt、错误文案均已收录，可完整复现。

<!-- SECTION 10 END -->

> 全文完。本文档为 `flower-backend` 唯一可 AI 重构依据，与 `flower-app/可AI重构文档.md` 配套使用时请先阅第 10.2 节契约缺陷。
