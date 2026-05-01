# WebRTC Chat Room Demo — 技术规格

## 1. 项目概述

一个基于 WebRTC 的实时音视频聊天室应用，支持多人房间、文字消息、音视频通话。前端负责 WebRTC 连接建立与媒体渲染，后端负责信令转发、房间管理与数据持久化。

---

## 2. 技术栈

### 前端

| 类别 | 选型 | 版本 |
|------|------|------|
| 构建工具 | Vite (pnpm) | 8.x |
| 框架 | React | 19.x |
| 语言 | TypeScript | 6.x |
| UI 组件库 | shadcn/ui | latest |
| 样式 | Tailwind CSS | 4.x |
| 状态管理 | Zustand | 5.x |
| 路由 | TanStack Router | 1.x |
| 数据请求 | TanStack Query (React Query) | 5.x |
| WebRTC | 原生 RTCPeerConnection API | — |
| 信令通信 | WebSocket (native WebSocket API) | — |

### 后端

| 类别 | 选型 | 版本 |
|------|------|------|
| 语言 | Rust | 1.85+ |
| Web 框架 | Axum | 0.8.x |
| 异步运行时 | Tokio | 1.x |
| ORM | SQLx | 0.8.x |
| 数据库 | PostgreSQL | 16.x |
| 数据库迁移 | SQLx migrate | — |
| WebSocket | axum::extract::ws | — |
| 序列化 | serde + serde_json | 1.x |
| UUID | uuid | 1.x |

---

## 3. 数据模型

### 3.1 users — 用户

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 用户唯一标识 |
| username | String | UNIQUE, NOT NULL | 用户名 |
| avatar_url | String | NULLABLE | 头像 URL |
| site_role | Enum(admin, user) | NOT NULL, DEFAULT 'user' | 站点角色 |
| is_banned | Boolean | NOT NULL, DEFAULT false | 是否被封禁 |
| created_at | Timestamp | NOT NULL, DEFAULT now() | 创建时间 |
| updated_at | Timestamp | NOT NULL, DEFAULT now() | 更新时间 |

**站点角色说明：**
- `admin`：站点管理员，可解散任意房间、封禁用户
- `user`：普通聊天用户

### 3.2 rooms — 聊天房间

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 房间唯一标识 |
| name | String | NOT NULL | 房间名称 |
| max_participants | Integer | NOT NULL, DEFAULT 8 | 最大参与人数 |
| created_by | UUID | FK → users.id | 创建者 |
| is_active | Boolean | NOT NULL, DEFAULT true | 房间是否活跃（软删除） |
| created_at | Timestamp | NOT NULL, DEFAULT now() | 创建时间 |
| updated_at | Timestamp | NOT NULL, DEFAULT now() | 更新时间 |

### 3.3 room_participants — 房间参与者（关联表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 记录标识 |
| room_id | UUID | FK → rooms.id | 房间 ID |
| user_id | UUID | FK → users.id | 用户 ID |
| role | Enum(owner, co_host, member) | NOT NULL, DEFAULT 'member', CHECK约束 | 房间角色 |
| joined_at | Timestamp | NOT NULL, DEFAULT now() | 加入时间 |
| left_at | Timestamp | NULLABLE | 离开时间 |

**唯一约束**: `(room_id, user_id)` — 同一用户在同一房间只有一条有效记录（left_at IS NULL 时）。

**房间角色说明：**
- `owner`：房间主管理员（创建者），可解散房间、转让所有权、指定/撤销 co_host、踢出成员
- `co_host`：副管理员，可踢出 member、协助管理房间
- `member`：普通成员，可聊天、加入/离开房间

**角色自动晋升规则：**
1. 当 owner 离开房间时，系统自动执行晋升：
   - 若存在 co_host → 最早加入的 co_host 晋升为 owner
   - 若不存在 co_host → 最早加入的 member 晋升为 owner
   - 若房间无其他成员 → 房间解散（is_active = false）
