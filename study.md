# Muduo 学习路标

## 阶段 1：基础层（必须先学）

**`muduo/base/` — 通用工具库**

这是所有上层代码的基石，不依赖任何网络库。

| 优先级 | 文件 | 说明 |
|-------|------|-|
| 1 | `noncopyable.h`, `Types.h` | 类型定义、对象基础类 |
| 1 | `Atomic.h` | 原子操作（`AtomicInt32/64`） |
| 1 | `Timestamp.h`, `Date.h` | 时间戳、日期工具 |
| 1 | `StringPiece.h` | 字符串视图 |
| 1 | `Exception.h` | 异常基类 |
| 2 | `Thread.h/cc` | 线程封装（核心） |
| 2 | `Mutex.h`, `Condition.h` | 互斥锁/条件变量 |
| 2 | `ThreadPool.h/cc` | 线程池 |
| 2 | `CountDownLatch.h` | 线程同步工具 |
| 2 | `BlockingQueue.h` | 阻塞队列 |
| 2 | `Singleton.h` | 线程安全单例（`pthread_once`） |
| 3 | `Logging.h/cc`, `LogStream.h/cc` | 高性能异步日志 |
| 3 | `LogFile.h`, `FileUtil.h` | 文件工具 |
| 3 | `WeakCallback.h`, `Function.h` | 回调相关 |

**关键概念**：原子操作、线程安全、RAII、单例模式

---

## 阶段 2：网络层核心（Reactor 模式）

**`muduo/net/` — 网络库**

按依赖顺序学：

| 优先级 | 文件 | 对应概念 |
|-------|------|----------|
| 1 | `Callbacks.h` | 回调类型定义 |
| 1 | `Channel.h/cc` | I/O 通道（fd + 事件回调） |
| 1 | `EventBase.h` | 非循环库（`EventLoop` 的基类） |
| 1 | `EventLoop.h/cc` | Reactor 核心（事件循环） |
| 2 | `Poller.h/cc` | 多路复用接口 |
| 2 | `EPollPoller.h/cc` | epoll 实现 |
| 2 | `TimerQueue.h/cc`, `Timer.h/cc` | 定时器（timerfd） |
| 3 | `Buffer.h/cc` | 缓冲区（Netty 式三段管理） |
| 3 | `Socket.h/cc`, `SocketsOps.h/cc` | 套接字封装 |
| 3 | `InetAddress.h/cc` | IP 地址/端口封装 |
| 3 | `Acceptor.h/cc` | 接受连接 |
| 3 | `Connector.h/cc` | 发起连接 |
| 4 | `TcpConnection.h/cc` | TCP 连接对象 |
| 4 | `TcpServer.h/cc` | TCP 服务器 |
| 4 | `TcpClient.h/cc` | TCP 客户端 |
| 4 | `EventLoopThread.h/cc`, `EventLoopThreadPool.h/cc` | EventLoop 线程池 |

**关键概念**：Reactor 模式、epoll edge/level trigger、事件循环、连接生命周期、缓冲管理

---

## 阶段 3：扩展功能模块

| 模块 | 文件 | 说明 |
|------|------|------|
| HTTP | `http/HttpServer.h/cc` | HTTP 服务器 |
| RPC | `protorpc/`, `protobuf/` | Protobuf RPC 框架 |
| 运行时检查 | `inspect/` | 性能监控 |
| 压缩 | `ZlibStream.h` | zlib 流压缩 |

---

## 阶段 4：示例程序（按难度递增）

| 难度 | 示例 | 学到的东西 |
|------|------|-----------|
| 入门 | `simple/daytime/echo` | 最基础的 TcpServer/TcpClient 用法 |
| 入门 | `simple/chargen` | 推送/长连接 |
| 进阶 | `pingpong` | 延迟/吞吐量 benchmark |
| 进阶 | `multiplexer` | 多路传输 |
| 进阶 | `filetransfer` | 断点续传、压力测试 |
| 进阶 | `idleconnection` | 空闲连接检测清理 |
| 进阶 | `maxconnection` | 连接池/最大连接数控制 |
| 进阶 | `hub` | Pub/Sub 消息中枢 |
| 高级 | `memcached` | 应用层协议实现 |
| 高级 | `shorturl` | 短链接服务 |
| 高级 | `sudoku/` | 复杂服务器架构对比 |
| 高级 | `wordcount` | 分布式计算 |
| 高级 | `protobuf/` | Protobuf RPC |
| 高级 | `fastcgi` | FastCGI 集成 |
| 高级 | `socks4a` | 代理服务器 |

---

## 阶段 5：贡献层（第三方集成）

| 模块 | 文件 | 说明 |
|------|------|------|
| Redis | `contrib/hiredis/` | Redis 客户端适配 |
| Thrift | `contrib/thrift/` | Apache Thrift RPC 集成 |

---

## 学习路径图

```
muduo/base (通用工具)
     |
     v
muduo/net 核心 (EventLoop + Channel + Poller)
     |
     v
muduo/net 扩展 (TcpServer, TcpClient, Buffer)
     |
     v
muduo/net 高级 (HTTP, RPC)
     |
     v
examples (实践) --> contrib (第三方集成)
```

---

## 总学习建议

1. 先通读 `muduo/base` 理解工具层（约 1-2 天）
2. 重点吃透 `EventLoop` + `Channel` + `Poller` 的交互（约 3-5 天）
3. 然后看 `TcpServer/TcpClient` 如何使用这些基础组件（约 2-3 天）
4. 从 `examples/simple` 开始写第一个例子，逐步升级难度
