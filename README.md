<div align="center">

<img src="docs/images/banner.webp" alt="Web Builder" width="100%" />

<br/>
<br/>

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&logo=clerk&logoColor=white) ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white) ![license MIT](https://img.shields.io/badge/license_MIT-blue?style=flat-square)

[Tính năng](#tính-năng) · [Cộng tác real-time](#cộng-tác-real-time) · [Bắt đầu nhanh](#bắt-đầu-nhanh) · [Kiến trúc](#kiến-trúc) · [API](#rest-api)

</div>

**Web Builder** là công cụ tạo website bằng kéo thả, không cần viết code. Thiết kế nhiều trang, chỉnh riêng cho từng kích thước màn hình, mời đồng đội cùng sửa theo thời gian thực, rồi xuất ra HTML / CSS thuần để host ở đâu cũng được.

<img src="docs/images/demo.webp" alt="Demo kéo thả" width="100%" />

## Tính năng

<table>
  <tr>
    <td width="56%"><img src="docs/images/feat-dnd.webp" alt="Kéo thả 93 thành phần" /></td>
    <td width="44%" valign="middle"><h3>Kéo thả 93 thành phần</h3>Thư viện 15 nhóm: cơ bản, layout, form, media, e-commerce, data display, marketing… Kéo vào canvas, bám lưới, sắp xếp bằng Layers panel, undo / redo thoải mái.</td>
  </tr>
  <tr>
    <td width="44%" valign="middle"><h3>Chỉnh từng phần tử</h3>Chọn một phần tử để sửa nội dung, style, layout và hiệu ứng ở bảng Properties. Thao tác nhanh ngay trên canvas: nhân bản, xoá, di chuyển.</td>
    <td width="56%"><img src="docs/images/feat-props.webp" alt="Chỉnh từng phần tử" /></td>
  </tr>
  <tr>
    <td width="56%"><img src="docs/images/feat-mobile.webp" alt="Responsive theo breakpoint" /></td>
    <td width="44%" valign="middle"><h3>Responsive theo breakpoint</h3>Chuyển giữa desktop, tablet, mobile và chỉnh style riêng cho từng kích thước. Bật Preview để xem như người dùng thật.</td>
  </tr>
  <tr>
    <td width="44%" valign="middle"><h3>Xuất HTML / CSS sạch</h3>Mỗi trang xuất ra <code>index.html</code> + <code>styles.css</code>. Tuỳ chọn responsive CSS, minify, giữ comment và tự sinh navigation giữa các trang.</td>
    <td width="56%"><img src="docs/images/feat-export.webp" alt="Xuất HTML / CSS sạch" /></td>
  </tr>
</table>

Ngoài ra: quản lý **nhiều trang** (header / section / footer, Site Style dùng chung) · **auto-save** mỗi 30 giây · **lịch sử chỉnh sửa** · upload ảnh, video lên **Cloudinary** · **trang quản trị** thống kê và quản lý user / project.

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

Lời mời được gửi qua link có token. Mỗi người trong project có một vai trò: `owner`, `editor` hoặc `viewer`.

## Bắt đầu nhanh

**Yêu cầu:** Node.js 18+, MongoDB (Atlas hoặc replica set), tài khoản [Clerk](https://clerk.com) và [Cloudinary](https://cloudinary.com).

**1. Server**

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

**2. Client**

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

## Kiến trúc

<img src="docs/images/architecture.webp" alt="Kiến trúc hệ thống" width="100%" />

- **Client:** Next.js App Router. Trạng thái builder (phần tử, trang, breakpoint, undo / redo) nằm trong các hook `use-builder-state`, `use-collaboration`, `use-auto-save`.
- **Server:** Express phục vụ REST API và Socket.IO trên cùng một HTTP server.
- **Xác thực:** Clerk lo đăng nhập. Khi user được tạo, sửa hoặc xoá, Clerk gọi webhook và server kiểm tra chữ ký bằng Svix trước khi ghi vào MongoDB.

<details>
<summary><b>Mô hình dữ liệu (Prisma + MongoDB)</b></summary>
<br/>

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

</details>

<details>
<summary><b>Cấu trúc thư mục</b></summary>
<br/>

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

</details>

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

## Nhóm phát triển

Đồ án chuyên ngành (09/2025 – 12/2025).

| | Thành viên | GitHub |
|---|---|---|
| <img src="https://github.com/hungson1002.png" width="40" /> | Nguyễn Hùng Sơn | [@hungson1002](https://github.com/hungson1002) |
| <img src="https://github.com/runeeyes584.png" width="40" /> | Lê Anh Tiến | [@runeeyes584](https://github.com/runeeyes584) |
| <img src="https://github.com/Flower-unfurl.png" width="40" /> | Dương Phúc Khang | [@Flower-unfurl](https://github.com/Flower-unfurl) |

## License

[MIT](LICENSE)
