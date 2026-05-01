# WebRTC Chat Room Demo — 实施计划

> 基于 spec.md，拆分为可独立执行、可验证的小步骤。每个步骤产出明确，可单独测试。

---

## Phase 0: 项目初始化

### 0.1 仓库初始化

- [ ] 创建 monorepo 根目录结构：`chat-client/`、`chat-server/`、`spec.md`、`plan.md`
- [ ] 根目录添加 `.gitignore`（覆盖 Rust target/、node_modules/、dist/、.env 等）
- [ ] 根目录添加 `README.md`（项目简介、快速启动命令）

### 0.2 前端项目初始化

- [ ] 使用 pnpm 初始化项目：`pnpm create vite@latest client -- --template react-ts`
- [ ] 安装 TypeScript：`pnpm add -D typescript`，确认 `tsconfig.json` 配置正确
- [ ] 安装 Tailwind CSS 4.x：按官方 Vite 集成指南配置
- [ ] 初始化 shadcn/ui：`pnpm dlx shadcn@latest init`，配置 `components.json`
- [ ] 安装核心依赖：`pnpm add zustand @tanstack/react-router @tanstack/react-query`
- [ ] 安装 TanStack Router Vite 插件：`pnpm add -D @tanstack/router-plugin`，配置 `vite.config.ts`
- [ ] 验证：`pnpm dev` 启动成功，页面正常渲染

### 0.3 后端项目初始化

- [ ] 使用 Cargo 初始化：`cargo init server`
- [ ] 配置 `Cargo.toml` 依赖：axum, tokio, serde, serde_json, uuid, tracing, tracing-subscriber, jsonwebtoken, tower-http (cors)
- [ ] 创建 `src/main.rs` 最简 Axum 服务（返回 "hello"）
- [ ] 创建 `.env.example` 列出所有环境变量
- [ ] 验证：`cargo run` 启动成功，`curl localhost:3000` 返回响应

### 0.4 数据库初始化

- [ ] 创建 PostgreSQL 数据库：`createdb hello_webrtc`
- [ ] 编写 `chat-server/migrations/001_init.sql`（按 spec 3.x 数据模型）
- [ ] 执行迁移脚本，确认 4 张表和索引创建成功
- [ ] 验证：`\dt` 查看 users, rooms, room_participants, messages 表均存在

---

## Phase 1: 后端基础层

### 1.1 配置与错误处理

- [ ] 编写 `chat-server/src/config.rs`：从环境变量读取 DATABASE_URL、JWT_SECRET、SERVER_ADDR、STUN_URL，提供默认值
- [ ] 编写 `chat-server/src/error.rs`：定义 AppError 枚举（NotFound, Unauthorized, BadRequest, Forbidden, RoomFull, UserBanned, Internal），实现 IntoResponse，统一 JSON 错误格式 `{ code, message }`
- [ ] 验证：手动构造错误响应，确认 JSON 格式符合 spec

### 1.2 数据模型（SQLx）

- [ ] 编写 `chat-server/src/models/user.rs`：User 模型（含 site_role, is_banned, is_muted, muted_until, report_count），对应 users 表；SiteRole 枚举（Admin, User）
- [ ] 编写 `chat-server/src/models/room.rs`：Room 模型（含 is_active），对应 rooms 表
- [ ] 编写 `chat-server/src/models/participant.rs`：Participant 模型，对应 room_participants 表，定义 Role 枚举（owner, co_host, member）及权限辅助方法
- [ ] 编写 `chat-server/src/models/message.rs`：Message 模型，对应 messages 表，定义 MessageType 枚举（text, system）
- [ ] 编写 `chat-server/src/models/report.rs`：Report 模型，对应 reports 表，定义 ReportReason 枚举（spam, harassment, inappropriate, other）
- [ ] 编写 `chat-server/src/models/mod.rs`：导出所有模型
- [ ] 验证：编译通过，模型字段与迁移 SQL 一一对应

### 1.3 数据库迁移 — 角色系统

- [ ] 编写 `chat-server/migrations/002_add_role_system.sql`：
  - ALTER TABLE users ADD site_role VARCHAR(16) DEFAULT 'user'
  - ALTER TABLE users ADD is_banned BOOLEAN DEFAULT false
  - ALTER TABLE rooms ADD is_active BOOLEAN DEFAULT true
  - ALTER TABLE room_participants ADD CHECK 约束 (role IN ('owner', 'co_host', 'member'))
  - CREATE UNIQUE INDEX idx_room_active_owner (room_id) WHERE role = 'owner' AND left_at IS NULL
  - CREATE INDEX idx_room_participants_role_joined (room_id, role, joined_at) WHERE left_at IS NULL
- [ ] 验证：执行迁移，确认新列和索引创建成功

### 1.4 数据库迁移 — 举报与禁言系统

- [ ] 编写 `chat-server/migrations/003_add_reports_and_mute.sql`：
  - ALTER TABLE users ADD is_muted BOOLEAN DEFAULT false
  - ALTER TABLE users ADD muted_until TIMESTAMPTZ
  - ALTER TABLE users ADD report_count INTEGER DEFAULT 0
  - CREATE TABLE reports (id, room_id, reporter_id, target_user_id, reason, detail, created_at)
  - reason 枚举 CHECK 约束: 'spam', 'harassment', 'inappropriate', 'other'
  - UNIQUE (room_id, reporter_id, target_user_id) — 同房间同举报者对同用户只能举报一次
  - CREATE INDEX idx_reports_target_user ON reports(target_user_id)
