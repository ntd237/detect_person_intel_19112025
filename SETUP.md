# Hướng Dẫn Cài Đặt và Sử Dụng (Hỗ Trợ Intel GPU)

Tài liệu này hướng dẫn cài đặt và chạy ứng dụng nhận diện người sử dụng YOLOv8 với hỗ trợ tăng tốc phần cứng trên Intel Integrated Graphics (Intel UHD/Iris Xe) thông qua OpenVINO.

## 1. Yêu Cầu Hệ Thống

- **OS**: Windows 10/11
- **Python**: 3.8 - 3.11
- **Phần cứng**:
  - CPU Intel Core thế hệ 6 trở lên (Skylake)
  - GPU tích hợp: Intel UHD Graphics, Intel Iris Xe, hoặc Intel Arc (tùy chọn)
- **Driver**: Cài đặt driver đồ họa Intel mới nhất từ [Intel Download Center](https://www.intel.com/content/www/us/en/download-center/home.html).

## 2. Cài Đặt Môi Trường

1.  **Tạo môi trường ảo (khuyên dùng):**
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

2.  **Cài đặt thư viện:**
    ```bash
    pip install -r requirements.txt
    ```
    *Lưu ý: File `requirements.txt` đã bao gồm `openvino` và `ultralytics`.*

## 3. Cấu Hình

Mở file `resources/configs/config.yaml` và chỉnh sửa phần `model`:

```yaml
model:
  path: "resources/models/yolov8m.pt"
  device: "openvino"  # Quan trọng: Đặt là "openvino" để kích hoạt Intel GPU/CPU tối ưu
  confidence_threshold: 0.5
  classes: [0]
```

## 4. Chạy Ứng Dụng

Chạy file `main.py`:

```bash
python main.py
```

### Lưu ý khi chạy lần đầu:
- Khi bạn chạy lần đầu tiên với `device: "openvino"`, ứng dụng sẽ tự động **export** model từ định dạng `.pt` sang định dạng OpenVINO (thư mục `yolov8m_openvino_model`).
- Quá trình export có thể mất vài phút.
- Các lần chạy sau sẽ tự động sử dụng model OpenVINO đã export để khởi động nhanh hơn.

## 5. Xử Lý Sự Cố

- **Lỗi thiếu thư viện DLL**: Đảm bảo bạn đã cài đặt [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170).
- **Hiệu suất thấp**: Kiểm tra xem OpenVINO có đang chạy trên GPU không. Mặc định OpenVINO sẽ tự động chọn thiết bị tốt nhất (AUTO).
