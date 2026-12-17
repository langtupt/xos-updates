# XOS updates

Builds of XOS, one release per build. **Settings > Update** on XOS reads
`releases/latest/download/latest.json` and, when there is a newer build, downloads the
release's `kernel` and `bootfs.img.gz`, checks their SHA-256 against `latest.json`, and
writes them to the boot volume.

Releases are made with `cargo xtask os-release --github langtupt/xos-updates`.
The source code of XOS is not in this repository.

---

Các bản dựng của XOS, mỗi bản một release. **Cài đặt > Cập nhật** trên XOS đọc
`latest.json` của release mới nhất, tải `kernel` và `bootfs.img.gz`, kiểm tra SHA-256
rồi ghi vào ổ khởi động.