- [ ] 验证：执行迁移，确认 reports 表和 users 新列创建成功

### 1.4 JWT 认证中间件

- [ ] 编写 `chat-server/src/middleware/auth.rs`：
  - `generate_token(user_id) -> String`：生成 JWT
  - `AuthUser` extractor：从 Authorization header 解析并验证 JWT，提取 user_id
- [ ] 验证：编写单元测试，生成 token → 解析 token → 确认 user_id 一致

### 1.5 AppState 与数据库连接

- [ ] 在 `chat-server/src/main.rs` 中定义 `AppState` 结构体：
  ```rust
  #[derive(Clone)]
  pub struct AppState {
      pub db: sqlx::PgPool,
      pub hub: SharedHub,
      pub config: Config,
  }
  ```
- [ ] 初始化 PgPool，运行迁移，将 AppState 传入 Router
- [ ] 验证：启动服务，数据库连接正常

### 1.6 用户 API

- [ ] 编写 `chat-server/src/handlers/user.rs`：
  - `POST /api/v1/users`：接收 `{ username }`，校验用户名（2-32字符，仅字母数字下划线中文），IP 限流（每分钟5次），查找或创建用户（site_role='user', is_banned=false），检查 is_banned，返回 `{ user, token }`
  - `GET /api/v1/users/:id`：需认证，返回用户信息
  - `POST /api/v1/users/:id/ban`：需认证 + site admin，封禁用户
  - `POST /api/v1/users/:id/mute`：需认证 + site admin，禁言用户（可选 duration_minutes，默认30分钟）
  - `POST /api/v1/users/:id/unmute`：需认证 + site admin，解除禁言
- [ ] 在 `main.rs` 中注册路由
- [ ] 验证：curl 创建用户返回 token，curl 带 token 查询用户返回正确数据，限流生效

### 1.7 房间 API

- [ ] 编写 `chat-server/src/handlers/room.rs`：
  - `POST /api/v1/rooms`：需认证，创建房间，创建者自动成为 owner
  - `GET /api/v1/rooms`：需认证，分页返回活跃房间列表（is_active=true）
  - `GET /api/v1/rooms/:id`：需认证，返回房间详情 + 参与者列表
  - `DELETE /api/v1/rooms/:id`：需认证，仅 owner 或 site admin 可解散
- [ ] 编写房间成员操作：
  - `POST /api/v1/rooms/:id/join`：需认证，加入房间（检查人数上限、is_banned），默认 role=member
  - `POST /api/v1/rooms/:id/leave`：需认证，离开房间，触发自动晋升逻辑
- [ ] 编写角色管理 API：
  - `PUT /api/v1/rooms/:id/role`：需认证，仅 owner 可修改角色（指定/撤销 co_host）
  - `POST /api/v1/rooms/:id/transfer`：需认证，仅 owner 可转让所有权
  - `POST /api/v1/rooms/:id/kick`：需认证，owner/co_host 可踢出成员
- [ ] 在 `main.rs` 中注册路由
- [ ] 验证：curl 完整走通 创建房间 → 加入房间 → 修改角色 → 踢出成员 → 离开房间 → 解散房间

### 1.8 举报与禁言系统

- [ ] 编写 `chat-server/src/handlers/admin.rs`：
  - `GET /api/v1/admin/reports`：需认证 + site admin，分页查询举报列表
  - `POST /api/v1/admin/reports/:id/review`：需认证 + site admin，处理举报（dismiss/mute/ban）
- [ ] 在 `chat-server/src/handlers/room.rs` 中新增举报接口：
  - `POST /api/v1/rooms/:id/report`：需认证 + owner/co_host，举报房间内用户
    - 校验举报者角色、不能举报自己、不能举报 owner
    - 检查唯一约束（同房间同举报者对同用户只能举报一次）
    - INSERT INTO reports
    - UPDATE users SET report_count = report_count + 1
    - 若 report_count >= REPORT_MUTE_THRESHOLD → 自动禁言（is_muted=true, muted_until=now()+30min）
    - 广播 `user_muted` 信令
- [ ] 在 `main.rs` 中注册新路由
- [ ] 验证：curl 举报用户 → report_count 增加 → 达到阈值自动禁言 → 管理员处理举报

### 1.9 消息发送校验

- [ ] 在 `chat-server/src/ws/session.rs` 的 `handle_chat_message` 中添加校验：
  - 检查 `is_muted` → 返回 `error { code: "USER_MUTED" }`
  - 检查 `is_banned` → 返回 `error { code: "USER_BANNED" }`
  - 检查消息长度 <= MAX_MESSAGE_LENGTH → 返回 `error { code: "MESSAGE_TOO_LONG" }`
  - 消息频率限制：每用户每房间每秒最多 3 条（Hub 内存计数器）
- [ ] 验证：禁言用户发送消息收到错误响应，超长消息被拒绝

### 1.10 注册限流

