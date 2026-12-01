# Homebrew 保姆级使用教程 - Java和前端程序员专用

## 1. 什么是 Homebrew？

Homebrew 是 macOS（和 Linux）上的包管理器，它简化了在 macOS 系统上安装、更新和管理软件的过程。对于开发人员来说，它是一个非常有用的工具，可以快速安装各种开发工具和环境。

## 2. 安装 Homebrew

### 2.1. 系统要求

- macOS 10.13 或更高版本（推荐）
- Xcode 命令行工具（安装过程中会自动提示安装）

### 2.2. 安装步骤

1. 打开终端（Terminal）
2. 运行以下命令安装 Homebrew：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

3. 按照屏幕上的提示操作，可能需要输入密码
4. 安装完成后，运行以下命令验证安装：

```bash
brew --version
```

如果显示版本号，说明安装成功。

### 2.3. 安装过程中可能遇到的问题

#### 2.3.1. 网络问题

由于网络环境，可能无法从 GitHub 直接下载安装脚本。可以尝试使用国内镜像：

```bash
/bin/bash -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"
```

#### 2.3.2. 权限问题

如果遇到权限问题，确保你的用户账户有管理员权限。

## 3. Homebrew 基础命令

| 命令 | 说明 |
|------|------|
| `brew --version` | 查看 Homebrew 版本 |
| `brew help` | 显示帮助信息 |
| `brew install <formula>` | 安装软件包 |
| `brew uninstall <formula>` | 卸载软件包 |
| `brew search <text>` | 搜索软件包 |
| `brew list` | 列出已安装的软件包 |
| `brew update` | 更新 Homebrew 本身 |
| `brew outdated` | 查看过时的软件包 |
| `brew upgrade` | 升级所有过时的软件包 |
| `brew upgrade <formula>` | 升级指定的软件包 |
| `brew info <formula>` | 显示软件包信息 |

## 4. Java 程序员必备工具

### 4.1. 安装 Java 开发环境

#### 4.1.1. 安装不同版本的 JDK

```bash
# 搜索可用的 Java 版本
brew search openjdk

# 安装最新的 OpenJDK
brew install openjdk

# 安装特定版本的 OpenJDK
brew install openjdk@11
brew install openjdk@17
brew install openjdk@21
```

#### 4.1.2. 配置 Java 环境变量

安装完成后，需要配置环境变量才能正常使用：

```bash
# 创建符号链接（以 OpenJDK 11 为例）
sudo ln -sfn /opt/homebrew/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk

# 添加到 ~/.zshrc 或 ~/.bash_profile
export JAVA_HOME=/opt/homebrew/opt/openjdk@11
export PATH=$JAVA_HOME/bin:$PATH
```

#### 4.1.3. 管理多个 Java 版本

使用 `jenv` 工具管理多个 Java 版本：

```bash
# 安装 jenv
brew install jenv

# 配置 jenv（添加到 ~/.zshrc 或 ~/.bash_profile）
export PATH="$HOME/.jenv/bin:$PATH"
eval "$(jenv init -)"

# 添加 Java 版本到 jenv
jenv add /opt/homebrew/opt/openjdk@11/libexec/openjdk.jdk/Contents/Home
jenv add /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home

# 查看可用的 Java 版本
jenv versions

# 设置全局 Java 版本
jenv global 11.0

# 为特定项目设置 Java 版本
jenv local 17.0
```

### 4.2. 构建工具

#### 4.2.1. Maven

```bash
# 安装 Maven
brew install maven

# 验证安装
mvn --version
```

#### 4.2.2. Gradle

```bash
# 安装 Gradle
brew install gradle

# 验证安装
gradle --version
```

### 4.3. 应用服务器

#### 4.3.1. Tomcat

```bash
# 安装 Tomcat
brew install tomcat

# 启动 Tomcat
catalina run

# Tomcat 安装路径
ls /opt/homebrew/opt/tomcat/libexec
```

### 4.4. 数据库

#### 4.4.1. MySQL

