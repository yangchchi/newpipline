# 技术规格（TS）：spec_prod_f6fc97ed-b861-4bc8-a2d4-dc54838058b4

## 元信息

- 流水线：图书管理系统 图书管理-生产流水线
- 规格 ID：spec_prod_f6fc97ed-b861-4bc8-a2d4-dc54838058b4
- 关联 PRD：prd_prod_f6fc97ed-b861-4bc8-a2d4-dc54838058b4
- 状态：draft
- 更新时间：2026-07-17T21:56:05.383Z


---

# TS 正文（Markdown）

# TS

## 1. 技术栈
- 运行时：Node.js ≥22 + npm ≥10（macOS/Linux；better-sqlite3 需原生编译工具链）
- 后端：NestJS ^10.4 + TypeScript ^5.9 + @lark-apaas/fullstack-nestjs-core
- 前端：React ^19.2 + Vite ^7.3 + Ant Design ^5.24 + React Router ^6.30 + TypeScript
- 数据库：better-sqlite3 ^11.10 + Drizzle ORM 0.44.6（`local.db`）
- 端口：API 3010 / Vite 8080
- 禁止：Next.js、TypeORM、Prisma、Redis、默认 Mock First

## 2. 数据模型

### 2.1 用户表 `users`
| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | integer | PK, autoincrement | 用户ID |
| username | text | unique, not null | 用户名 |
| password | text | not null | bcrypt 加密密码 |
| name | text | not null | 姓名 |
| phone | text | nullable | 联系方式 |
| role | text | not null, default 'reader' | 角色：'admin' / 'reader' |
| is_disabled | integer | not null, default 0 | 是否禁用：0-正常，1-禁用 |
| created_at | text | not null, default current_timestamp | 创建时间 |
| updated_at | text | not null, default current_timestamp | 更新时间 |

### 2.2 图书表 `books`
| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | integer | PK, autoincrement | 图书ID |
| title | text | not null | 书名 |
| author | text | not null | 作者 |
| isbn | text | unique, not null | ISBN |
| category | text | not null | 分类 |
| publisher | text | nullable | 出版社 |
| publish_year | integer | nullable | 出版年份 |
| total_stock | integer | not null, >=0 | 库存总量 |
| available_stock | integer | not null, >=0 | 在馆数量（初始=total_stock） |
| is_deleted | integer | not null, default 0 | 逻辑删除：0-正常，1-删除 |
| created_at | text | not null, default current_timestamp | 创建时间 |
| updated_at | text | not null, default current_timestamp | 更新时间 |

### 2.3 借阅记录表 `borrow_records`
| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | integer | PK, autoincrement | 记录ID |
| reader_id | integer | FK -> users.id, not null | 读者ID |
| book_id | integer | FK -> books.id, not null | 图书ID |
| borrow_date | text | not null | 借出日期 |
| due_date | text | not null | 应还日期（借出日期+30天） |
| return_date | text | nullable | 实际归还日期 |
| status | text | not null, default 'borrowed' | 状态：'borrowed' / 'returned' |
| created_at | text | not null, default current_timestamp | 创建时间 |

### 2.4 操作日志表 `operation_logs`
| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | integer | PK, autoincrement | 日志ID |
| user_id | integer | FK -> users.id, not null | 操作人ID |
| action | text | not null | 操作类型（如：create_book, borrow, return, delete_user） |
| detail | text | nullable | 操作详情（JSON字符串） |
| created_at | text | not null, default current_timestamp | 操作时间 |

## 3. API

所有 API 前缀 `/api`，响应格式统一为 `{ success: boolean, data?: any, message?: string }`。业务错误通过全局 Exception Filter 返回 `{ success: false, message: string }`，HTTP 状态码 400/401/403/404/409。

### 3.1 认证

#### POST /api/auth/login
- 请求：`{ username: string, password: string }`
- 响应成功：`{ success: true, data: { token: string, user: { id, username, name, role } } }`
- 错误：401（用户名或密码错误 / 账号已禁用）

#### POST /api/auth/register（仅管理员可调用，暂不开放，但可预留）
- 请求：`{ username, password, name, phone?, role? }`
- 响应成功：`{ success: true, data: { id } }`
- 错误：409（用户名已存在）

### 3.2 图书管理