2. 晋升基于 `joined_at` 时间戳排序，最早加入者优先

**权限矩阵：**

| 操作 | owner | co_host | member | site admin |
|------|-------|---------|--------|------------|
| 解散房间 | ✅ | ❌ | ❌ | ✅（任意房间） |
| 转让所有权 | ✅ | ❌ | ❌ | ❌ |
| 指定/撤销 co_host | ✅ | ❌ | ❌ | ❌ |
| 踢出 member | ✅ | ✅ | ❌ | ✅ |
| 踢出 co_host | ✅ | ❌ | ❌ | ✅ |
| 踢出 owner | ❌ | ❌ | ❌ | ❌ |
| 聊天/加入/离开 | ✅ | ✅ | ✅ | ✅ |
| 封禁用户 | ❌ | ❌ | ❌ | ✅ |

### 3.4 messages — 文字消息

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | UUID | PK | 消息唯一标识 |
| room_id | UUID | FK → rooms.id | 所属房间 |
| user_id | UUID | FK → users.id | 发送者 |
| content | Text | NOT NULL | 消息内容 |
| message_type | Enum(text, system) | NOT NULL, DEFAULT 'text' | 消息类型 |
| created_at | Timestamp | NOT NULL, DEFAULT now() | 发送时间 |

### 3.5 ER 关系

```
users 1──N room_participants N──1 rooms
users 1──N messages
rooms 1──N messages
rooms 1──N room_participants
```

---

## 4. API 端点

### 4.1 REST API

基础路径: `/api/v1`

#### 用户

| 方法 | 路径 | 说明 | 请求体 | 响应 | 认证 |
|------|------|------|--------|------|------|
| POST | /users | 注册/登录 | `{ username }` | `{ user, token }` | 无 |
| GET | /users/:id | 获取用户信息 | — | `{ user }` | 需要 |
| POST | /users/:id/ban | 封禁用户 | — | 204 | site admin |

#### 房间

| 方法 | 路径 | 说明 | 请求体 | 响应 | 认证 | 权限 |
|------|------|------|--------|------|------|------|
| POST | /rooms | 创建房间 | `{ name, max_participants? }` | `{ room }` | 需要 | — |
| GET | /rooms | 房间列表（支持分页） | — | `{ rooms[], total }` | 需要 | — |
| GET | /rooms/:id | 房间详情 | — | `{ room, participants[] }` | 需要 | — |
| DELETE | /rooms/:id | 解散房间 | — | 204 | 需要 | owner 或 site admin |

#### 房间成员

| 方法 | 路径 | 说明 | 请求体 | 响应 | 认证 | 权限 |
|------|------|------|--------|------|------|------|
| POST | /rooms/:id/join | 加入房间 | — | `{ participant }` | 需要 | 未被封禁 |
| POST | /rooms/:id/leave | 离开房间 | — | 204 | 需要 | — |
| PUT | /rooms/:id/role | 修改成员角色 | `{ target_user_id, new_role }` | 200 | 需要 | owner |
| POST | /rooms/:id/transfer | 转让所有权 | `{ target_user_id }` | 200 | 需要 | owner |
| POST | /rooms/:id/kick | 踢出成员 | `{ target_user_id }` | 204 | 需要 | owner/co_host |

#### 消息

| 方法 | 路径 | 说明 | 请求体 | 响应 | 认证 |
|------|------|------|--------|------|------|
| GET | /rooms/:id/messages | 获取历史消息（分页） | — | `{ messages[], has_more }` | 需要 |

### 4.2 WebSocket 信令

连接路径: `ws://host/ws?token=<jwt>`

所有信令消息均为 JSON 格式，包含 `type` 字段区分消息类型。

#### 客户端 → 服务端