- [ ] 在 `chat-server/src/handlers/user.rs` 中实现 IP 限流：
  - 使用 `Arc<Mutex<HashMap<IpAddr, RateLimitInfo>>>` 记录每 IP 请求次数
  - `RateLimitInfo { count: u32, window_start: Instant }`
  - 超过 RATE_LIMIT_REGISTER_PER_MINUTE 返回 429 Too Many Requests
- [ ] 从 Axum 请求中提取客户端 IP（使用 `ConnectInfo` 或 `X-Forwarded-For` header）
- [ ] 验证：同一 IP 短时间内多次注册返回 429

### 1.11 配置扩展

- [ ] 在 `chat-server/src/config.rs` 中添加环境变量：
  - `REPORT_MUTE_THRESHOLD`：默认 3
  - `REPORT_MUTE_DURATION_MINUTES`：默认 30
  - `RATE_LIMIT_REGISTER_PER_MINUTE`：默认 5
  - `RATE_LIMIT_MESSAGE_PER_SECOND`：默认 3
  - `MAX_MESSAGE_LENGTH`：默认 2000
- [ ] 验证：环境变量正确读取，默认值生效

- [ ] 在 `leave_room` handler 中实现自动晋升：
  1. 数据库事务中设置 left_at = now()
  2. 若离开者为 owner：
     a. 查询最早加入的 co_host → 晋升为 owner
     b. 若无 co_host → 查询最早加入的 member → 晋升为 owner
     c. 若无其他参与者 → 设置 is_active = false（解散房间）
  3. 通过 Hub 广播 role_changed / owner_transferred / room_dissolved
- [ ] 验证：测试三种场景（co_host晋升、member晋升、房间解散）

### 1.9 消息 API

- [ ] 编写 `chat-server/src/handlers/message.rs`：
  - `GET /api/v1/rooms/:id/messages`：需认证，游标分页（before + limit=50），返回 `{ messages[], has_more }`
- [ ] 在 `main.rs` 中注册路由
- [ ] 验证：curl 查询空房间消息返回空列表，手动插入消息后分页正常

### 1.10 CORS 与路由整合

- [ ] 在 `main.rs` 中配置 `tower_http::cors`，开发环境允许 `localhost:5173`
- [ ] 整合所有路由到 `axum::Router`，挂载 `/api/v1` 前缀
- [ ] 添加健康检查端点 `GET /health`
- [ ] 验证：前端开发服务器跨域请求成功

---

## Phase 2: 后端 WebSocket 信令

### 2.1 信令协议定义

- [ ] 编写 `chat-server/src/ws/protocol.rs`：
  - 定义 `ClientMessage` 枚举，覆盖 spec 4.2 所有消息类型（含 update_role, kick_user）
  - 定义 `ServerMessage` 枚举，覆盖所有消息类型（含 user_kicked, role_changed, room_dissolved, owner_transferred）
  - UserJoined 消息增加 role 字段
  - 实现 Serialize/Deserialize，确保 `type` 字段正确序列化/反序列化
- [ ] 验证：单元测试确认 JSON ↔ 枚举双向转换正确

### 2.2 WebSocket Hub（含角色追踪）

- [ ] 编写 `chat-server/src/ws/hub.rs`：
  - `ParticipantInfo` 结构体：`{ sender: Sender, role: Role }`
  - `Room` 结构体：`participants: HashMap<Uuid, ParticipantInfo>`
  - `Hub` 结构体：`rooms: HashMap<Uuid, Room>`
  - `handle_join(room_id, user_id, role, sender)`：加入房间，返回参与者列表（含角色）
  - `handle_leave(room_id, user_id)` → `LeaveResult { room_empty, left_user_role }`
  - `handle_offer(from, target, sdp)`：转发 Offer 给 target
  - `handle_answer(from, target, sdp)`：转发 Answer 给 target
  - `handle_ice_candidate(from, target, candidate)`：转发 ICE Candidate 给 target
  - `handle_chat(room_id, user_id, content)`：广播 `chat_message`
  - `get_role(room_id, user_id)` → `Option<Role>`
  - `set_role(room_id, user_id, role)`：更新内存中的角色
  - `is_owner(room_id, user_id)` → `bool`
  - `is_co_host_or_above(room_id, user_id)` → `bool`
  - `remove_user(room_id, user_id)` → `bool`：踢出用户
- [ ] Hub 使用 `Arc<RwLock<Hub>>` 包装，跨连接共享
- [ ] 验证：单元测试模拟角色变更场景

### 2.3 WebSocket Session

- [ ] 编写 `chat-server/src/ws/session.rs`：
  - `ws_handler`：Axum WebSocket upgrade handler，从 query 参数提取 token 并验证
  - `Session::run()`：消息循环，接收客户端消息 → 解析 → 调用 Hub 方法 + 数据库操作；同时监听 Hub 推送 → 发送给客户端
  - 心跳：服务端 60s 无消息则断开连接
  - 断线处理：自动从所有房间离开，触发自动晋升
- [ ] 编写 `chat-server/src/ws/mod.rs`：导出 hub, session, protocol
- [ ] 在 `main.rs` 中注册 `/ws` 路由，注入 AppState
- [ ] 验证：使用 `wscat` 或 Postman WebSocket 连接，发送 join_room 信令，收到 room_joined 响应

### 2.4 端到端信令测试