#### GET /api/books
- 查询参数：`keyword?`（模糊搜索书名/作者/ISBN/分类）、`sortBy?`（title / publish_year）、`sortOrder?`（asc / desc）、`page?`（默认1）、`pageSize?`（默认20）
- 响应：`{ success: true, data: { total: number, list: Book[] } }`
- 权限：所有登录用户

#### GET /api/books/:id
- 响应：`{ success: true, data: Book }`
- 错误：404（图书不存在）

#### POST /api/books
- 请求：`{ title, author, isbn, category, publisher?, publishYear?, totalStock, description? }`
- 响应成功：`{ success: true, data: { id: number, message: "新增成功" } }`
- 错误：409（ISBN已存在）、400（必填项缺失 / 库存<0）
- 权限：管理员

#### PUT /api/books/:id
- 请求：`{ title?, author?, category?, publisher?, publishYear?, totalStock?, description? }`（isbn不可修改）
- 响应成功：`{ success: true, data: { message: "编辑成功" } }`
- 错误：404（图书不存在）、400（库存<已借出数量）
- 权限：管理员

#### DELETE /api/books/:id
- 响应成功：`{ success: true, data: { message: "删除成功" } }`
- 错误：404（图书不存在）、409（有未归还借阅记录）
- 权限：管理员

### 3.3 借阅管理

#### POST /api/borrow
- 请求：`{ readerId: number, bookId: number }`
- 响应成功：`{ success: true, data: { recordId: number, dueDate: string, message: "借阅成功" } }`
- 错误：400（读者不存在/禁用/逾期/已达上限/图书不存在/已借出）
- 权限：管理员

#### POST /api/return
- 请求：`{ bookId: number }`
- 响应成功：`{ success: true, data: { recordId: number, overdueDays: number, message: "归还成功" } }`
- 错误：404（图书不存在/无借阅记录）
- 权限：管理员

#### GET /api/borrow-records
- 查询参数：`readerId?`, `bookId?`, `startDate?`, `endDate?`, `page?`, `pageSize?`
- 响应：`{ success: true, data: { total, list: BorrowRecord[] } }`
- 权限：管理员可查全部，读者仅查自己的记录（自动过滤 readerId=当前用户）

### 3.4 用户管理

#### GET /api/users
- 查询参数：`page?`, `pageSize?`
- 响应：`{ success: true, data: { total, list: User[] } }`（密码字段不返回）
- 权限：管理员

#### POST /api/users
- 请求：`{ username, password, name, phone?, role }`
- 响应成功：`{ success: true, data: { id } }`
- 错误：409（用户名已存在）
- 权限：管理员

#### PUT /api/users/:id
- 请求：`{ username?, password?, name?, phone?, role?, isDisabled? }`
- 响应成功：`{ success: true, data: { message: "操作成功" } }`
- 错误：404（用户不存在）、409（用户名冲突）
- 权限：管理员

#### DELETE /api/users/:id（禁用操作，实际为设置 isDisabled=1）
- 响应成功：`{ success: true, data: { message: "操作成功" } }`
- 权限：管理员

## 4. 核心流程

### 4.1 登录流程
1. 用户输入用户名、密码，调用 `POST /api/auth/login`。
2. 后端查询用户，bcrypt 验证密码，检查是否禁用。
3. 成功则生成 JWT（含 userId, role），返回 token 和用户信息。
4. 前端存储 token 到 localStorage，后续请求在 Authorization header 携带 `Bearer <token>`。
5. 前端根据 role 渲染不同导航菜单（管理员：全部模块；读者：图书查询、个人借阅记录）。

### 4.2 图书新增流程
1. 管理员填写表单，前端校验必填项和 ISBN 格式。
2. 调用 `POST /api/books`。
3. 后端校验 ISBN 唯一性、库存≥0，插入 books 表，available_stock = total_stock。
4. 记录操作日志（action: 'create_book', detail: 图书ID）。
5. 返回成功。

### 4.3 借阅流程
1. 管理员输入读者ID和图书ID，调用 `POST /api/borrow`。
2. 后端开启事务：
   - 校验读者存在、未禁用、无逾期、借阅数量<5。
   - 校验图书存在、未删除、available_stock > 0。
   - 使用 `SELECT ... FOR UPDATE` 锁定图书行（防止并发超借）。
   - 插入 borrow_records（status='borrowed', due_date = 当前日期+30天）。
   - 更新 books.available_stock -= 1。
   - 提交事务。
