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
- [ ] 配置 `Cargo.toml` 依赖：axum, tokio, serde, serde_json, uuid, toasty, tracing, tracing-subscriber, jsonwebtoken, tower-http (cors)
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
- [ ] 编写 `chat-server/src/error.rs`：定义 AppError 枚举（NotFound, Unauthorized, BadRequest, Internal），实现 IntoResponse，统一 JSON 错误格式 `{ code, message }`
- [ ] 验证：手动构造错误响应，确认 JSON 格式符合 spec

### 1.2 数据模型（Toasty ORM）

- [ ] 编写 `chat-server/src/models/user.rs`：User 模型，对应 users 表
- [ ] 编写 `chat-server/src/models/room.rs`：Room 模型，对应 rooms 表
- [ ] 编写 `chat-server/src/models/participant.rs`：RoomParticipant 模型，对应 room_participants 表，定义 Role 枚举（owner, member）
- [ ] 编写 `chat-server/src/models/message.rs`：Message 模型，对应 messages 表，定义 MessageType 枚举（text, system）
- [ ] 编写 `chat-server/src/models/mod.rs`：导出所有模型
- [ ] 验证：编译通过，模型字段与迁移 SQL 一一对应

### 1.3 JWT 认证中间件

- [ ] 编写 `chat-server/src/middleware/auth.rs`：
  - `generate_token(user_id) -> String`：生成 JWT
  - `AuthUser` extractor：从 Authorization header 解析并验证 JWT，提取 user_id
- [ ] 验证：编写单元测试，生成 token → 解析 token → 确认 user_id 一致

### 1.4 用户 API

- [ ] 编写 `chat-server/src/handlers/user.rs`：
  - `POST /api/v1/users`：接收 `{ username }`，查找或创建用户，返回 `{ user, token }`
  - `GET /api/v1/users/:id`：需认证，返回用户信息
- [ ] 在 `main.rs` 中注册路由
- [ ] 验证：curl 创建用户返回 token，curl 带 token 查询用户返回正确数据

### 1.5 房间 API

- [ ] 编写 `chat-server/src/handlers/room.rs`：
  - `POST /api/v1/rooms`：需认证，创建房间，创建者自动成为 owner
  - `GET /api/v1/rooms`：需认证，分页返回房间列表
  - `GET /api/v1/rooms/:id`：需认证，返回房间详情 + 参与者列表
  - `DELETE /api/v1/rooms/:id`：需认证，仅 owner 可解散
- [ ] 编写 `chat-server/src/handlers/room.rs`（成员操作）：
  - `POST /api/v1/rooms/:id/join`：需认证，加入房间（检查人数上限）
  - `POST /api/v1/rooms/:id/leave`：需认证，离开房间（owner 离开则解散）
- [ ] 在 `main.rs` 中注册路由
- [ ] 验证：curl 完整走通 创建房间 → 加入房间 → 查询房间 → 离开房间 → 解散房间

### 1.6 消息 API

- [ ] 编写 `chat-server/src/handlers/message.rs`：
  - `GET /api/v1/rooms/:id/messages`：需认证，游标分页（before + limit=50），返回 `{ messages[], has_more }`
- [ ] 在 `main.rs` 中注册路由
- [ ] 验证：curl 查询空房间消息返回空列表，手动插入消息后分页正常

### 1.7 CORS 与路由整合

- [ ] 在 `main.rs` 中配置 `tower_http::cors`，开发环境允许 `localhost:5173`
- [ ] 整合所有路由到 `axum::Router`，挂载 `/api/v1` 前缀
- [ ] 添加健康检查端点 `GET /health`
- [ ] 验证：前端开发服务器跨域请求成功

---

## Phase 2: 后端 WebSocket 信令

### 2.1 信令协议定义

- [ ] 编写 `chat-server/src/ws/protocol.rs`：
  - 定义 `SignalMessage` 枚举，覆盖 spec 4.2 所有消息类型
  - 实现 Serialize/Deserialize，确保 `type` 字段正确序列化/反序列化