- [ ] 使用两个 WebSocket 客户端模拟 A、B 用户：
  1. A 创建房间并加入 → 收到 room_joined（role=owner）
  2. B 加入房间 → A 收到 user_joined（role=member），B 收到 room_joined（含参与者列表及角色）
  3. A 将 B 提升为 co_host → B 收到 role_changed
  4. A 发送 offer → B 收到 offer
  5. B 发送 answer → A 收到 answer
  6. 双方交换 ice_candidate
  7. A 发送 chat_message → B 收到 chat_message
  8. A 踢出 B → B 收到 user_kicked
  9. A 离开 → B 收到 user_left + owner_transferred（B 晋升为 owner）
- [ ] 验证：所有信令消息按预期流转，角色变更正确

---

## Phase 3: 前端基础层

### 3.1 类型定义与 API 封装

- [ ] 编写 `chat-client/src/types/index.ts`：
  - 定义 SiteRole（admin, user）、ParticipantRole（owner, co_host, member）
  - 定义 User（含 siteRole, isBanned）、Room（含 isActive）、Participant、Message
  - 定义 ClientSignalMessage（含 update_role, kick_user）
  - 定义 ServerSignalMessage（含 user_kicked, role_changed, room_dissolved, owner_transferred）
  - UserJoined 增加 role 字段
  - 定义 RoomPermissions 接口和 getPermissions() 工具函数
- [ ] 编写 `chat-client/src/lib/permissions.ts`：权限计算逻辑
- [ ] 编写 `chat-client/src/lib/api.ts`：
  - 封装 `fetchAPI(method, path, body?)`，自动携带 JWT token、处理错误
  - 实现：createUser, getUser, createRoom, getRooms, getRoom, deleteRoom, joinRoom, leaveRoom, getMessages
  - 新增：updateRole, transferOwnership, kickParticipant, banUser
- [ ] 验证：在浏览器控制台手动调用 API 函数，确认与后端交互正常

### 3.2 TanStack Router 路由配置

- [ ] 编写 `chat-client/src/routes/__root.tsx`：根布局，包含 `<Outlet />`
- [ ] 编写 `chat-client/src/routes/index.tsx`：大厅页，占位内容
- [ ] 编写 `chat-client/src/routes/room.$roomId.tsx`：房间页，占位内容
- [ ] 配置 Vite 插件自动生成 `routeTree.gen.ts`
- [ ] 编写 `chat-client/src/main.tsx`：挂载 RouterProvider + QueryClientProvider
- [ ] 验证：`/` 渲染大厅页，`/room/xxx` 渲染房间页，路由切换正常

### 3.3 Zustand 状态管理

- [ ] 编写 `chat-client/src/stores/user-store.ts`：
  - state: `user`, `token`, `isAdmin`
  - actions: `login(username)`, `logout()`, `loadFromStorage()`
  - 登录成功后持久化 token 到 localStorage，计算 isAdmin
- [ ] 编写 `chat-client/src/stores/room-store.ts`：
  - state: `rooms`, `currentRoom`, `participants`, `currentUserRole`
  - actions: `fetchRooms()`, `createRoom()`, `joinRoom()`, `leaveRoom()`, `setCurrentUserRole()`, `updateParticipantRole()`, `dissolveCurrentRoom()`, `reset()`
- [ ] 验证：在组件中使用 store，确认状态更新触发重渲染

### 3.4 shadcn/ui 组件安装

- [ ] 安装项目所需 shadcn/ui 组件：`pnpm dlx shadcn@latest add button input card dialog scroll-area avatar badge separator tooltip dropdown-menu`
- [ ] 验证：在页面中渲染 Button 组件，确认样式正常

---

## Phase 4: 前端核心功能 — 大厅页

### 4.1 登录功能

- [ ] 编写 `LobbyPage.tsx` 登录区域：
  - 用户名输入框 + 登录按钮
  - 调用 `createUser` API，存储 user + token 到 user-store
  - 已登录时隐藏登录区域，显示用户信息
- [ ] 验证：输入用户名 → 登录成功 → 页面显示用户名，刷新后从 localStorage 恢复

### 4.2 房间列表

- [ ] 编写 `RoomList.tsx`：使用 TanStack Query 轮询获取房间列表（5s 间隔）
- [ ] 编写 `RoomCard.tsx`：显示房间名称、当前人数/最大人数、创建者
- [ ] 点击 RoomCard → 调用 `joinRoom` → 跳转到 `/room/$roomId`
- [ ] 验证：创建多个房间后，大厅页展示列表，点击可跳转

### 4.3 创建房间

- [ ] 编写创建房间 Dialog：
  - 房间名称输入框
  - 最大参与人数选择（默认 8）
  - 确认创建 → 调用 `createRoom` API → 自动加入 → 跳转到房间页
- [ ] 验证：创建房间成功后跳转到房间页，大厅列表出现新房间

---

## Phase 5: 前端核心功能 — 信令与 WebRTC

### 5.1 useSignaling Hook

- [ ] 编写 `chat-client/src/hooks/useSignaling.ts`：
  - 建立 WebSocket 连接（携带 token）
  - `send(type, payload)`：序列化并发送
  - `on(type, callback)`：注册消息监听，返回 unsubscribe 函数
  - 自动重连：断线后指数退避重连（1s → 2s → 4s → 最大 30s）
  - 心跳：每 30s 发送 ping
  - 处理新消息类型：role_changed, owner_transferred, user_kicked, room_dissolved
