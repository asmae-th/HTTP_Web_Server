# 🌐 Webserv - HTTP/1.1 Web Server (42 School Project)

<div align=\"center\">

[![C++98](https://img.shields.io/badge/C%2B%2B-98-blue.svg?style=for-the-badge&logo=cplusplus)](https://cplusplus.com/)
[![Linux](https://img.shields.io/badge/Linux-Compatible-green.svg?style=for-the-badge&logo=linux)](https://www.kernel.org/)
[![Poll](https://img.shields.io/badge/Poll%20Multiplexing-orange.svg?style=for-the-badge)](https://man7.org/linux/man-pages/man2/poll.2.html)
[![Nginx](https://img.shields.io/badge/Nginx-Compatible-purple.svg?style=for-the-badge&logo=nginx)](https://nginx.org/)

</div>

<br>

## 📋 Table of Contents
- [📖 Overview](#-overview)
- [✨ Features](#-features)
- [🏗️ Architecture](#-architecture)
- [🔨 Build & Run](#-build--run)
- [⚙️ Configuration](#-configuration)
- [📚 Directives](#-directives)
- [🌐 HTTP Features](#-http-features)
- [🧪 Testing](#-testing)
- [📁 Structure](#-structure)
- [🧠 Concepts](#-concepts)

## 📖 Overview
**Webserv** is a **high-performance HTTP/1.1 web server** in **C++98**, **nginx-config compatible**.

**Core Capabilities**:
- Multiple virtual hosts
- `poll()` event multiplexing
- CGI (PHP/Python)
- File uploads/downloads
- Autoindex, redirects, errors

<div align=\"center\">
<img src=\"https://user-images.githubusercontent.com/31884339/212591825-bb937e69-3a9a-4182-91c9-6f6e68b54b3b.gif\" alt=\"server\" width=\"400\"/>
</div>

## ✨ Features

| 🏠 Multi-server | Multiple `host:port` |
|---|---|
| ⚙️ Nginx config | Full lexer/parser |
| ⚡ Non-blocking | `poll()` I/O loop |
| 📡 HTTP/1.1 | Chunked/Content-Length |
| 🛣️ Smart routing | Host/URI matching |
| 📄 Static files | Root/index/autoindex |
| 🚀 CGI | `.php`/`.py` |
| 📤 Uploads | POST multipart |
| 🔄 Redirects | 301/302 |
| 🛡️ Errors | Custom pages |

## 🏗️ Architecture

```mermaid
graph LR
    CFG[Config.conf] --> PARSE[config.cpp Parser]
    PARSE --> SERVERS[vector<server>]
    SERVERS --> ROUTE[Router]
    ROUTE --> POLL[Serverm::poll()]
    POLL --> ACCEPT[accept()]
    ACCEPT --> REQ[HttpRequest]
    REQ --> HANDLE[Response]
    HANDLE --> SEND[send()]
```

## 🔨 Build & Run

```bash
make          # g++ -Wall -Wextra -Werror -std=c++98
./webserv conf/file.conf
```

**Output**:
```
✅ Server listening on port 8080
✅ Server listening on port 3030
```

**Stop**: `Ctrl+C`

## ⚙️ Configuration

**Nginx syntax** (`conf/file.conf`):

```nginx
server {
    listen 0.0.0.0:8080;
    
    location / {
        root www;
        autoindex on;
        cgi .php file.php;
        upload_enable on;
    }
}
```

## 📚 Directives

### Server
| listen | `0.0.0.0:8080` |
|--------|----------------|
| root | `www` |
| index | `index.html` |
| error_page | `404 error.html` |
| max_body_size | `1M` |

### Location
| methods | `GET POST DELETE` |
|---------|-------------------|
| cgi | `.php file.php` |
| upload_path | `uploads/` |
| redirect | `301 /new` |

## 🌐 HTTP Features

| GET | Static/CGI/Autoindex |
|-----|----------------------|
| POST | Upload/CGI |
| DELETE | File delete |

**Body**: Chunked or Content-Length  
**Cookies**: `session_id=` parsed

## 🧪 Testing

```bash
./webserv conf/file.conf &    # Background

curl localhost:8080/          # index.html
curl localhost:8080/Test/     # Directory list
curl -X POST -F file=@test.txt localhost:8080/upload.html
curl -X DELETE localhost:8080/Test/file.txt
```

**Browser**: `http://localhost:8080`

## 📁 Structure
```
.
├── main.cpp       # Entry
├── Makefile       # Build
├── conf/          # Configs
├── includes/      # Headers
├── srcs/          # Logic
├── multi/         # poll loop
├── www/           # Demo files
└── README.md      # 📖
```

## 🧠 Concepts

### 🔍 **Config Parser**
```
Lines → Tokens (# skipped) → server{listen...location{...}}
```

**Custom lexer**: `{ ; }` + directives until `;`

### ⚡ **Poll Loop**
```cpp
poll(fds, -1)  // Infinite wait
if (POLLIN) {
    accept() or recv()
}
if (POLLOUT) send()
```

### 📨 **Request Flow**
```
recv() → headers → body → route → generate → send()
```

### 🛣️ **Routing**
Host header → server map  
URI prefix → location match

### 🚀 **CGI**
```cpp
execve(script, env[QUERY_STRING, CONTENT_LENGTH])
stdout → response body
```

## 🚧 Limits
- IPv4 only
- Single-thread
- No HTTPS

## 👥 Credits
**42 School** students project 🎓

<div align=\"center\">
Made with ❤️ for sockets & servers
</div>