```bash
# 安装 MySQL
brew install mysql

# 启动 MySQL 服务
brew services start mysql

# 初始化 MySQL
mysql_secure_installation

# 登录 MySQL
mysql -u root -p
```

#### 4.4.2. PostgreSQL

```bash
# 安装 PostgreSQL
brew install postgresql

# 启动 PostgreSQL 服务
brew services start postgresql

# 创建数据库用户
createdb

# 登录 PostgreSQL
psql postgres
```

#### 4.4.3. Redis

```bash
# 安装 Redis
brew install redis

# 启动 Redis 服务
brew services start redis

# 连接 Redis
redis-cli
```

### 4.5. 开发工具

#### 4.5.1. IntelliJ IDEA CE（社区版）

```bash
# 安装 IntelliJ IDEA CE
brew install --cask intellij-idea-ce
```

#### 4.5.2. Visual Studio Code

```bash
# 安装 Visual Studio Code
brew install --cask visual-studio-code
```

## 5. 前端程序员必备工具

### 5.1. Node.js 和 npm

#### 5.1.1. 安装 Node.js

```bash
# 安装最新的 Node.js
brew install node

# 验证安装
node --version
npm --version
```

#### 5.1.2. 安装特定版本的 Node.js

```bash
# 安装 n（Node.js 版本管理工具）
brew install n

# 安装特定版本的 Node.js
sudo n 16.14.0
sudo n 18.12.0

# 切换 Node.js 版本
n
```

#### 5.1.3. 使用 nvm 管理 Node.js 版本

```bash
# 安装 nvm
brew install nvm

# 配置 nvm（添加到 ~/.zshrc 或 ~/.bash_profile）
export NVM_DIR="$HOME/.nvm"
source $(brew --prefix nvm)/nvm.sh

# 安装特定版本的 Node.js
nvm install 16
nvm install 18

# 切换 Node.js 版本
nvm use 16
nvm use 18

# 设置默认版本
nvm alias default 18
```

### 5.2. 包管理器

#### 5.2.1. Yarn

```bash
# 安装 Yarn
brew install yarn

# 验证安装
yarn --version
```

#### 5.2.2. pnpm

```bash
# 安装 pnpm
brew install pnpm

# 验证安装
pnpm --version
```

### 5.3. 构建工具

#### 5.3.1. Webpack

```bash
# 全局安装 Webpack
npm install -g webpack webpack-cli

# 或者在项目中安装
npm install webpack webpack-cli --save-dev
```

#### 5.3.2. Vite

```bash
# 全局安装 Vite
npm install -g create-vite

# 创建 Vite 项目
create-vite my-vue-app --template vue
```

### 5.4. 框架和库

#### 5.4.1. React

```bash
# 创建 React 应用
npx create-react-app my-app
```

#### 5.4.2. Vue CLI

```bash
# 安装 Vue CLI
npm install -g @vue/cli

# 创建 Vue 项目
vue create my-project
```

#### 5.4.3. Angular CLI

```bash
# 安装 Angular CLI
npm install -g @angular/cli

# 创建 Angular 项目
ng new my-app
```

### 5.5. 开发工具

#### 5.5.1. Git

```bash
# 安装 Git（通常已预装）
brew install git

# 配置 Git
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```

#### 5.5.2. Docker

```bash
# 安装 Docker Desktop
brew install --cask docker

# 启动 Docker Desktop（从 Applications 启动）
```

#### 5.5.3. HTTP 服务器

```bash
# 安装 http-server
npm install -g http-server

# 启动服务器
http-server
```

## 6. 常用开发环境配置

### 6.1. Java 开发环境完整配置

```bash
# 安装 Java 多版本
brew install openjdk@11 openjdk@17 openjdk@21

# 安装构建工具
brew install maven gradle

# 安装应用服务器
brew install tomcat

# 安装数据库
brew install mysql postgresql redis

# 安装开发工具
brew install --cask intellij-idea-ce visual-studio-code
```

### 6.2. 前端开发环境完整配置