| type | 说明 | payload |
|------|------|---------|
| `join_room` | 加入房间 | `{ room_id }` |
| `leave_room` | 离开房间 | `{ room_id }` |
| `offer` | 转发 SDP Offer | `{ target_user_id, sdp }` |
| `answer` | 转发 SDP Answer | `{ target_user_id, sdp }` |
| `ice_candidate` | 转发 ICE Candidate | `{ target_user_id, candidate }` |
| `chat_message` | 发送文字消息 | `{ room_id, content }` |
| `update_role` | 修改成员角色 | `{ room_id, target_user_id, new_role }` |
| `kick_user` | 踢出成员 | `{ room_id, target_user_id }` |

#### 服务端 → 客户端

| type | 说明 | payload |
|------|------|---------|
| `room_joined` | 加入房间成功 | `{ room, participants[] }` |
| `room_left` | 离开房间 | `{ room_id }` |
| `user_joined` | 新用户加入 | `{ user, role }` |
| `user_left` | 用户离开 | `{ user_id }` |
| `offer` | 收到 SDP Offer | `{ from_user_id, sdp }` |
| `answer` | 收到 SDP Answer | `{ from_user_id, sdp }` |
| `ice_candidate` | 收到 ICE Candidate | `{ from_user_id, candidate }` |
| `chat_message` | 收到文字消息 | `{ id, user_id, content, created_at }` |
| `user_kicked` | 用户被踢出 | `{ room_id, user_id }` |
| `role_changed` | 角色变更 | `{ room_id, user_id, old_role, new_role }` |
| `room_dissolved` | 房间解散 | `{ room_id }` |
| `owner_transferred` | 所有权转让 | `{ room_id, old_owner_id, new_owner_id }` |
| `error` | 错误 | `{ code, message }` |

---

## 5. WebRTC 信令流程

```
用户A (发起方)              信令服务器              用户B (接收方)
    │                          │                        │
    │── join_room ────────────►│◄────── join_room ──────│
    │◄─ room_joined ──────────│──────── room_joined ──►│
    │                          │                        │
    │── offer(B, sdp) ────────►│──── offer(A, sdp) ────►│
    │                          │                        │
    │◄─ answer(A, sdp) ───────│◄── answer(B, sdp) ─────│
    │                          │                        │
    │◄─ ice_candidate ────────│◄── ice_candidate ──────│
    │── ice_candidate ────────►│──── ice_candidate ────►│
    │                          │                        │
    │◄═══════════ P2P 连接建立 (音视频/数据通道) ═══════►│
```

### 关键设计

- **Mesh 架构**: 每个参与者与其他所有参与者建立 P2P 连接（适用于 ≤8 人房间）
- **ICE 服务器**: 使用公共 STUN 服务器 `stun:stun.l.google.com:19302`，生产环境需增加 TURN
- **媒体约束**: 默认视频 720p@30fps，音频降噪/回声消除由浏览器自动处理
- **重连策略**: ICE 连接断开后自动尝试 ICE restart，最多 3 次

### 角色变更信令流程

```
Owner/CoHost              信令服务器              目标用户              房间其他成员
    │                          │                        │                        │
    │── update_role ──────────►│                        │                        │
    │                          │── role_changed ───────►│                        │
    │                          │── role_changed ────────────────────────────────►│
    │                          │                        │                        │
    │── kick_user ────────────►│                        │                        │
    │                          │── user_kicked ────────►│                        │
    │                          │── user_left ───────────────────────────────────►│
```

### Owner 离开自动晋升流程

```
Owner离开                信令服务器              CoHost/Member          房间其他成员
    │                          │                        │                        │
    │── leave_room ───────────►│                        │                        │
    │                          │  查询最早co_host或     │                        │
    │                          │  最早member作为新owner │                        │
    │                          │                        │                        │
    │                          │── role_changed ───────►│ (晋升为owner)          │
    │                          │── owner_transferred ──────────────────────────►│
    │                          │── user_left ──────────────────────────────────►│
```