- [ ] 验证：单元测试确认 JSON ↔ 枚举双向转换正确

### 2.2 WebSocket Hub

- [ ] 编写 `chat-server/src/ws/hub.rs`：
  - `Hub` 结构体：`rooms: HashMap<RoomId, Room>`，每个 Room 持有 `participants: HashMap<UserId, Sender<SignalMessage>>`
  - `handle_join(room_id, user_id, sender)`：加入房间，广播 `user_joined`
  - `handle_leave(room_id, user_id)`：移除参与者，广播 `user_left`
  - `handle_offer(from, target, sdp)`：转发 Offer 给 target
  - `handle_answer(from, target, sdp)`：转发 Answer 给 target
  - `handle_ice_candidate(from, target, candidate)`：转发 ICE Candidate 给 target
  - `handle_chat(room_id, user_id, content)`：广播 `chat_message` + 持久化到 messages 表
- [ ] Hub 使用 `Arc<Mutex<Hub>>` 或 `tokio::sync::RwLock` 包装，跨连接共享
- [ ] 验证：单元测试模拟两个用户 join/leave，确认广播消息正确

### 2.3 WebSocket Session

- [ ] 编写 `chat-server/src/ws/session.rs`：
  - `ws_handler`：Axum WebSocket upgrade handler，从 query 参数提取 token 并验证
  - `Session::run()`：消息循环，接收客户端消息 → 解析 → 调用 Hub 方法；同时监听 Hub 推送 → 发送给客户端
  - 心跳：服务端 60s 无消息则断开连接
- [ ] 编写 `chat-server/src/ws/mod.rs`：导出 hub, session, protocol
- [ ] 在 `main.rs` 中注册 `/ws` 路由，注入 Hub 共享实例
- [ ] 验证：使用 `wscat` 或 Postman WebSocket 连接，发送 join_room 信令，收到 room_joined 响应

### 2.4 端到端信令测试

- [ ] 使用两个 WebSocket 客户端模拟 A、B 用户：
  1. A 加入房间 → 收到 room_joined
  2. B 加入房间 → A 收到 user_joined，B 收到 room_joined（含参与者列表）
  3. A 发送 offer → B 收到 offer
  4. B 发送 answer → A 收到 answer
  5. 双方交换 ice_candidate
  6. A 发送 chat_message → B 收到 chat_message
  7. B 离开 → A 收到 user_left
- [ ] 验证：所有信令消息按预期流转

---

## Phase 3: 前端基础层

### 3.1 类型定义与 API 封装

- [ ] 编写 `chat-client/src/types/index.ts`：定义 User, Room, Participant, Message, SignalMessage 等接口
- [ ] 编写 `chat-client/src/lib/api.ts`：
  - 封装 `fetchAPI(method, path, body?)`，自动携带 JWT token、处理错误
  - 实现：`createUser`, `getUser`, `createRoom`, `getRooms`, `getRoom`, `deleteRoom`, `joinRoom`, `leaveRoom`, `getMessages`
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
  - state: `user`, `token`
  - actions: `login(username)`, `logout()`, `loadFromStorage()`
  - 登录成功后持久化 token 到 localStorage
- [ ] 编写 `chat-client/src/stores/room-store.ts`：
  - state: `rooms`, `currentRoom`, `participants`
  - actions: `fetchRooms()`, `createRoom()`, `joinRoom()`, `leaveRoom()`
- [ ] 验证：在组件中使用 store，确认状态更新触发重渲染

### 3.4 shadcn/ui 组件安装

- [ ] 安装项目所需 shadcn/ui 组件：`pnpm dlx shadcn@latest add button input card dialog scroll-area avatar badge separator tooltip`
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
  - 显示用户名 + 音频/视频状态图标
- [ ] 验证：1-4 人场景下视频网格布局正确，本地视频镜像

### 6.2 工具栏

- [ ] 编写 `Toolbar.tsx`：
  - 麦克风开关按钮（调用 toggleAudio）
  - 摄像头开关按钮（调用 toggleVideo）
  - 屏幕共享按钮（调用 startScreenShare / stopScreenShare）
  - 离开房间按钮（调用 leaveRoom + cleanup → 跳转大厅）
  - 按钮使用 shadcn/ui Button + Tooltip