```bash
# 安装 Node.js 和版本管理工具
brew install node nvm

# 安装包管理器
brew install yarn pnpm

# 安装开发工具
brew install --cask visual-studio-code docker

# 安装常用工具
npm install -g create-react-app @vue/cli @angular/cli
```

## 7. Homebrew Cask - 图形界面应用管理

Homebrew Cask 是 Homebrew 的扩展，用于安装图形界面应用。

### 7.1. 常用命令

```bash
# 搜索应用
brew search --cask <app-name>

# 安装应用
brew install --cask <app-name>

# 卸载应用
brew uninstall --cask <app-name>

# 列出已安装的图形应用
brew list --cask
```

### 7.2. Java 程序员常用图形应用

```bash
# 安装 JDK 管理工具
brew install --cask adoptopenjdk

# 安装数据库管理工具
brew install --cask dbeaver-community

# 安装 API 测试工具
brew install --cask postman

# 安装代码编辑器
brew install --cask intellij-idea-ce visual-studio-code

# 安装浏览器
brew install --cask google-chrome firefox
```

### 7.3. 前端程序员常用图形应用

```bash
# 安装代码编辑器
brew install --cask visual-studio-code sublime-text

# 安装浏览器
brew install --cask google-chrome firefox

# 安装设计工具
brew install --cask figma

# 安装 API 测试工具
brew install --cask postman

# 安装版本控制工具
brew install --cask gitkraken

# 安装数据库管理工具
brew install --cask robo-3t
```

## 8. 常见问题和解决方案

### 8.1. Homebrew 更新问题

```bash
# 更新 Homebrew
brew update

# 升级所有过时的包
brew upgrade

# 清理旧版本
brew cleanup
```

### 8.2. 路径问题

如果遇到命令找不到的问题，可能需要添加 Homebrew 的路径到环境变量：

```bash
# 添加到 ~/.zshrc 或 ~/.bash_profile
export PATH="/opt/homebrew/bin:$PATH"
```

### 8.3. 权限问题

如果遇到权限问题，可以修复 Homebrew 的权限：

```bash
# 修复权限
sudo chown -R $(whoami) /opt/homebrew/
```

### 8.4. 网络问题

如果下载速度慢，可以配置国内镜像源：

```bash
# 配置 Homebrew Bottles 镜像源
export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.ustc.edu.cn/homebrew-bottles
```

#### 8.4.1. 清华源

https://mirrors.tuna.tsinghua.edu.cn/help/homebrew/

```bash
cat << 'EOF' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git"
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"
export HOMEBREW_API_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles/api"
export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles"
EOF
```

#### 8.4.2. 中科大源

https://mirrors.ustc.edu.cn/help/brew.git.html

```bash
cat << 'EOF' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.ustc.edu.cn/brew.git"
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.ustc.edu.cn/homebrew-core.git"
export HOMEBREW_API_DOMAIN="https://mirrors.ustc.edu.cn/homebrew-bottles/api"
export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.ustc.edu.cn/homebrew-bottles"
EOF
```

#### 8.4.3. 阿里源

https://developer.aliyun.com/mirror/homebrew/

```bash
cat << 'EOF' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.aliyun.com/homebrew/brew.git"
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.aliyun.com/homebrew/homebrew-core.git"
export HOMEBREW_API_DOMAIN="https://mirrors.aliyun.com/homebrew-bottles/api"
export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.aliyun.com/homebrew/homebrew-bottles"
EOF

```


## 9. 总结

Homebrew 是 macOS 上非常强大的包管理工具，对于 Java 和前端开发者来说，可以极大地简化开发环境的搭建和管理。通过本文档，你应该能够：

1. 成功安装和配置 Homebrew
2. 安装和管理 Java 开发环境
3. 安装和管理前端开发环境
4. 使用 Homebrew Cask 管理图形界面应用
5. 解决常见的使用问题

随着你的开发经验增加，你会发现 Homebrew 是一个不可或缺的工具，它能帮助你更高效地管理开发环境。