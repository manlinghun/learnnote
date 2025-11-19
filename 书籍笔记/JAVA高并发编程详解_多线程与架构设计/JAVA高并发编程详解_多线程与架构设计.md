# Java高并发编程详解：多线程与架构设计

## 1. 多线程基础

总体说明：
- 多线程用于利用多核 CPU、改善响应性与并发吞吐量。Java 的线程模型在 JVM 层映射到操作系统线程（取决于 JVM 实现）。
- 并发（concurrency）与并行（parallelism）区别：并发强调多个任务交替进行，
/// 并行强调同时在多个处理器核心上执行。
- 常见误区：多线程不是提高性能的万能钥匙——需根据任务类型（CPU 密集/IO 密集）选择合适的并发策略（线程池、异步IO、反应式编程等）。

### 1.1. 快速认识线程


#### 1.1.1. 线程介绍
- 线程（Thread）是进程内的执行单元，拥有自己的程序计数器（PC）、栈与局部变量，但共享进程的堆与方法区。
- Java 提供 java.lang.Thread 表示线程；也常通过 Executor 框架管理线程池。
- 现代 JVM：每个 Java 线程通常对应一个操作系统线程（native thread）。Project Loom 引入虚拟线程以降低每个任务的线程开销（可选学习项）。

关键点：
- 线程上下文切换成本较高（尤其是内核线程），频繁创建/销毁线程应避免，优先使用线程池。
- 线程安全要考虑共享可变状态的同步或无锁设计（volatile、synchronized、Lock、并发容器、原子变量等）。

#### 1.1.2. 快速创建并启动一个线程
示例（多种常见方式）：

- 继承 Thread：
```java
// 例：继承 Thread
class MyThread extends Thread {
    public void run() {
        System.out.println("运行在自定义线程中");
    }
}
new MyThread().start();
```

- 实现 Runnable（推荐用于解耦任务与执行者）：
```java
// 例：实现 Runnable（Java 8+ 可用 lambda）
Runnable r = () -> System.out.println("Runnable running");
new Thread(r).start();
```

- 使用 Callable + ExecutorService（获得返回值与异常）：
```java
// 例：ExecutorService + Callable
ExecutorService es = Executors.newFixedThreadPool(4);
Future<Integer> f = es.submit(() -> {
    // 计算并返回结果
    return 42;
});
int result = f.get(); // 阻塞直到可用
es.shutdown();
```

- 使用线程池（推荐生产环境）：
```java
// 例：自定义线程池（简化）
ExecutorService pool = new ThreadPoolExecutor(
    4, 20, 60L, TimeUnit.SECONDS,
    new LinkedBlockingQueue<>(100),
    Executors.defaultThreadFactory(),
    new ThreadPoolExecutor.AbortPolicy()
);
pool.execute(() -> { /* 任务 */ });
```

（可选）虚拟线程（Project Loom）：
```java
// Java 19+ 虚拟线程示例（视 JVM 支持）
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> System.out.println("虚拟线程任务"));
}
```

最佳实践小结：
- 不要直接 new Thread 在高并发环境下反复创建；用线程池并调优核心/最大线程数、队列与拒绝策略。
- 使用 Callable 或 CompletableFuture 在需要结果或异步组合时更灵活。

#### 1.1.3. 线程的生命周期
Java 线程有几个主要状态：
- NEW：线程对象创建但未调用 start()
- RUNNABLE：线程已就绪或正在执行（在不同 JVM 上 RUNNABLE 可能包含可运行与正在运行）
- BLOCKED：等待 monitor 锁（synchronized）
- WAITING：等待另一个线程显式通知（Object.wait()、Thread.join() 等）
- TIMED_WAITING：带超时的等待（sleep、wait(timeout)、join(timeout)）
- TERMINATED：run() 完成或抛出不可捕获异常

常见操作：
- start()：从 NEW 到 RUNNABLE（由 JVM 创建调度）
- interrupt()：设置中断标志，部分阻塞调用可抛 InterruptedException
- join()：等待线程终止
- synchronized/Lock：用于同步资源以避免竞态条件

注意事项：
- 不要通过直接调用 run() 启动新线程——那只是普通方法调用，仍在当前线程内执行。
- 正确处理中断：响应中断并清理资源，避免吞掉中断信号。

#### 1.1.4. 线程的start方法剖析&模版设计模式在Thread中的应用
start() 剖析（高层理解）：
- Thread.start() 由 JVM 实现负责创建操作系统线程/调度上下文，并在新线程中调用线程实例的 run() 方法。
- start() 完成后，run() 在新线程中执行，直到返回或抛出异常导致线程终止。

为什么不要直接调用 run():
- run() 只是普通方法，会在当前线程中同步执行；无法并行。

模板方法模式（Template Method）示例：
- 将线程执行的共通逻辑放在 final run() 中，子类或传入策略只实现可变化部分（before/after/doWork），保证执行流程统一与资源释放正确。

示例：
```java
// 模板方法示例
abstract class TemplateThread extends Thread {
    public final void run() {
        try {
            before();
            doWork();
        } finally {
            after();
        }
    }
    protected void before() { /* 默认实现 */ }
    protected abstract void doWork();
    protected void after() { /* 默认清理 */ }
}
class MyTask extends TemplateThread {
    @Override
    protected void doWork() {
        System.out.println("执行具体任务");
    }
}
new MyTask().start();
```

优点：
- 控制执行顺序、统一异常处理与清理逻辑，不依赖外部调用方细节。

#### 1.1.5. Runnable接口&策略模式在Thread中的应用
Runnable = 策略（Strategy）：
- Runnable 将“要执行的任务”与“执行线程/线程池”解耦。不同的 Runnable 实现代表不同策略，可在运行时切换。
- 在高并发环境下，常将 Runnable/Callable 作为任务单元交由线程池（执行者）运行。

示例（策略模式）：
```java
interface TaskStrategy extends Runnable { /* 可扩展方法 */ }

class LoggingStrategy implements TaskStrategy {
    public void run() {
        System.out.println("带日志的任务执行");
    }
}

class BusinessStrategy implements TaskStrategy {
    public void run() {
        // 具体业务
    }
}

// 在执行器中切换策略
ExecutorService es = Executors.newFixedThreadPool(4);
es.execute(new LoggingStrategy());
es.execute(new BusinessStrategy());
```

补充提示与实践经验：
- 以 Runnable/Callable 封装可重复使用的任务逻辑，通过依赖注入或策略工厂动态选择实现。
- 关注线程上下文（ThreadLocal）、异常处理策略以及任务超时与取消（Future.cancel、中断）。
- 在设计并发架构时优先考虑线程池（固定、可伸缩）和非阻塞数据结构，合理利用异步/反应式框架减少线程阻塞。