# 图书管理系统 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: 按 Task 顺序执行，每步完成后勾选 `- [ ]`。

**Goal:** 交付一个 Web 端图书管理系统，支持图书增删改查、借阅与归还管理、用户管理，并确保数据准确、操作简便、安全可靠。

**Architecture:** 采用前后端分离架构：前端 React + Ant Design，后端 NestJS，数据库 SQLite（better-sqlite3），通过 RESTful API 交互。所有 API 需 JWT 鉴权，使用 bcrypt 加密密码，并记录操作日志。

**Tech Stack:** Node.js ≥22, NestJS ^10.4, TypeScript ^5.9, React ^19.2, Vite ^7.3, Ant Design ^5.24, React Router ^6.30, better-sqlite3 ^11.10, Drizzle ORM 0.44.6. API 端口 3010，前端端口 8080。

---

## 0. 执行约定（必须先完成）

**Files:** `package.json` (根目录), `server/`, `client/`

- [ ] **Step 1: 确认项目结构并安装依赖**
  - Run: 在项目根目录执行 `npm install`，确保 `server/` 和 `client/` 子目录各自有 `package.json` 且依赖安装完整。
  - Expected: 无错误，`node_modules` 存在于各目录。

- [ ] **Step 2: 检查数据库连接与迁移工具**
  - Run: 检查 `server/database/schema.ts` 是否存在，Drizzle ORM 配置正确，执行 `npx drizzle-kit push` 生成 `local.db`。
  - Expected: 数据库文件 `local.db` 生成，包含所有表（users, books, borrow_records, operation_logs）。

- [ ] **Step 3: 启动后端服务**
  - Run: `cd server && npm run start:dev`，监听 3010 端口。
  - Expected: 控制台输出 `Nest application successfully started`，无报错，`http://localhost:3010/api` 可访问（返回 404 或 JSON）。

- [ ] **Step 4: 启动前端开发服务器**
  - Run: `cd client && npm run dev`，Vite 启动于 8080。
  - Expected: 浏览器打开 `http://localhost:8080` 显示 React 页面（可能空白，但无构建错误）。

---

### Task 1: 数据库 Schema 与基础配置

**Files:** `server/database/schema.ts`, `server/database/db.ts`, `drizzle.config.ts`

- [ ] **Step 1: 定义 users 表**
  - Run: 在 `schema.ts` 中按 TS 2.1 定义 users 表结构，包含 id, username, password, name, phone, role, is_disabled, created_at, updated_at。
  - Expected: 编译通过，`drizzle-kit push` 生成 users 表。

- [ ] **Step 2: 定义 books 表**
  - Run: 在 `schema.ts` 中按 TS 2.2 定义 books 表，包含 id, title, author, isbn, category, publisher, publish_year, total_stock, available_stock, is_deleted, created_at, updated_at。
  - Expected: 生成 books 表，isbn 唯一索引。

- [ ] **Step 3: 定义 borrow_records 表**
  - Run: 按 TS 2.3 定义，含 id, reader_id, book_id, borrow_date, due_date, return_date, status, created_at；添加外键约束 reader_id→users, book_id→books。
  - Expected: 生成 borrow_records 表，外键生效。

- [ ] **Step 4: 定义 operation_logs 表**
  - Run: 按 TS 2.4 定义，含 id, user_id, action, detail, created_at，外键 user_id→users。
  - Expected: 生成 operation_logs 表。

- [ ] **Step 5: 配置 Drizzle 数据库连接**
  - Run: 在 `db.ts` 中初始化 Drizzle 实例，使用 better-sqlite3 驱动，导出 `db` 对象。
  - Expected: 在 NestJS 模块中可注入 `db`，无连接错误。

---

### Task 2: 认证模块 (JWT + bcrypt)

**Files:** `server/modules/auth/auth.module.ts`, `server/modules/auth/auth.controller.ts`, `server/modules/auth/auth.service.ts`, `server/modules/auth/jwt.strategy.ts`, `server/modules/auth/guards/`

- [ ] **Step 1: 实现登录接口 `POST /api/auth/login`**
  - Run: 创建 AuthController 和 AuthService，接收 username/password，查询用户，bcrypt 验证密码，检查 is_disabled，生成 JWT (含 userId, role)，返回 token 和用户信息。
  - Expected: 使用 Postman 或 curl 测试，正确凭证返回 `{ success: true, data: { token, user } }`，错误凭证返回 401 错误信息。