---

## 6. 前端架构

### 6.1 目录结构

```
chat-client/
├── index.html
├── vite.config.ts
├── components.json              # shadcn/ui 配置
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── routes/
│   │   ├── __root.tsx           # TanStack Router 根布局
│   │   ├── index.tsx            # 首页/大厅
│   │   └── room.$roomId.tsx    # 房间页（动态路由）
│   ├── stores/
│   │   ├── user-store.ts        # 用户状态 (Zustand)
│   │   ├── room-store.ts        # 房间状态 (Zustand)
│   │   └── webrtc-store.ts      # WebRTC 连接状态 (Zustand)
│   ├── hooks/
│   │   ├── useWebRTC.ts         # WebRTC 连接管理
│   │   ├── useSignaling.ts      # WebSocket 信令
│   │   └── useMedia.ts          # 媒体流获取
│   ├── components/
│   │   ├── ui/                  # shadcn/ui 组件
│   │   ├── VideoGrid.tsx        # 视频网格布局
│   │   ├── VideoTile.tsx        # 单个视频画面
│   │   ├── ChatPanel.tsx        # 文字聊天面板
│   │   ├── RoomList.tsx         # 房间列表
│   │   ├── RoomCard.tsx         # 房间卡片
│   │   ├── Toolbar.tsx          # 底部工具栏（静音/摄像头/屏幕共享/离开）
│   │   ├── UserAvatar.tsx       # 用户头像
│   │   ├── RoleBadge.tsx        # 角色徽章（owner/co_host/member）
│   │   ├── ParticipantList.tsx  # 参与者列表（含角色和操作菜单）
│   │   └── RoomHeader.tsx       # 房间头部（房间名+解散按钮）
│   ├── pages/
│   │   ├── LobbyPage.tsx        # 大厅（创建/加入房间）
│   │   └── RoomPage.tsx         # 房间（音视频+聊天）
│   ├── routeTree.gen.ts         # TanStack Router 自动生成路由树
│   ├── lib/
│   │   ├── api.ts               # REST API 封装
│   │   ├── permissions.ts       # 权限工具函数
│   │   └── utils.ts             # 工具函数 (cn 等)
│   └── types/
│       └── index.ts             # 全局类型定义
```

### 6.2 页面流程

```
LobbyPage (/)                      RoomPage (/room/$roomId)
┌─────────────────────┐     ┌──────────────────────────────┐
│  输入用户名 → 登录    │     │  RoomHeader (房间名+解散)     │
│                     │     │  ┌────────────────────────┐  │
│  ┌───────────────┐  │     │  │     VideoGrid           │  │
│  │  房间列表      │  │     │  │  ┌──────┐ ┌──────┐     │  │
│  │  ┌──────────┐ │  │     │  │  │Tile A│ │Tile B│     │  │
│  │  │RoomCard  │ │  │     │  │  └──────┘ └──────┘     │  │
│  │  │RoomCard  │ │  │     │  └────────────────────────┘  │
│  │  │...       │ │  │     │  ┌──────────┐ ┌──────────┐  │
│  │  └──────────┘ │  │     │  │Participant│ │ Toolbar  │  │
│  └───────────────┘  │     │  │  List     │ │          │  │
│                     │     │  └──────────┘ └──────────┘  │
│  [+ 创建房间]       │     │  ┌──────────┐               │
│                     │     │  │ChatPanel │               │
│  [Admin: 管理面板]   │     │  └──────────┘               │
└─────────────────────┘     └──────────────────────────────┘
```

### 6.3 核心 Hook 设计

#### useWebRTC