- [ ] 验证：连接后发送 join_room，收到 room_joined 响应

### 5.2 useMedia Hook

- [ ] 编写 `chat-client/src/hooks/useMedia.ts`：
  - `startCamera()`：获取本地视频+音频流
  - `toggleAudio()`：切换音频轨道 enabled
  - `toggleVideo()`：切换视频轨道 enabled
  - `startScreenShare()` / `stopScreenShare()`：屏幕共享（替换视频轨道）
  - 返回 `localStream` 供渲染
- [ ] 验证：进入房间页后浏览器弹出媒体权限弹窗，授权后看到本地视频

### 5.3 useWebRTC Hook

- [ ] 编写 `chat-client/src/stores/webrtc-store.ts`：
  - state: `localStream`, `remoteStreams` (Map<userId, MediaStream>), `peerConnections` (Map<userId, RTCPeerConnection>)
- [ ] 编写 `chat-client/src/hooks/useWebRTC.ts`：
  - `createPeerConnection(userId)`：创建 RTCPeerConnection，配置 STUN 服务器
  - `createOffer(userId)`：创建 Offer → setLocalDescription → 通过信令发送
  - `createAnswer(userId, offer)`：setRemoteDescription(offer) → createAnswer → setLocalDescription → 发送
  - `addIceCandidate(userId, candidate)`：添加远端 ICE Candidate
  - 监听 `onicecandidate` → 通过信令转发
  - 监听 `ontrack` → 存入 remoteStreams
  - `cleanup()`：关闭所有 PeerConnection，释放流
- [ ] 将 useWebRTC 与 useSignaling 联动：
  - 收到 `user_joined` → 对新用户 createOffer
  - 收到 `offer` → createAnswer
  - 收到 `answer` → setRemoteDescription
  - 收到 `ice_candidate` → addIceCandidate
- [ ] 验证：两个浏览器标签页加入同一房间，双方视频互通

### 5.4 ICE 重连

- [ ] 在 useWebRTC 中监听 `oniceconnectionstatechange`：
  - 状态为 `failed` 或 `disconnected` 时触发 ICE restart
  - 最多重试 3 次，间隔 2s
  - 超过重试次数后提示用户连接断开
- [ ] 验证：模拟网络抖动（Chrome DevTools → Network → Offline），确认自动重连

---

## Phase 6: 前端房间页 UI

### 6.1 视频网格

- [ ] 编写 `VideoGrid.tsx`：
  - 根据参与者数量动态计算网格布局（1人全屏、2人并排、3-4人 2x2、5-6人 2x3、7-8人 2x4）
  - 使用 CSS Grid 实现，响应式适配
- [ ] 编写 `VideoTile.tsx`：
  - 渲染 `<video>` 元素，autoPlay + playsInline
  - 本地视频镜像翻转（`transform: scaleX(-1)`）
  - 无视频时显示 UserAvatar 占位
  - 显示用户名 + 音频/视频状态图标 + RoleBadge
- [ ] 验证：1-4 人场景下视频网格布局正确，本地视频镜像

### 6.2 角色相关组件

- [ ] 编写 `RoleBadge.tsx`：
  - owner：金色/琥珀色徽章，显示 "Owner" 或皇冠图标
  - co_host：蓝色徽章，显示 "Co-host" 或盾牌图标
  - member：不显示徽章（或灰色 "Member"）
  - 使用 shadcn/ui Badge 组件
- [ ] 编写 `ParticipantList.tsx`：
  - 按角色排序：owner → co_host → member
  - 每行显示：头像 + 用户名 + RoleBadge
  - 操作菜单（DropdownMenu）：根据当前用户权限显示
    - Owner 看到：提升为 Co-host / 降级为 Member / 转让所有权 / 踢出
    - Co-host 看到：踢出 Member
    - Member 看到：无操作
  - 使用 `getPermissions()` 判断权限
- [ ] 编写 `RoomHeader.tsx`：
  - 显示房间名称
  - 当前用户角色指示
  - Owner/Admin 看到「解散房间」按钮
- [ ] 验证：角色徽章正确显示，操作菜单根据权限正确显示/隐藏

### 6.3 工具栏

- [ ] 编写 `Toolbar.tsx`：
  - 麦克风开关按钮（调用 toggleAudio）
  - 摄像头开关按钮（调用 toggleVideo）
  - 屏幕共享按钮（调用 startScreenShare / stopScreenShare）
  - 离开房间按钮（调用 leaveRoom + cleanup → 跳转大厅）
  - 按钮使用 shadcn/ui Button + Tooltip
- [ ] 验证：各按钮功能正常，状态切换时图标反馈正确

### 6.4 聊天面板

- [ ] 编写 `ChatPanel.tsx`：
  - 消息列表：使用 shadcn ScrollArea，自动滚动到底部
  - 消息气泡：区分自己/他人，显示用户名 + 时间
  - 系统消息：居中灰色文本
    - "xxx 加入了房间"
    - "xxx 被提升为副管理员"
    - "所有权已从 xxx 转让给 xxx"
    - "xxx 被踢出了房间"
    - "房间已解散"
  - 输入框 + 发送按钮：Enter 发送，通过信令 `chat_message` 发送