- [ ] **Step 2: 实现 JWT 策略与守卫**
  - Run: 创建 JwtStrategy 验证 token，提取 payload；创建 JwtAuthGuard 用于全局或路由保护；创建 RolesGuard 检查角色。
  - Expected: 未带 token 的请求返回 401，无权限角色返回 403。

- [ ] **Step 3: 前端登录页面**
  - Run: 创建 `client/src/pages/Login.tsx`，包含表单，调用 `/api/auth/login`，成功后将 token 存入 localStorage，跳转首页。
  - Expected: 登录成功跳转，失败显示错误提示。

- [ ] **Step 4: 前端路由守卫与权限控制**
  - Run: 在 `client/src/app.tsx` 中配置 React Router，未登录重定向到 `/login`；根据角色控制导航菜单（读取 `client/src/config/nav.ts`）。
  - Expected: 未登录无法访问任何页面；管理员可见全部菜单，读者仅可见图书查询、我的借阅。

---

### Task 3: 图书管理 API 与前端页面

**Files:** `server/modules/books/books.module.ts`, `server/modules/books/books.controller.ts`, `server/modules/books/books.service.ts`, `client/src/pages/Books.tsx`, `client/src/pages/BookForm.tsx`

- [ ] **Step 1: 实现图书查询 `GET /api/books` 和 `GET /api/books/:id`**
  - Run: 创建 BooksController，支持 keyword 模糊搜索（书名/作者/ISBN/分类），sortBy/sortOrder 排序，分页；返回 total 和 list，排除已删除图书。
  - Expected: 查询返回正确分页数据，`/api/books/1` 返回单本图书或 404。

- [ ] **Step 2: 实现图书新增 `POST /api/books`**
  - Run: 校验必填项，ISBN 唯一性，库存≥0，插入书籍，available_stock=total_stock，记录操作日志（action: 'create_book'）。
  - Expected: 成功返回新增图书 ID，重复 ISBN 返回 409。

- [ ] **Step 3: 实现图书编辑 `PUT /api/books/:id`**
  - Run: 校验图书存在且未删除，只允许修改非 ISBN 字段，库存修改时确保 total_stock ≥ 已借出数量，记录操作日志。
  - Expected: 成功返回编辑成功，库存不足时返回 400。

- [ ] **Step 4: 实现图书删除 `DELETE /api/books/:id`**
  - Run: 检查图书存在，且无未归还借阅记录（status='borrowed'），执行逻辑删除（is_deleted=1），记录日志。
  - Expected: 删除后图书不在查询列表，有未归还记录时返回 409。

- [ ] **Step 5: 前端图书列表页**
  - Run: 创建 `Books.tsx`，使用 Ant Design Table 展示图书列表，支持搜索、排序、分页；管理员可见新增/编辑/删除按钮，读者只能查看。
  - Expected: 数据加载正确，交互流畅，响应式。

- [ ] **Step 6: 前端新增/编辑图书表单**
  - Run: 创建 `BookForm.tsx`，复用表单，区分新增和编辑模式；校验必填项，ISBN 格式，库存≥0；提交调用对应 API。
  - Expected: 新增/编辑后跳转列表并刷新，ISBN 不可修改（编辑时禁止）。

---

### Task 4: 借阅与归还管理

**Files:** `server/modules/borrow/borrow.module.ts`, `server/modules/borrow/borrow.controller.ts`, `server/modules/borrow/borrow.service.ts`, `client/src/pages/Borrow.tsx`, `client/src/pages/Return.tsx`, `client/src/pages/BorrowRecords.tsx`

- [ ] **Step 1: 实现借阅操作 `POST /api/borrow`**
  - Run: 在事务中：校验读者存在、未禁用、无逾期（未归还且 due_date < 当前日期）、借阅数量<5；校验图书存在、未删除、available_stock>0；使用行锁更新 available_stock 减1；插入 borrow_records；记录操作日志。
  - Expected: 并发借阅同一本书不会超借，返回借阅记录 ID 和应还日期；不满足条件时返回对应错误。

- [ ] **Step 2: 实现归还操作 `POST /api/return`**
  - Run: 查询图书最新一条 status='borrowed' 的记录，计算逾期天数，更新 return_date 和 status='returned'，books.available_stock 加1，记录操作日志。
  - Expected: 归还成功返回逾期天数；无借阅记录返回 404。

- [ ] **Step 3: 实现借阅记录查询 `GET /api/borrow-records`**
  - Run: 支持 readerId, bookId, 日期范围筛选，分页；管理员可查全部，读者自动过滤为当前用户。
  - Expected: 返回正确记录，读者只能看到自己的记录。

