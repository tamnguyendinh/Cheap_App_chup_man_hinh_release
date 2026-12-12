# Changelog — QuickCap

## [Version 0.1.1] - 2026-12-12: Windows x64 MSI Installer & Official Desktop Release

- Phát hành chính thức bộ cài đặt Windows x64 (`quickcap-0.1.1-windows-x64.msi`) đóng gói bằng PyInstaller + WiX Toolset v5 (cài đặt per-user tại `%LocalAppData%\Programs\QuickCap`, tự tạo shortcut Start Menu & Desktop, hỗ trợ MajorUpgrade).
- Bổ sung bộ quy chuẩn phát hành nhánh `app-desktop`:
  - `scripts/bump_version.ps1`: khóa biên phiên bản `0..99`, tự cuốn Base-100 tại `.99`, khóa nhảy phiên bản `-AllowVersionJump`, đồng bộ tự động `src/quickcap/__init__.py` và `pyproject.toml`.
  - `scripts/build_windows.ps1` cùng cấu hình `packaging/windows/*`: kiểm tra tĩnh, sinh biểu tượng đa độ phân giải `quickcap.ico`, đồng bộ `VS_VERSION_INFO`, kiểm chứng thực thi `quickcap.exe --version`, kiểm chứng metadata MSI và xuất `checksums.txt` chuẩn SHA-256.
  - `scripts/push_clean_github.ps1`: đẩy mã nguồn sạch tách riêng thư mục nội bộ (`reports/`, `docs/`, `plans/`).
  - `updater/publish_release_github.ps1`: Cổng chống bypass 2 nguồn (`change.md` fail-fast + GitHub `releases/latest` fail-closed), quy trình 2 pha `-StageOnly`/`-SkipBuild`, Zero-Code orphan tree và xuất bản GitHub Release atomic.
  - `scripts/test_release_version_guard.ps1`: bộ kiểm thử cô lập 20 trường hợp bao phủ ma trận 9 tình huống quản lý phiên bản và Cổng 2 nguồn.
- Toàn bộ 69/69 unit & integration tests của QuickCap đạt PASS.

## [Version 0.1.0] - 2026-12-12: Initial QuickCap Windows Desktop Implementation

- Triển khai đầy đủ ứng dụng chụp màn hình & chú thích vector Windows `QuickCap` (Python 3.13 + PySide6 + Win32) từ commit `bf9c741`.
- Chụp đa màn hình Per-Monitor DPI qua `mss` (`RGB32`), lớp phủ chọn vùng toàn màn hình và thanh công cụ nổi (`FloatingToolbar`) định vị thích ứng.
- Bộ công cụ chú thích vector hoàn chỉnh: mũi tên, hình chữ nhật, đường thẳng, văn bản, tự do, hoàn tác/làm lại (`Undo`/`Redo`), di chuyển & chỉnh sửa trực tiếp, kết xuất ảnh chất lượng gốc (`AnnotationCompositor`).
- Xuất ảnh nguyên tử (`ExportService`), quản lý tệp tạm tự dọn (`StagingManager`), ghi đồng thời ảnh & tệp vào Windows Clipboard (`clipboard_win`), hỗ trợ nhận diện cửa sổ ứng dụng chat đang chạy và chia sẻ nhanh (`SharePopover`, `win_share`).
- Quản lý chạy đơn bản thể (`SingleInstanceGuard`), phím tắt toàn cục Win32 (`GlobalHotkeyManager`), biểu tượng khay hệ thống (`TrayController`), bảng điều khiển (`ControlWindow`), lưu cấu hình bền vững (`ConfigStore`) và tùy chọn khởi động cùng Windows (`HKCU\...\Run`).
- Bộ kiểm thử tự động 69 unit & integration tests (`.\scripts\test.ps1`).