- [ ] 编写 `chat-client/src/lib/api.ts` 中 `getMessages` 调用，进入房间时加载历史消息（TanStack Query）
- [ ] 验证：发送消息 → 对方实时收到；进入房间能看到历史消息

### 6.5 RoomPage 整合

- [ ] 编写 `RoomPage.tsx`：
  - 路由参数获取 `roomId`
  - 进入时：启动本地媒体 → 建立信令连接 → join_room
  - 布局：顶部 RoomHeader，左侧 VideoGrid + Toolbar，右侧 ParticipantList + ChatPanel（可折叠）
  - 离开时：leave_room → 清理 WebRTC → 关闭媒体 → 跳转大厅
  - 处理 WebSocket 事件：
    - `role_changed`：更新 room-store 中的参与者角色，显示系统消息
    - `owner_transferred`：更新两个用户的角色，若自己是新 owner 显示提示
    - `user_kicked`：若是自己则跳转大厅 + 提示；否则从列表移除
    - `room_dissolved`：清空房间状态，跳转大厅，提示房间已解散
- [ ] 验证：完整流程 — 进入房间 → 看到本地视频 → 他人加入看到远端视频 → 角色显示正确 → 聊天 → 离开

---

## Phase 7: 前端状态同步与体验优化

### 7.1 离开/断连处理

- [ ] 监听 `beforeunload` 事件：离开页面前发送 `leave_room` 信令
- [ ] WebSocket 断开时：VideoTile 显示 "重新连接中..." 占位
- [ ] 重连成功后：重新 join_room，触发 WebRTC 重新协商
- [ ] 验证：刷新页面后自动重连，视频恢复

### 7.2 房间人数上限

- [ ] 加入房间前检查当前人数，达到上限时提示 "房间已满"
- [ ] 服务端 `joinRoom` handler 已有上限检查（Phase 1.7），前端需处理返回的错误
- [ ] 验证：8 人房间第 9 人加入时收到 "房间已满" 提示

### 7.3 加载与错误状态

- [ ] 各页面添加 loading 状态（shadcn Skeleton）
- [ ] API 请求失败时展示 Toast 提示（shadcn Sonner / Toast）
- [ ] 媒体权限被拒时展示友好提示，允许仅音频加入
- [ ] 被踢出/房间解散时展示友好提示并自动跳转大厅
- [ ] 验证：断开网络后操作，看到错误提示而非白屏

---

## Phase 8: 集成测试与收尾

### 8.1 端到端流程验证

- [ ] **单人流程**：登录 → 创建房间 → 进入 → 看到本地视频 → 离开 → 回到大厅
- [ ] **双人流程**：两个浏览器标签页，A 创建房间 → B 加入 → 双方视频互通 → 聊天消息互通 → A/B 分别离开
- [ ] **多人流程**：3-4 人加入同一房间，确认 Mesh 连接稳定
- [ ] **角色管理流程**：
  - Owner 将 Member 提升为 Co-host → 角色徽章更新
  - Owner 踢出 Member → 被踢者收到通知并跳转大厅
  - Owner 转让所有权 → 新 Owner 角色更新，原 Owner 降为 Co-host
  - Owner 离开 → Co-host 自动晋升为 Owner → 广播通知
  - Owner 离开（无 Co-host）→ 最早加入的 Member 晋升为 Owner
  - Owner 离开（房间无人）→ 房间解散
- [ ] **异常流程**：房间已满加入失败、网络断开重连、非 Owner 尝试管理角色返回 403

### 8.2 后端健壮性

- [ ] 验证 WebSocket 并发连接：多个用户同时加入/离开无 panic
- [ ] 验证数据库连接池：高并发请求下无连接泄漏
- [ ] 验证 Hub 清理：所有用户离开后房间从内存中移除
- [ ] 验证自动晋升并发安全：多个用户同时离开时晋升逻辑正确

### 8.3 前端体验

- [ ] 响应式布局：桌面端和移动端均可正常使用
- [ ] 视频切换：开关摄像头/麦克风状态在 UI 和远端同步
- [ ] 屏幕共享：切换到屏幕共享后远端看到共享画面，停止后恢复摄像头
- [ ] 角色变更：实时更新 UI，权限变化后操作菜单立即响应

### 8.4 文档与部署

- [ ] 编写 `README.md`：项目介绍、技术栈、快速启动（前后端 + 数据库）
- [ ] 编写 `.env.example`：前后端环境变量模板
- [ ] 前端添加 `Dockerfile`（可选）
- [ ] 后端添加 `Dockerfile`（可选）
- [ ] 编写 `docker-compose.yml`：一键启动 PostgreSQL + 后端 + 前端（可选）

---

## 依赖关系图

```
Phase 0 ──► Phase 1 ──► Phase 2
   │            │            │
   ▼            ▼            ▼
Phase 3 ◄──────┘            │
   │                         │
   ▼                         ▼
Phase 4 ◄────────────── Phase 5
   │                         │
   ▼                         ▼
Phase 6 ◄───────────────────┘
   │
   ▼
Phase 7
   │
   ▼
Phase 8
   │
   ▼
Phase 9 ◄── Phase 1 + Phase 3
```

