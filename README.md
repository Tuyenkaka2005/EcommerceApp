<img width="200"  alt="899f4084-818a-4c2b-93e7-8b67b66a97af" src="https://github.com/user-attachments/assets/5530bd47-1368-4c1f-b359-1cead31047ba" />
<img width="200"  alt="708ff79e-da8e-4f0b-828a-e030654ee0f0" src="https://github.com/user-attachments/assets/fcba0b32-bb20-4104-9f11-d31b76232648" />
<img width="200"  alt="8f3858b7-a0e7-41a3-b1b9-beb0f97c5754" src="https://github.com/user-attachments/assets/dc5a49ec-5c99-4d31-8b40-7eff0ea1677d" />
<img width="200"  alt="43c6a816-655d-446f-b9f6-6c5162997e23" src="https://github.com/user-attachments/assets/bf63df32-b0d4-4fac-87f2-a5811bca5f0e" />
<img width="200"  alt="b158d4f1-432c-41f3-affc-64ca3b80a8da" src="https://github.com/user-attachments/assets/0c2cb070-16a3-488f-bc8b-5241dbe7b825" />
<img width="200" alt="23e24588-6292-4bb1-aa82-3592d24c3202" src="https://github.com/user-attachments/assets/c2c7823b-252d-4a5a-857c-d6d987a449da" />

# 🛒 EcommerceApp - SwiftUI Production Architecture

Một ứng dụng mini E-commerce cấp độ Production được xây dựng hoàn toàn bằng **SwiftUI**. Dự án này là kết quả của **Lab 10**, tập trung vào việc tổ chức kiến trúc ứng dụng (Architecture), quản lý trạng thái phức tạp (State Management) giữa nhiều màn hình và giao tiếp API.

## ✨ Tính năng nổi bật (Features)

*   **🛍️ Product List:** Hiển thị danh sách sản phẩm dạng lưới (Grid) với hiệu ứng **Skeleton Loading** mượt mà trong lúc chờ gọi API.
*   **🔍 Search & Filter:** Tìm kiếm sản phẩm theo tên và lọc theo danh mục (Category) theo thời gian thực.
*   **❤️ Favorites:** Đánh dấu sản phẩm yêu thích và lưu trữ trạng thái.
*   **📦 Product Detail:** Xem chi tiết hình ảnh, giá, mô tả sản phẩm và thêm vào giỏ hàng.
*   **🛒 Shopping Cart:** 
    *   Quản lý danh sách sản phẩm đã thêm.
    *   Tăng/giảm số lượng (Quantity update) hoặc xóa sản phẩm.
    *   Tự động tính toán tổng tiền (Total price calculation).
    *   Hiển thị Empty State nếu giỏ hàng trống.
*   **💳 Checkout Flow:** Xử lý luồng thanh toán và màn hình thành công (Success Screen), tự động dọn dẹp giỏ hàng sau khi đặt hàng.

## 🛠️ Công nghệ & Kiến trúc (Tech Stack & Architecture)

*   **Ngôn ngữ:** Swift 5+
*   **UI Framework:** SwiftUI
*   **Kiến trúc:** MVVM (Model - View - ViewModel)
*   **Networking:** `URLSession` kết hợp với `async/await` để xử lý bất đồng bộ.
*   **State Management:** `@StateObject`, `@EnvironmentObject`, `@Published` để chia sẻ dữ liệu giỏ hàng xuyên suốt ứng dụng.
*   **API:** Sử dụng [Fake Store API](https://fakestoreapi.com/) để lấy dữ liệu sản phẩm thực tế.

## 📁 Cấu trúc thư mục (Folder Structure)

Dự án được tổ chức theo tiêu chuẩn Clean Code, tách biệt rõ ràng giữa UI và Logic:

```text
EcommerceApp/
│
├── Models/
│   ├── Product.swift
│   ├── CartItem.swift
│   └── Category.swift
│
├── Services/
│   └── ProductService.swift
│
├── ViewModels/
│   ├── ProductViewModel.swift
│   ├── CartViewModel.swift
│   └── FavoriteViewModel.swift
│
├── Views/
│   ├── HomeView.swift
│   ├── ProductDetailView.swift
│   ├── CartView.swift
│   ├── CheckoutView.swift
│   └── SuccessView.swift
│
├── Components/
│   ├── ProductCardView.swift
│   ├── CartItemView.swift
│   ├── QuantityStepper.swift
│   ├── PriceView.swift
│   └── EmptyCartView.swift
│
└── EcommerceApp.swift
```
UI FLOW
```
Home
├── Product Detail
│     └── Add To Cart
│
├── Cart
│     └── Checkout
│            └── Success
│
└── Favorites
```