3. 记录操作日志。
4. 返回借阅记录ID和应还日期。

### 4.4 归还流程
1. 管理员输入图书ID，调用 `POST /api/return`。
2. 后端查询该图书最新一条 status='borrowed' 的记录。
3. 计算逾期天数 = max(0, 当前日期 - due_date)。
4. 更新 borrow_records：return_date=当前日期, status='returned'。
5. 更新 books.available_stock += 1。
6. 记录操作日志。
7. 返回逾期天数。

### 4.5 页面路由与导航

| 路径 | 页面文件 | 说明 | 权限 |
|------|----------|------|------|
| `/login` | `client/src/pages/Login.tsx` | 登录页 | 公开 |
| `/` | `client/src/pages/Books.tsx` | 图书列表（默认首页） | 登录 |
| `/books` | `client/src/pages/Books.tsx` | 图书列表 | 登录 |
| `/books/new` | `client/src/pages/BookForm.tsx` | 新增图书 | 管理员 |
| `/books/:id/edit` | `client/src/pages/BookForm.tsx` | 编辑图书 | 管理员 |
| `/borrow` | `client/src/pages/Borrow.tsx` | 借阅操作页 | 管理员 |
| `/return` | `client/src/pages/Return.tsx` | 归还操作页 | 管理员 |
| `/records` | `client/src/pages/BorrowRecords.tsx` | 借阅记录查询 | 管理员（全部）、读者（仅自己） |
| `/users` | `client/src/pages/Users.tsx` | 用户管理列表 | 管理员 |
| `/users/new` | `client/src/pages/UserForm.tsx` | 新增用户 | 管理员 |
| `/users/:id/edit` | `client/src/pages/UserForm.tsx` | 编辑用户 | 管理员 |

**导航配置** (`client/src/config/nav.ts`)：
- 管理员：图书管理、借阅管理、归还管理、借阅记录、用户管理
- 读者：图书查询、我的借阅记录

**路由配置** (`client/src/app.tsx`)：使用 React Router v6 的 `<Routes>` 包裹所有路由，未登录重定向到 `/login`。

## 5. 异常处理

### 5.1 统一响应格式
```typescript
// 成功
{ success: true, data: any }

// 业务错误（HTTP 400/401/403/404/409）
{ success: false, message: string }

// 系统错误（HTTP 500）
{ success: false, message: "系统繁忙，请稍后重试" }
```

### 5.2 错误规则
| 场景 | 条件 | 响应 |
|------|------|------|
| 登录失败 | 用户名不存在或密码错误 | 401 `用户名或密码错误` |
| 账号禁用 | 用户 is_disabled=1 | 401 `账号已被禁用` |
| 未登录 | 请求无有效 token | 401 `未登录` |
| 权限不足 | 读者访问管理员接口 | 403 `无权限` |
| 图书不存在 | 图书ID不存在或已逻辑删除 | 404 `图书不存在` |
| ISBN重复 | 新增/编辑时ISBN已存在 | 409 `图书已存在，请编辑或检查` |
| 库存不足 | 借阅时 available_stock ≤ 0 | 400 `图书已借出，不可借阅` |
| 读者逾期 | 读者有未归还且已过应还日期的记录 | 400 `读者有逾期图书，请先归还` |
| 借阅上限 | 读者当前借阅数量 ≥ 5 | 400 `借阅数量已达上限` |
| 库存修改冲突 | 编辑时 total_stock < 已借出数量 | 400 `库存总量不能小于已借出数量` |
| 删除冲突 | 删除时存在未归还记录 | 409 `图书有未归还记录，请先处理借阅` |
| 归还无记录 | 归还时无对应借出记录 | 404 `未找到借阅记录，请确认图书ID` |
| 用户名重复 | 新增/编辑时用户名已存在 | 409 `用户名已存在` |
| 必填项缺失 | 请求缺少必填字段 | 400 `字段 xxx 不能为空` |
| 参数校验失败 | 库存总量 < 0 等 | 400 `库存总量不能为负数` |

### 5.3 全局异常过滤器
- NestJS 全局 ExceptionFilter 捕获所有异常，返回统一格式。
- 业务异常使用 `HttpException` 或自定义 `BusinessException`。
- 未预期异常记录日志并返回 500。

## 6. 测试用例

### 6.1 图书新增
| 输入 | 期望

---

## Machine-Readable JSON（附录）

```json

```