- [ ] **Step 4: 前端借阅操作页**
  - Run: 创建 `Borrow.tsx`，输入读者ID和图书ID，提交借阅；显示结果或错误提示。
  - Expected: 操作成功显示应还日期，失败显示具体原因。

- [ ] **Step 5: 前端归还操作页**
  - Run: 创建 `Return.tsx`，输入图书ID，提交归还；显示逾期天数。
  - Expected: 归还成功提示，并显示逾期天数。

- [ ] **Step 6: 前端借阅记录查询页**
  - Run: 创建 `BorrowRecords.tsx`，支持筛选条件，分页列表展示；管理员可查看全部，读者仅显示自己的记录。
  - Expected: 查询结果准确，支持导出按钮（后续迭代）。

---

### Task 5: 用户管理 API 与前端页面

**Files:** `server/modules/users/users.module.ts`, `server/modules/users/users.controller.ts`, `server/modules/users/users.service.ts`, `client/src/pages/Users.tsx`, `client/src/pages/UserForm.tsx`

- [ ] **Step 1: 实现用户列表 `GET /api/users` 和新用户创建 `POST /api/users`**
  - Run: 列表支持分页，返回不包含密码字段；创建时校验用户名唯一，密码 bcrypt 加密，角色为 admin/reader。
  - Expected: 返回用户列表，创建成功返回新用户 ID。

- [ ] **Step 2: 实现用户编辑 `PUT /api/users/:id` 和禁用 `DELETE /api/users/:id`**
  - Run: 编辑时支持修改信息，用户名唯一性校验，密码可选修改；禁用操作实际设置 is_disabled=1，记录日志。
  - Expected: 编辑成功，禁用后该用户无法登录/借阅。

- [ ] **Step 3: 前端用户管理列表页**
  - Run: 创建 `Users.tsx`，展示用户列表，支持新增、编辑、禁用操作。
  - Expected: 列表正确渲染，操作按钮触发相应页面。

- [ ] **Step 4: 前端新增/编辑用户表单**
  - Run: 创建 `UserForm.tsx`，包含用户名、密码、姓名、联系方式、角色选择；新增时密码必填，编辑时可选。
  - Expected: 新增/编辑后跳转列表，禁用用户时提示确认。

---

### Task 6: 全局异常处理、日志与安全加固

**Files:** `server/common/filters/`, `server/interceptors/`, `server/common/guards/`, `server/middleware/`

- [ ] **Step 1: 实现全局异常过滤器**
  - Run: 在 NestJS 中创建 AllExceptionsFilter，捕获所有异常，返回统一格式 `{ success: false, message }`，业务异常使用 HttpException，系统异常记录日志后返回 500。
  - Expected: 所有 API 错误响应格式统一，不再暴露原生错误。

- [ ] **Step 2: 输入校验与防注入**
  - Run: 在 DTO 中使用 class-validator 进行参数校验（必填、格式）；使用 Drizzle ORM 参数化查询防止 SQL 注入；前端对用户输入进行 XSS 过滤（如使用 DOMPurify 或后端转义）。
  - Expected: 非法输入返回 400，XSS 脚本被转义。

- [ ] **Step 3: 操作日志记录**
  - Run: 在关键操作（图书增删改、借阅、归还、用户管理）的 service 中调用日志记录方法，写入 operation_logs 表。
  - Expected: 每次操作后数据库有对应日志记录。

---

### Task 7: 集成测试与验收

**Files:** `tests/` (可选，但需执行手动或自动化测试)

- [ ] **Step 1: 端到端流程测试**
  - Run: 按照功能规格，测试以下场景：
    1. 管理员登录 → 新增图书 → 编辑图书 → 删除图书 → 查询图书。
    2. 管理员创建读者 → 读者登录 → 查看图书 → 管理员代借阅 → 归还 → 查看借阅记录。
    3. 异常用例：重复 ISBN、库存不足、逾期读者、禁用用户、并发借阅。
  - Expected: 所有流程符合 FS 验收标准，错误信息准确。

- [ ] **Step 2: 性能与安全测试**
  - Run: 使用工具（如 Postman Runner）模拟 50 并发借阅同一本书，检查是否出现超借；模拟 1000 条图书数据下查询响应时间 ≤ 1 秒。
  - Expected: 无超借，查询性能达标，密码加密存储，JWT 鉴权有效。

- [ ] **Step 3: 前端兼容性测试**
  - Run: 在 Chrome、Firefox、Edge 最新版本中打开系统，测试所有页面