- [ ] 验证：各按钮功能正常，状态切换时图标反馈正确

### 6.3 聊天面板

- [ ] 编写 `ChatPanel.tsx`：
  - 消息列表：使用 shadcn ScrollArea，自动滚动到底部
  - 消息气泡：区分自己/他人，显示用户名 + 时间
  - 系统消息：居中灰色文本（如 "xxx 加入了房间"）
  - 输入框 + 发送按钮：Enter 发送，通过信令 `chat_message` 发送
- [ ] 编写 `chat-client/src/lib/api.ts` 中 `getMessages` 调用，进入房间时加载历史消息（TanStack Query）
- [ ] 验证：发送消息 → 对方实时收到；进入房间能看到历史消息

### 6.4 RoomPage 整合

- [ ] 编写 `RoomPage.tsx`：
  - 路由参数获取 `roomId`
  - 进入时：启动本地媒体 → 建立信令连接 → join_room
  - 布局：左侧 VideoGrid + Toolbar，右侧 ChatPanel（可折叠）
  - 离开时：leave_room → 清理 WebRTC → 关闭媒体 → 跳转大厅
- [ ] 验证：完整流程 — 进入房间 → 看到本地视频 → 他人加入看到远端视频 → 聊天 → 离开

---

## Phase 7: 前端状态同步与体验优化

### 7.1 离开/断连处理

- [ ] 监听 `beforeunload` 事件：离开页面前发送 `leave_room` 信令
- [ ] WebSocket 断开时：VideoTile 显示 "重新连接中..." 占位
- [ ] 重连成功后：重新 join_room，触发 WebRTC 重新协商
- [ ] 验证：刷新页面后自动重连，视频恢复

### 7.2 房间人数上限

- [ ] 加入房间前检查当前人数，达到上限时提示 "房间已满"
- [ ] 服务端 `joinRoom` handler 已有上限检查（Phase 1.5），前端需处理返回的错误
- [ ] 验证：8 人房间第 9 人加入时收到 "房间已满" 提示

### 7.3 加载与错误状态

- [ ] 各页面添加 loading 状态（shadcn Skeleton）
- [ ] API 请求失败时展示 Toast 提示（shadcn Sonner / Toast）
- [ ] 媒体权限被拒时展示友好提示，允许仅音频加入
- [ ] 验证：断开网络后操作，看到错误提示而非白屏

---

## Phase 8: 集成测试与收尾

### 8.1 端到端流程验证

- [ ] **单人流程**：登录 → 创建房间 → 进入 → 看到本地视频 → 离开 → 回到大厅
- [ ] **双人流程**：两个浏览器标签页，A 创建房间 → B 加入 → 双方视频互通 → 聊天消息互通 → A/B 分别离开
- [ ] **多人流程**：3-4 人加入同一房间，确认 Mesh 连接稳定
- [ ] **异常流程**：房间已满加入失败、网络断开重连、创建者离开房间解散

### 8.2 后端健壮性

- [ ] 验证 WebSocket 并发连接：多个用户同时加入/离开无 panic
- [ ] 验证数据库连接池：高并发请求下无连接泄漏
- [ ] 验证 Hub 清理：所有用户离开后房间从内存中移除

### 8.3 前端体验

- [ ] 响应式布局：桌面端和移动端均可正常使用
- [ ] 视频切换：开关摄像头/麦克风状态在 UI 和远端同步
- [ ] 屏幕共享：切换到屏幕共享后远端看到共享画面，停止后恢复摄像头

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
```

- Phase 0-1 可与 Phase 3 并行（前后端独立初始化）
- Phase 2 完成后才能开始 Phase 5（前端信令依赖后端 WebSocket）
- Phase 4 和 Phase 5 可并行（大厅 UI 与 WebRTC 逻辑独立）
- Phase 6 依赖 Phase 5（房间页需要 WebRTC hook）
- Phase 7-8 顺序执行