- Phase 0-1 可与 Phase 3 并行（前后端独立初始化）
- Phase 2 完成后才能开始 Phase 5（前端信令依赖后端 WebSocket）
- Phase 4 和 Phase 5 可并行（大厅 UI 与 WebRTC 逻辑独立）
- Phase 6 依赖 Phase 5（房间页需要 WebRTC hook）
- Phase 7-8 顺序执行
- Phase 9 依赖 Phase 1（后端 API）和 Phase 3（前端基础层），可与 Phase 4-8 并行

---

## Phase 9: 站点管理后台

### 9.1 数据库迁移 — 举报状态

- [ ] 编写 `chat-server/migrations/004_add_report_status.sql`：
  - ALTER TABLE reports ADD COLUMN status VARCHAR(16) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'reviewed'))
  - ALTER TABLE reports ADD COLUMN review_action VARCHAR(16) CHECK (review_action IS NULL OR review_action IN ('dismiss', 'mute', 'ban'))
  - ALTER TABLE reports ADD COLUMN reviewed_at TIMESTAMPTZ
  - ALTER TABLE reports ADD COLUMN reviewed_by UUID REFERENCES users(id)
  - CREATE INDEX idx_reports_status ON reports(status)
- [ ] 验证：执行迁移，确认新列和索引创建成功

### 9.2 后端 — 管理 API

- [ ] 编写 `chat-server/src/handlers/admin.rs`：
  - `GET /api/v1/admin/stats`：需认证 + site admin
    - 查询 DB：total_users, active_users_today, total_rooms, active_rooms, pending_reports, banned_users, muted_users
    - 查询 Hub（read lock）：total_active_connections
    - 返回 `{ stats: { ... } }`
  - `GET /api/v1/admin/users`：需认证 + site admin
    - 分页查询（page, per_page），支持 search/role/banned/muted 筛选
    - 返回 `{ users[], total, page, per_page }`
  - `GET /api/v1/admin/rooms`：需认证 + site admin
    - 分页查询，支持 active_only 筛选
    - 子查询当前参与者数量（从 room_participants WHERE left_at IS NULL）
    - 返回 `{ rooms[], total, page, per_page }`
  - `GET /api/v1/admin/rooms/:id`：需认证 + site admin
    - 查询房间详情 + 参与者列表（含 username, role, joined_at）+ 消息数量
    - 返回 `{ room, participants[], message_count }`
  - `DELETE /api/v1/admin/rooms/:id`：需认证 + site admin
    - 设置 is_active = false，清理 Hub 中的房间，广播 room_dissolved
  - `GET /api/v1/admin/reports`：需认证 + site admin
    - 分页查询，支持 status 筛选（默认 pending）
    - JOIN users 和 rooms 获取 reporter_name, target_user_name, room_name
    - 返回 `{ reports[], total, page, per_page }`
  - `POST /api/v1/admin/reports/:id/review`：需认证 + site admin
    - 接收 `{ action: "dismiss" | "mute" | "ban" }`
    - dismiss：设置 status='reviewed', review_action='dismiss', reviewed_by, reviewed_at；将 target user 的 report_count - 1（不低于 0）
    - mute：设置 status='reviewed', review_action='mute', reviewed_by, reviewed_at；禁言 target user 60 分钟（is_muted=true, muted_until=now()+60min）
    - ban：设置 status='reviewed', review_action='ban', reviewed_by, reviewed_at；封禁 target user（is_banned=true）
- [ ] 在 `chat-server/src/main.rs` 中注册 `/api/v1/admin` 路由组
- [ ] 验证：curl 以 admin 身份访问各管理端点，确认数据正确返回；非 admin 用户返回 403

### 9.3 后端 — 用户管理 API 补充

- [ ] 在 `chat-server/src/handlers/user.rs` 中新增：
  - `POST /api/v1/users/:id/unban`：需认证 + site admin，设置 is_banned = false
  - `POST /api/v1/users/:id/mute`：需认证 + site admin，接收 `{ duration_minutes? }`，默认 30 分钟，设置 is_muted = true, muted_until = now() + duration
  - `POST /api/v1/users/:id/unmute`：需认证 + site admin，设置 is_muted = false, muted_until = null
- [ ] 在 `chat-server/src/main.rs` 中注册新路由
- [ ] 验证：curl 测试封禁/解封、禁言/解禁流程

### 9.4 后端 — Hub 统计方法

- [ ] 在 `chat-server/src/ws/hub.rs` 中新增：
  - `total_connections(&self) -> usize`：统计所有房间的在线参与者总数
  - `active_rooms_info(&self) -> Vec<(Uuid, usize)>`：返回每个活跃房间的 ID 和参与者数
- [ ] 验证：单元测试确认统计数据准确

### 9.5 后端 — Report 模型更新

- [ ] 更新 `chat-server/src/models/report.rs`（如已创建）或创建：
  - Report 结构体新增字段：status, review_action, reviewed_at, reviewed_by
  - 定义 ReportStatus 枚举（Pending, Reviewed）
  - 定义 ReviewAction 枚举（Dismiss, Mute, Ban）
  - 实现 sqlx 类型映射
- [ ] 验证：编译通过，模型字段与迁移 SQL 一一对应

