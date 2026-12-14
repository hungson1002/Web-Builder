<div align="center">

# Web Builder

**Công cụ thiết kế website kéo thả, nhiều trang, cộng tác real-time**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&logo=clerk&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

<img src="docs/images/builder.webp" alt="Giao diện Web Builder" width="100%" />

</div>

---

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Ảnh chụp màn hình](#ảnh-chụp-màn-hình)
- [Tính năng](#tính-năng)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Cộng tác real-time](#cộng-tác-real-time)
- [Cơ sở dữ liệu](#cơ-sở-dữ-liệu)
- [REST API](#rest-api)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Cài đặt & chạy](#cài-đặt--chạy)
- [Thành viên](#thành-viên)

---

## Giới thiệu

**Web Builder** cho phép tạo website bằng cách kéo thả thành phần lên canvas mà không cần viết code. Người dùng có thể thiết kế nhiều trang, chỉnh style theo từng kích thước màn hình (desktop / tablet / mobile), mời người khác cùng chỉnh sửa theo thời gian thực, rồi xuất ra HTML/CSS thuần.

Đây là **đồ án chuyên ngành** (09/2025 – 12/2025) của nhóm 3 người.

## Ảnh chụp màn hình

<table>
  <tr>
    <td width="50%"><img src="docs/images/properties.webp" alt="Bảng thuộc tính" /><br/><sub><b>Chỉnh sửa phần tử:</b> chọn phần tử để sửa nội dung, style, layout, hiệu ứng</sub></td>
    <td width="50%"><img src="docs/images/light.webp" alt="Giao diện sáng" /><br/><sub><b>Light mode</b> và quản lý nhiều trang</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/mobile.webp" alt="Chế độ mobile" /><br/><sub><b>Responsive:</b> chỉnh riêng cho desktop / tablet / mobile</sub></td>
    <td width="50%"><img src="docs/images/export.webp" alt="Xuất website" /><br/><sub><b>Xuất website:</b> HTML + CSS, có tuỳ chọn responsive và minify</sub></td>
  </tr>
</table>

## Tính năng

| Nhóm | Tính năng |
|---|---|
| 🧱 **Kéo thả** | **93 thành phần** trong 15 nhóm (cơ bản, layout, form, media, e-commerce, data display, marketing…) · Snap to grid · Undo / Redo · Layers panel |
| 📄 **Nhiều trang** | Thêm, đổi tên, nhân bản, sắp xếp trang · Header / Section / Footer · Site Style dùng chung |
| 📱 **Responsive** | Chỉnh style riêng cho desktop / tablet / mobile · Preview trước khi xuất |
| 🤝 **Cộng tác** | Mời qua link có token · Phân quyền owner / editor / viewer · Thấy con trỏ, vùng chọn và trạng thái đang gõ của người khác |
| 💾 **Lưu trữ** | Auto-save mỗi 30 giây · Lịch sử chỉnh sửa (thêm / sửa / xoá / nhân bản / di chuyển) · Upload ảnh và video lên Cloudinary |
| 📦 **Xuất code** | Xuất `index.html` + `styles.css` cho từng trang, tuỳ chọn responsive CSS, minify, comment, navigation |
| 🛡️ **Quản trị** | Đăng nhập bằng Clerk, đồng bộ user qua webhook (Svix) · Admin dashboard: thống kê, quản lý user / project, xoá mềm và khôi phục |

## Kiến trúc hệ thống

```mermaid
flowchart LR
    U([👤 Người dùng])

    subgraph Client["🖥️ Client · Next.js + React + TypeScript"]
        UI[Builder UI<br/>Radix UI + Tailwind]
        DND[react-dnd<br/>Canvas kéo thả]
        SIO_C[Socket.IO client]
    end

    subgraph Server["⚙️ Server · Node.js + Express + TypeScript"]
        REST[REST API<br/>/api/*]
        SIO_S[Socket.IO server<br/>phòng theo project]
        WH[Clerk webhook<br/>xác thực bằng Svix]
        PR[Prisma ORM]
    end

    CLERK[🔐 Clerk<br/>Authentication]
    DB[(🍃 MongoDB)]
    CLD[(☁️ Cloudinary<br/>ảnh / video)]

    U --> UI
    UI --> DND
    UI -- đăng nhập --> CLERK
    UI -- HTTP / JSON --> REST
    SIO_C <-- WebSocket --> SIO_S
    UI --- SIO_C
    CLERK -- user.created / updated / deleted --> WH
    REST --> PR
    SIO_S --> PR
    WH --> PR
    PR --> DB
    REST -- upload --> CLD
```

- **Client:** Next.js App Router. Trạng thái builder (phần tử, trang, breakpoint, lịch sử undo/redo) được quản lý bằng các custom hook (`use-builder-state`, `use-collaboration`, `use-auto-save`).
- **Server:** Express phục vụ REST API và Socket.IO trên cùng một HTTP server (cổng `4000`).
- **Xác thực:** Clerk lo đăng nhập phía client. Khi user được tạo, sửa hoặc xoá, Clerk gọi webhook và server kiểm tra chữ ký bằng Svix trước khi ghi vào MongoDB.

## Cộng tác real-time

Mỗi project là một phòng Socket.IO. Khi một người thay đổi canvas, server kiểm tra quyền (chỉ `owner` / `editor` được sửa) rồi phát sự kiện cho những người còn lại trong phòng.

```mermaid
sequenceDiagram
    autonumber
    actor A as Người dùng A (editor)
    participant S as Socket.IO server
    participant D as MongoDB
    actor B as Người dùng B

    A->>S: join-project {projectId}
    S->>D: Kiểm tra quyền + lưu ActiveSession
    S-->>B: user-joined
    S-->>A: active-users
    A->>S: cursor-move {x, y}
    S-->>B: cursor-update
    A->>S: element-change {element}
    S->>S: Kiểm tra role là owner / editor
    S-->>B: element-changed
    A->>S: layout-change {sections}
    S-->>B: layout-changed
    A->>S: leave-project / disconnect
    S-->>B: user-left
```

Các sự kiện hỗ trợ: `join-project`, `leave-project`, `cursor-move`, `selection-change`, `element-change`, `layout-change`, `start-typing`, `stop-typing`. Viewer không có quyền sẽ nhận `access-denied`.

## Cơ sở dữ liệu

MongoDB, truy cập qua Prisma (`server/prisma/schema.prisma`):

```mermaid
erDiagram
    USER ||--o{ PROJECT : "sở hữu"
    USER ||--o{ EDIT_HISTORY : "thực hiện"
    PROJECT ||--o{ PAGE : "gồm"
    PROJECT ||--o{ PROJECT_COLLABORATOR : "chia sẻ cho"
    PROJECT ||--o{ PROJECT_INVITATION : "lời mời"
    PROJECT ||--o{ EXPORT : "bản xuất"
    PAGE ||--o{ COMPONENT : "chứa"
    PAGE ||--o{ EDIT_HISTORY : "ghi lại"

    USER {
        ObjectId id PK
        string clerk_id UK
        string email UK
        string role "user / admin"
        boolean is_deleted "xoá mềm"
    }
    PROJECT {
        ObjectId id PK
        string clerk_id FK
        string name
        boolean is_public
    }
    PAGE {
        ObjectId id PK
        ObjectId project_id FK
        string name
        json json_structure
    }
    COMPONENT {
        ObjectId id PK
        ObjectId page_id FK
        ObjectId parent_id "lồng nhau"
        string type
        json properties
        int order_index
    }
    PROJECT_COLLABORATOR {
        ObjectId project_id FK
        string clerk_id
        string role "owner / editor / viewer"
    }
    PROJECT_INVITATION {
        ObjectId project_id FK
        string email
        string token UK
        string status
        datetime expires_at
    }
    EDIT_HISTORY {
        ObjectId page_id FK
        string clerk_id FK
        string action "ADD / UPDATE / DELETE / DUPLICATE / MOVE"
        json component_snapshot
    }
    EXPORT {
        ObjectId project_id FK
        json json_snapshot
        string bundle_path
    }
```

Ngoài ra còn bảng `ActiveSession` lưu người đang online trong project (màu con trỏ, vị trí con trỏ).

## REST API

| Prefix | Chức năng chính |
|---|---|
| `/api/users` | Webhook Clerk (`POST /clerk`), trạng thái tài khoản |
| `/api/projects` | CRUD project, lấy project theo user, kiểm tra quyền của user trong project |
| `/api/pages` | CRUD trang, sắp xếp thứ tự trang |
| `/api/history` | Lịch sử chỉnh sửa theo trang, dọn lịch sử cũ |
| `/api/collaboration` | Collaborator, lời mời (tạo / chấp nhận bằng token), phiên đang hoạt động |
| `/api/cloudinary` | Upload ảnh / video (từ file hoặc URL) |
| `/api/admin` | Thống kê, quản lý user / project, xoá mềm và khôi phục user |
| `/health` | Health check |

Chi tiết từng endpoint: [server/API.md](./server/API.md)

## Cấu trúc thư mục

```text
Web-Builder/
├── client/                    # Next.js + React + TypeScript
│   ├── app/                   # App Router: builder, admin, invite, sign-in / sign-up
│   ├── components/
│   │   ├── builder/           # Canvas, component library, properties, layers, export…
│   │   ├── admin/             # Admin dashboard
│   │   └── ui/                # Radix UI components
│   ├── hooks/                 # use-builder-state, use-collaboration, use-auto-save…
│   ├── api/                   # Gọi REST API
│   └── lib/                   # Kiểu dữ liệu, danh mục component, export HTML/CSS
├── server/                    # Express + TypeScript
│   ├── prisma/schema.prisma   # Schema MongoDB
│   └── src/
│       ├── routes/            # Định nghĩa route
│       ├── controllers/       # Xử lý request
│       ├── socket-server.ts   # Cộng tác real-time
│       └── config/            # Cloudinary
└── docs/images/               # Ảnh dùng trong README
```

## Cài đặt & chạy

**Yêu cầu:** Node.js 18+, MongoDB (Atlas hoặc replica set), tài khoản [Clerk](https://clerk.com) và [Cloudinary](https://cloudinary.com).

### 1. Server

```bash
cd server
npm install
```

Tạo `server/.env`:

```env
PORT=4000
DATABASE_URL="mongodb+srv://<user>:<password>@<cluster>/web_builder"
CLIENT_URL=http://localhost:3000
CLERK_WEBHOOK_SECRET=whsec_xxx
CLOUDINARY_CLOUD_NAME=xxx
CLOUDINARY_API_KEY=xxx
CLOUDINARY_API_SECRET=xxx
```

```bash
npx prisma generate
npx prisma db push
npm run dev        # http://localhost:4000
```

### 2. Client

```bash
cd client
npm install
```

Tạo `client/.env.local`:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_SERVER_URL=http://localhost:4000
```

```bash
npm run dev        # http://localhost:3000
```

> Để đồng bộ user, trỏ webhook trong Clerk Dashboard về `https://<server>/api/users/clerk` (khi chạy local có thể dùng ngrok).

## Thành viên

- **Nguyễn Hùng Sơn** · [@hungson1002](https://github.com/hungson1002)
- **Lê Anh Tiến** · [@runeeyes584](https://github.com/runeeyes584)
- **Dương Phúc Khang** · [@Flower-unfurl](https://github.com/Flower-unfurl)

## License

[MIT](LICENSE)