```typescript
// 管理 PeerConnection 生命周期
interface WebRTCState {
  localStream: MediaStream | null
  remoteStreams: Map<string, MediaStream>  // userId → stream
  peerConnections: Map<string, RTCPeerConnection>
}

function useWebRTC(): {
  state: WebRTCState
  createOffer: (userId: string) => Promise<RTCSessionDescriptionInit>
  createAnswer: (userId: string, offer: RTCSessionDescriptionInit) => Promise<RTCSessionDescriptionInit>
  addIceCandidate: (userId: string, candidate: RTCIceCandidateInit) => Promise<void>
  toggleAudio: () => void
  toggleVideo: () => void
  startScreenShare: () => Promise<void>
  stopScreenShare: () => void
  cleanup: () => void
}
```

#### useSignaling

```typescript
// WebSocket 信令通道
function useSignaling(token: string): {
  connected: boolean
  send: (type: string, payload: Record<string, unknown>) => void
  on: (type: string, callback: (payload: unknown) => void) => () => void  // 返回 unsubscribe
  connect: () => void
  disconnect: () => void
}
```

### 6.4 权限工具函数

```typescript
// lib/permissions.ts
interface RoomPermissions {
  canDissolve: boolean           // owner 或 site admin
  canTransferOwnership: boolean  // owner
  canManageCoHosts: boolean      // owner
  canKickMembers: boolean        // owner 或 co_host
  canChat: boolean               // 所有角色
  canJoinLeave: boolean          // 所有角色
}

function getPermissions(
  participantRole: ParticipantRole,
  siteRole: SiteRole
): RoomPermissions
```

---

## 7. 后端架构

### 7.1 目录结构

```
chat-server/
├── Cargo.toml
├── src/
│   ├── main.rs                  # 入口：Axum 服务启动 + AppState
│   ├── config.rs                # 配置（环境变量）
│   ├── models/
│   │   ├── mod.rs
│   │   ├── user.rs              # User 模型 + SiteRole 枚举
│   │   ├── room.rs              # Room 模型（含 is_active）
│   │   ├── participant.rs       # Participant 模型 + Role 枚举（owner/co_host/member）
│   │   └── message.rs           # Message 模型
│   ├── handlers/
│   │   ├── mod.rs
│   │   ├── user.rs              # 用户相关 handler（含 ban_user）
│   │   ├── room.rs              # 房间相关 handler（含角色管理、自动晋升）
│   │   └── message.rs           # 消息相关 handler
│   ├── ws/
│   │   ├── mod.rs
│   │   ├── session.rs           # WebSocket 会话（含认证、角色处理）
│   │   ├── hub.rs               # 连接管理中心（含角色追踪）
│   │   └── protocol.rs          # 信令消息定义（含角色变更消息）
│   ├── middleware/
│   │   └── auth.rs              # JWT 认证中间件
│   └── error.rs                 # 统一错误处理（含 Forbidden、UserBanned）
└── migrations/
    ├── 001_init.sql
    └── 002_add_role_system.sql  # 角色系统迁移
```

### 7.2 AppState 设计

```rust
#[derive(Clone)]
pub struct AppState {
    pub db: sqlx::PgPool,
    pub hub: SharedHub,
    pub config: Config,
}
```

所有 handler 通过 `State(state): State<AppState>` 获取数据库连接池和 Hub 引用。

### 7.3 WebSocket Hub 设计

```
┌─────────────────────────────────────────┐
│                  Hub                     │
│  ┌─────────────────────────────────────┐│
│  │  rooms: HashMap<RoomId, Room>       ││
│  │    Room {                           ││
│  │      participants: HashMap<UserId,  ││
│  │                   ParticipantInfo>  ││
│  │      // ParticipantInfo {           ││
│  │      //   sender: Sender<Msg>,      ││
│  │      //   role: Role,               ││
│  │      // }                           ││
│  │    }                                ││
│  └─────────────────────────────────────┘│
│                                         │
│  handle_join()   → 添加到房间，广播通知   │
│  handle_leave()  → 移除出房间，广播通知   │
│  handle_offer()  → 转发 Offer 给目标用户 │
│  handle_answer() → 转发 Answer 给目标用户│
│  handle_ice()    → 转发 ICE Candidate   │
│  handle_chat()   → 广播消息 + 持久化     │
│  get_role()      → 查询用户角色          │
│  set_role()      → 设置用户角色          │
│  is_owner()      → 检查是否为 owner      │
│  is_co_host_or_above() → 检查权限       │
│  remove_user()   → 踢出用户             │
└─────────────────────────────────────────┘
```

