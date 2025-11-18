# 在 macOS (ARM64 / Apple Silicon) 上安装 MongoDB — 详尽步骤

以下教程适用于 Apple Silicon（M1/M2 等 ARM64）机器，包含 Homebrew 安装、服务启动、基础配置、认证创建及常见问题排查，也给出 Docker 可选方案。

> 先决条件：macOS（建议 12+），已连接互联网。Homebrew 推荐用于管理包（Apple Silicon 默认前缀 /opt/homebrew）。

---

## 1. 验证平台
```bash
uname -m      # 应输出: arm64
sw_vers       # 查看 macOS 版本
```

---

## 2. 安装 Homebrew（若已安装可跳过）
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
# 安装后将 /opt/homebrew/bin 添加到 PATH（按 Homebrew 安装脚本提示操作）
```

---

## 3. 使用 Homebrew 安装 MongoDB（社区版）
1. 添加官方 tap：
```bash
brew tap mongodb/brew
```
2. 安装（可指定版本，如 mongodb-community@6.0，或直接安装 mongodb-community）：
```bash
brew install mongodb-community
```
3. 安装 mongosh（MongoDB Shell）：
```bash
brew install mongosh
```

说明：Homebrew 在 Apple Silicon 上通常会提供适配的包；若出现兼容问题，可使用 Docker 方式（见第 8 节）。

---

## 4. 数据目录与配置路径（Homebrew 默认）
- 数据目录（一般）: /opt/homebrew/var/mongodb 或 /usr/local/var/mongodb（视 Homebrew 前缀而定）
- 日志文件: /opt/homebrew/var/log/mongodb/mongo.log
- 配置文件: /opt/homebrew/etc/mongod.conf

创建目录并设置权限（如需要）：
```bash
mkdir -p /opt/homebrew/var/mongodb /opt/homebrew/var/log/mongodb
chown -R $(whoami) /opt/homebrew/var/mongodb /opt/homebrew/var/log/mongodb
```

---

## 5. 启动/停止 MongoDB
- 以 macOS 服务方式（推荐）：
```bash
brew services start mongodb-community
# 停止
brew services stop mongodb-community
# 重启
brew services restart mongodb-community
```
- 前台运行（调试）：
```bash
mongod --config /opt/homebrew/etc/mongod.conf
```

---

## 6. 验证连接
```bash
mongosh            # 进入 shell（默认连接 mongodb://127.0.0.1:27017）
# 或
mongosh --eval 'db.runCommand({ connectionStatus: 1 })'
```

---

## 7. 创建管理员用户与开启认证
1. 进入 mongosh（未开启认证时）：
```js
use admin
db.createUser({
    user: "admin",
    pwd: "12345678",
    roles: [{ role: "root", db: "admin" }]
})
```
2. 在配置文件中启用认证（编辑 /opt/homebrew/etc/mongod.conf）：
```yaml
security:
    authorization: "enabled"
```
3. 重启服务：
```bash
brew services restart mongodb-community
```
4. 使用认证连接：
```bash
mongosh -u admin -p --authenticationDatabase admin
# 输入密码后连接
```

---

## 8. 可选：使用 Docker（若不想在宿主机直接安装）
Docker 镜像通常支持 ARM64（请确认 image 支持平台）。
```bash
docker pull mongo:6.0
docker run -d --name mongo-arm -p 27017:27017 -v ~/mongo-data:/data/db mongo:6.0
# 连接
mongosh "mongodb://localhost:27017"
```

---

## 9. 常见问题与排查
- 无法启动 / 端口占用：检查 27017 是否被占用 `lsof -i :27017`，释放或修改 mongod 端口。
- 权限问题：确认数据目录归当前用户所有并可读写。
- 配置文件无效：查看日志 /opt/homebrew/var/log/mongodb/mongo.log 获取错误信息。
- Homebrew 安装错误：执行 `brew update && brew doctor` 检查环境。
- 如果遇到架构不兼容（极少）：考虑使用 Docker 或下载 MongoDB 官方为 macOS 提供的 Apple Silicon 发行包（若有）。

---

## 10. 卸载（若需）
```bash
brew services stop mongodb-community
brew uninstall mongodb-community
brew untap mongodb/brew
# 手动删除数据与日志（谨慎）
rm -rf /opt/homebrew/var/mongodb /opt/homebrew/var/log/mongodb /opt/homebrew/etc/mongod.conf
```

---

以上覆盖在 Apple Silicon 上通过 Homebrew 安装、配置、启动、认证及 Docker 替代方案的常用步骤。如需指定 MongoDB 版本或集群（replica set / sharding）配置，可提供进一步示例和配置片段。