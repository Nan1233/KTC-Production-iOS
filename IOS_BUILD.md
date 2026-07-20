# Build ứng dụng iOS – KTC Production

## Yêu cầu
- macOS
- Xcode bản mới
- Node.js 22 trở lên
- Apple ID; cần Apple Developer Program để phát hành TestFlight/App Store

## Cài và đồng bộ
```bash
npm install
npm run ios:sync
npm run ios:open
```

## Chạy trên iPhone/Simulator
1. Mở project trong Xcode bằng `npm run ios:open`.
2. Chọn target **App**.
3. Trong **Signing & Capabilities**, chọn Team Apple Developer của bạn.
4. Giữ Bundle Identifier là `vn.ktc.production` hoặc đổi sang ID duy nhất của công ty.
5. Chọn iPhone Simulator hoặc iPhone thật rồi bấm Run.

## Mỗi lần sửa frontend
```bash
npm run ios:sync
```
Sau đó quay lại Xcode và Run/Archive lại.

## Xuất TestFlight/App Store
Trong Xcode chọn **Product → Archive → Distribute App**.

## Backend
Ứng dụng đang gọi:
`https://worker-management-system-2-5jqv.onrender.com/api`