Hub 通过 `tokio::sync::broadcast` 管理房间内的消息分发，每个 WebSocket 连接持有自己的 `mpsc::Sender` 接收推送。Hub 同时追踪每个参与者的角色用于快速权限检查。

### 7.4 自动晋升逻辑

```
Owner 离开房间时：
  1. 在数据库事务中执行：
     a. 设置 left_at = now()
     b. 查询 room_participants WHERE room_id = ? AND left_at IS NULL AND role = 'co_host'
        ORDER BY joined_at ASC LIMIT 1
     c. 若找到 → UPDATE role = 'owner'
     d. 若未找到 → 查询 role = 'member' ORDER BY joined_at ASC LIMIT 1
        若找到 → UPDATE role = 'owner'
     e. 若均无其他参与者 → UPDATE rooms SET is_active = false
  2. 广播信令：
     - user_left
     - role_changed 或 owner_transferred（若有晋升）
     - room_dissolved（若房间解散）
```

### 7.5 数据库迁移

```sql
-- 001_init.sql (不变)

-- 002_add_role_system.sql
ALTER TABLE users ADD COLUMN site_role VARCHAR(16) NOT NULL DEFAULT 'user';
ALTER TABLE users ADD COLUMN is_banned BOOLEAN NOT NULL DEFAULT false;

ALTER TABLE rooms ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;

ALTER TABLE room_participants
  DROP CONSTRAINT IF EXISTS room_participants_role_check,
  ADD CONSTRAINT room_participants_role_check
  CHECK (role IN ('owner', 'co_host', 'member'));

CREATE UNIQUE INDEX idx_room_active_owner
  ON room_participants (room_id)
  WHERE role = 'owner' AND left_at IS NULL;

CREATE INDEX idx_room_participants_role_joined
  ON room_participants (room_id, role, joined_at)
  WHERE left_at IS NULL;
```

---

## 8. 配置与环境变量

### 后端

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `DATABASE_URL` | PostgreSQL 连接串 | `postgres://localhost:5432/hello_webrtc` |
| `JWT_SECRET` | JWT 签名密钥 | — |
| `SERVER_ADDR` | 监听地址 | `0.0.0.0:3000` |
| `RUST_LOG` | 日志级别 | `info` |
| `STUN_URL` | STUN 服务器地址 | `stun:stun.l.google.com:19302` |

### 前端

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `VITE_API_BASE` | 后端 API 地址 | `http://localhost:3000` |
| `VITE_WS_URL` | WebSocket 地址 | `ws://localhost:3000/ws` |
| `VITE_STUN_URL` | STUN 服务器 | `stun:stun.l.google.com:19302` |

---

## 9. 非功能性要求

| 项目 | 要求 |
|------|------|
| 房间上限 | 单房间最多 8 人（Mesh 架构限制） |
| 消息分页 | 每页 50 条，基于游标（created_at） |
| WebSocket 心跳 | 客户端每 30s 发 ping，服务端超时 60s 断开 |
| 错误处理 | 统一 JSON 错误格式 `{ code, message }` |
| CORS | 开发环境允许 `localhost:5173`（Vite 默认端口） |
| 日志 | 后端使用 `tracing`，结构化日志 |
| 角色一致性 | Hub 内存角色与数据库角色可能短暂不一致，以数据库为准；join_room 时从 DB 读取权威角色 |
| 并发安全 | 自动晋升使用数据库事务 + SELECT FOR UPDATE 保证串行化 |
