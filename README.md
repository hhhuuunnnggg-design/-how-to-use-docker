# 🐳 Học Docker - Tài liệu tham khảo

## 📖 Giới thiệu

Docker là một công cụ containerization giúp đóng gói ứng dụng và các dependencies của nó vào một container nhẹ, có thể chạy trên bất kỳ môi trường nào.

## 🔧 Cú pháp chung

```bash
docker <command> <action-command> [option]
```

**Ví dụ:**

```bash
docker container run --publish 8080:80 --detach nginx:1.20.1
```

## 🚀 Các lệnh cơ bản

### 1. Chạy container

#### Chạy container cơ bản

```bash
docker container run --publish 8080:80 --detach nginx:1.20.1
```

**Giải thích:**

- `container`: Đối tượng chính (container)
- `run`: Hành động (chạy)
- `--publish 8080:80`: Chuyển tiếp port 8080 của máy host đến port 80 của container
- `--detach`: Chạy container ở background, cho phép bạn tiếp tục sử dụng terminal
- `nginx:1.20.1`: Image và version

#### Chạy container với tên tùy chỉnh

```bash
docker container run --publish 8081:80 --name learn_docker --detach nginx:1.20.1
```

**Giải thích:**

- `--name learn_docker`: Đặt tên cho container là "learn_docker"

#### Chạy MongoDB

```bash
docker container run --name mongoserver1 -d mongo
```

### 2. Quản lý container

#### Xem danh sách container

```bash
# Xem container đang chạy
docker container ls

# Xem tất cả container (bao gồm đã dừng)
docker container ls -a
```

#### Dừng container

```bash
docker container stop <container_id>
```

#### Xem thống kê container

```bash
docker container stats
```

#### Xem cấu hình chi tiết

```bash
docker container inspect <container_id>
```

### 3. Quản lý Image

#### Xem danh sách image

```bash
docker image ls
```

**Kết quả mẫu:**

```
REPOSITORY    TAG     IMAGE ID       CREATED         SIZE
mongo         latest  cf340b1e5283   8 days ago      1.22GB
postgres      17      29e0bb09c8e7   4 weeks ago     641MB
```

## 🎯 Khái niệm quan trọng

### Image vs Container

- **Image**: Là một template chứa ứng dụng và môi trường cần thiết
- **Container**: Là một instance (thể hiện) của image khi được chạy

**Ví dụ dễ hiểu:**

- Image giống như file cài đặt ứng dụng (.exe, .dmg)
- Container giống như khi bạn mở ứng dụng đó lên và sử dụng
- Một image có thể tạo ra nhiều container khác nhau

## 📝 Ghi chú quan trọng

- `--detach` hoặc `-d`: Chạy container ở background
- `--publish` hoặc `-p`: Chuyển tiếp port giữa host và container
- `--name`: Đặt tên cho container
- Mỗi container có một ID duy nhất để quản lý

## 🔗 Tài liệu tham khảo

- [Docker Official Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/) - Kho lưu trữ image

---

_Tài liệu này được tạo dựa trên ghi chú học tập cá nhân. Hãy thực hành thường xuyên để nắm vững kiến thức!_ 🚀
