## 1. Architecture Design
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. Technology Description
- Frontend: React@18 + TypeScript + Tailwind CSS + Vite
- Initialization Tool: vite-init
- Backend: Express@4 + TypeScript
- Database: Supabase (PostgreSQL)
- Authentication: Supabase Auth
- Storage: Supabase Storage
- Real-time: Supabase Realtime
- AI Services: OpenAI API (用于创意生成)

## 3. Route Definitions
| Route | Purpose |
|-------|---------|
| / | 登录/注册页面 |
| /dashboard | 仪表盘，显示项目概览 |
| /ideas | 创意工作台 |
| /projects | 项目管理页面 |
| /research | 用户研究页面 |
| /collaboration | 协作中心 |
| /resources | 资源库 |
| /settings | 用户设置页面 |

## 4. API Definitions
### 4.1 前端API (Supabase Client SDK)
- 认证相关：登录、注册、登出、密码重置
- 项目相关：创建、读取、更新、删除项目
- 创意相关：创建、读取、更新、删除创意
- 任务相关：创建、读取、更新、删除任务
- 用户研究相关：创建、读取、更新、删除用户反馈和用户画像
- 协作相关：创建、读取、更新、删除讨论和评论
- 资源相关：读取模板和案例

### 4.2 后端API (Express)
| Endpoint | Method | Purpose | Request Body | Response |
|----------|--------|---------|--------------|----------|
| /api/ai/generate | POST | 生成创意 | { prompt: string, type: string } | { ideas: string[] } |
| /api/analytics/dashboard | GET | 获取项目分析数据 | N/A | { metrics: object } |
| /api/export/project | GET | 导出项目数据 | { projectId: string, format: string } | 文件下载 |
| /api/import/project | POST | 导入项目数据 | { file: binary } | { projectId: string } |
| /api/notifications | GET | 获取通知 | N/A | { notifications: object[] } |
| /api/notifications/mark-read | PUT | 标记通知为已读 | { notificationId: string } | { success: boolean } |

## 5. Server Architecture Diagram
```mermaid
graph TD
    Client[前端请求] --> Controller[API控制器]
    Controller --> Service[业务逻辑层]
    Service --> Repository[数据访问层]
    Repository --> Database[Supabase数据库]
    Service --> ExternalAPI[外部API服务]
    Controller --> Response[响应结果]
```

## 6. Data Model
### 6.1 Data Model Definition
```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    USERS ||--o{ TEAM_MEMBERS : member
    PROJECTS ||--o{ IDEAS : contains
    PROJECTS ||--o{ TASKS : contains
    PROJECTS ||--o{ DOCUMENTS : contains
    PROJECTS ||--o{ FEEDBACK : collects
    PROJECTS ||--o{ USER_PERSONAS : creates
    PROJECTS ||--o{ DISCUSSIONS : has
    IDEAS ||--o{ COMMENTS : has
    TASKS ||--o{ COMMENTS : has
    DISCUSSIONS ||--o{ COMMENTS : has
    TEAM_MEMBERS }o--|| PROJECTS : belongs_to
```