### 9.6 前端 — Admin API 封装

- [ ] 在 `chat-client/src/lib/api.ts` 中新增：
  - `getAdminStats()` → `GET /admin/stats`
  - `getAdminUsers(params)` → `GET /admin/users?page=&per_page=&search=&role=&banned=&muted=`
  - `getAdminRooms(params)` → `GET /admin/rooms?page=&per_page=&active_only=`
  - `getAdminRoomDetail(roomId)` → `GET /admin/rooms/:id`
  - `forceDissolveRoom(roomId)` → `DELETE /admin/rooms/:id`
  - `getAdminReports(params)` → `GET /admin/reports?page=&per_page=&status=`
  - `reviewReport(reportId, action)` → `POST /admin/reports/:id/review`
  - `unbanUser(userId)` → `POST /users/:id/unban`
  - `muteUser(userId, durationMinutes?)` → `POST /users/:id/mute`
  - `unmuteUser(userId)` → `POST /users/:id/unmute`
- [ ] 验证：在浏览器控制台调用 API 函数，确认与后端交互正常

### 9.7 前端 — Admin 路由与布局

- [ ] 编写 `chat-client/src/routes/admin/__root.tsx`：
  - AdminLayout 组件：侧边栏导航 + 内容区
  - 权限守卫：检查 `user.siteRole === 'admin'`，非管理员重定向到 `/`
  - 侧边栏菜单项：系统概览、用户管理、房间监控、举报管理
- [ ] 编写 `chat-client/src/routes/admin/index.tsx`：重定向到 `/admin/stats`
- [ ] 编写 `chat-client/src/components/admin/AdminSidebar.tsx`：侧边栏导航组件
- [ ] 在大厅页（`routes/index.tsx`）添加「管理后台」入口按钮（仅 admin 可见）
- [ ] 验证：admin 用户点击入口进入管理后台，非 admin 用户看不到入口

### 9.8 前端 — 系统概览页

- [ ] 编写 `chat-client/src/components/admin/StatsCards.tsx`：
  - 4 张主指标卡片：总用户、活跃房间、当前连接、待处理举报
  - 3 张辅助指标卡片：封禁用户、禁言用户、今日活跃
  - 使用 shadcn/ui Card 组件
- [ ] 编写 `chat-client/src/routes/admin/stats.tsx`：
  - 使用 TanStack Query 调用 `getAdminStats()`
  - refetchInterval: 30000（30 秒自动刷新）
  - 渲染 StatsCards
- [ ] 验证：admin 登录后看到统计数据，30 秒后数据自动刷新

### 9.9 前端 — 用户管理页

- [ ] 编写 `chat-client/src/components/admin/UserTable.tsx`：
  - 搜索栏（用户名模糊搜索）
  - 筛选下拉框：站点角色、封禁状态、禁言状态
  - 表格：用户名、站点角色、封禁状态、禁言状态、禁言到期时间、举报次数、注册时间
  - 操作列：封禁/解封按钮、禁言/解禁按钮（带确认弹窗）
  - 分页控件
- [ ] 编写 `chat-client/src/routes/admin/users.tsx`：
  - 使用 TanStack Query 调用 `getAdminUsers()`
  - 搜索/筛选变化时重新查询
  - 操作后 invalidate 查询刷新列表
- [ ] 验证：搜索、筛选、分页、封禁/解封、禁言/解禁功能正常

### 9.10 前端 — 房间监控页

- [ ] 编写 `chat-client/src/components/admin/RoomTable.tsx`：
  - 筛选：仅显示活跃房间开关
  - 表格：房间名、创建者、最大人数、当前人数、状态、创建时间
  - 操作列：查看详情按钮、强制解散按钮（带确认弹窗）
  - 分页控件
- [ ] 编写 `chat-client/src/routes/admin/rooms.tsx`：
  - 使用 TanStack Query 调用 `getAdminRooms()`
  - 查看详情弹窗：显示参与者列表和消息数量
  - 强制解散后 invalidate 查询
- [ ] 验证：筛选、分页、查看详情、强制解散功能正常

### 9.11 前端 — 举报管理页

- [ ] 编写 `chat-client/src/components/admin/ReportTable.tsx`：
  - 筛选：举报状态（待处理/已处理）
  - 表格：被举报用户、举报者、房间、举报原因、举报时间、状态、处理动作
  - 操作列（仅待处理显示）：驳回、禁言（60分钟）、封禁（带确认弹窗）
  - 分页控件
- [ ] 编写 `chat-client/src/routes/admin/reports.tsx`：
  - 使用 TanStack Query 调用 `getAdminReports()`
  - 处理后 invalidate 查询刷新列表
- [ ] 验证：筛选、分页、驳回/禁言/封禁操作正常

### 9.12 集成验证

- [ ] **权限守卫**：非 admin 用户访问 `/admin/*` 被重定向到大厅；admin 用户正常访问
- [ ] **用户管理**：搜索用户、封禁/解封、禁言/解禁操作生效
- [ ] **房间监控**：查看活跃房间列表、房间详情、强制解散房间
- [ ] **举报管理**：查看待处理举报、驳回/禁言/封禁操作、举报状态更新
- [ ] **系统统计**：数据正确反映当前状态，30 秒自动刷新