### 6.2 Data Definition Language
#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Projects Table
```sql
CREATE TABLE projects (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  owner_id UUID REFERENCES users(id),
  status TEXT DEFAULT 'active',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Team Members Table
```sql
CREATE TABLE team_members (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  user_id UUID REFERENCES users(id),
  role TEXT DEFAULT 'member',
  permissions JSONB DEFAULT '{}',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Ideas Table
```sql
CREATE TABLE ideas (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  title TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'draft',
  category TEXT,
  tags TEXT[],
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Tasks Table
```sql
CREATE TABLE tasks (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  title TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'todo',
  priority TEXT DEFAULT 'medium',
  assignee_id UUID REFERENCES users(id),
  due_date TIMESTAMP WITH TIME ZONE,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Documents Table
```sql
CREATE TABLE documents (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  name TEXT NOT NULL,
  content TEXT,
  type TEXT DEFAULT 'document',
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Feedback Table
```sql
CREATE TABLE feedback (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  source TEXT,
  content TEXT NOT NULL,
  sentiment TEXT,
  tags TEXT[],
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### User Personas Table
```sql
CREATE TABLE user_personas (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  name TEXT NOT NULL,
  description TEXT,
  demographics JSONB,
  behaviors JSONB,
  needs JSONB,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Discussions Table
```sql
CREATE TABLE discussions (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  title TEXT NOT NULL,
  content TEXT,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Comments Table
```sql
CREATE TABLE comments (
  id UUID PRIMARY KEY,
  parent_id UUID REFERENCES comments(id),
  entity_id UUID NOT NULL,
  entity_type TEXT NOT NULL,
  content TEXT NOT NULL,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Resources Table
```sql
CREATE TABLE resources (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  type TEXT DEFAULT 'template',
  content TEXT,
  tags TEXT[],
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```# 产品经理创意工具 - 技术架构# 产品经理创意工具 - 技术架构文档

## 1. 架构设计# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --># 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
-# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
- **UI组件**：自定义组件 + Lucide图标
- **数据可视化**：Chart# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
- **UI组件**：自定义组件 + Lucide图标
- **数据可视化**：Chart.js

## 3. 路由定义
| 路由 | 目的 |
# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
- **UI组件**：自定义组件 + Lucide图标
- **数据可视化**：Chart.js

## 3. 路由定义
| 路由 | 目的 |
|-----|------|
| / | 登录/注册页面 |
| /dashboard# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
- **UI组件**：自定义组件 + Lucide图标
- **数据可视化**：Chart.js

## 3. 路由定义
| 路由 | 目的 |
|-----|------|
| / | 登录/注册页面 |
| /dashboard | 仪表盘，显示项目概览和数据分析 |
| /ideas | 创意工作台# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
- **UI组件**：自定义组件 + Lucide图标
- **数据可视化**：Chart.js

## 3. 路由定义
| 路由 | 目的 |
|-----|------|
| / | 登录/注册页面 |
| /dashboard | 仪表盘，显示项目概览和数据分析 |
| /ideas | 创意工作台，包括创意生成和头脑风暴 |
| /projects | 项目管理页面，包括# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
- **UI组件**：自定义组件 + Lucide图标
- **数据可视化**：Chart.js

## 3. 路由定义
| 路由 | 目的 |
|-----|------|
| / | 登录/注册页面 |
| /dashboard | 仪表盘，显示项目概览和数据分析 |
| /ideas | 创意工作台，包括创意生成和头脑风暴 |
| /projects | 项目管理页面，包括任务看板和文档管理 |
| /research | 用户研究页面，包括反馈收集和# 产品经理创意工具 - 技术架构文档

## 1. 架构设计
```mermaid
graph TD
    Frontend[前端应用] --> Backend[后端服务]
    Frontend --> Supabase[Supabase服务]
    Backend --> Supabase
    Supabase --> Database[PostgreSQL数据库]
    Backend --> ExternalAPI[外部API服务]
    Frontend --> ExternalAPI
```

## 2. 技术描述
- **前端**：React@18 + TypeScript + Tailwind CSS + Vite
- **初始化工具**：vite-init
- **后端**：Express@4 + TypeScript
- **数据库**：Supabase (PostgreSQL)
- **认证**：Supabase Auth
- **存储**：Supabase Storage
- **实时**：Supabase Realtime
- **AI服务**：OpenAI API (用于创意生成)
- **状态管理**：Zustand
- **路由**：React Router
- **UI组件**：自定义组件 + Lucide图标
- **数据可视化**：Chart.js

## 3. 路由定义
| 路由 | 目的 |
|-----|------|
| / | 登录/注册页面 |
| /dashboard | 仪表盘，显示项目概览和数据分析 |
| /ideas | 创意工作台，包括创意生成和头脑风暴 |
| /projects | 项目管理页面，包括任务看板和文档管理 |
| /research | 用户研究页面，包括反馈收集和用户画像 |
| /collaboration | 协作中心，包括团队空间和讨论区