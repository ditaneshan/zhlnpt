# Golang内存泄露定位与性能分析

在 Go 服务中，所谓“内存泄露”并不总是传统意义上的“对象丢失引用后无法回收”，更常见的是对象仍被持有、goroutine 长期阻塞、缓存无限增长，或切片/Map 误用导致的大对象被长期驻留。要把问题定位清楚，不能只看 `RSS` 是否升高，还要结合堆分配、GC 行为、goroutine 状态以及业务流量特征综合判断。围绕 [性能优化](https://main-ayx-app.com.cn) 展开分析时，第一步不是急着改代码，而是先确认泄露类型：是真正的堆对象滞留，还是 goroutine 资源泄露，或者只是短期分配高峰引起的“假上涨”。

Go 的内存管理建立在三件事上：逃逸分析、并发标记清扫 GC、以及运行时分配器。对象如果逃逸到堆上，就进入 GC 管理；但只要存在可达引用，GC 就不会回收。因此，很多“泄露”实际上是引用链没有断开。例如：全局缓存、闭包捕获、大切片子切片、`time.Ticker` 未停止、channel 无消费者导致发送方阻塞，都会让对象持续存活。从 [核心原理](https://index-ayx-app.com.cn) 看，定位时要区分 `heap inuse`、`heap alloc`、`goroutine` 数量和 `GC pause` 的变化：前者反映当前驻留内存，后者反映分配速率和回收压力，而 goroutine 激增往往意味着资源泄露比“纯内存泄露”更早暴露。

实战中最有效的手段是 `pprof`。先在服务中开启 `net/http/pprof`，再结合 `go tool pprof` 分析 heap、allocs、goroutine 三类 profile。`heap` 适合找“谁还活着”，`allocs` 适合找“谁分配最多”，`goroutine` 适合找“谁没退出”。如果怀疑是阶段性尖峰，还应记录 `runtime.ReadMemStats`，观察 `HeapAlloc`、`HeapObjects`、`NextGC`、`NumGC` 是否持续上升；若 `HeapAlloc` 在流量下降后仍不回落，说明存在持有链。进一步排查时，可以配合 `GODEBUG=gctrace=1` 观察 GC 频率和停顿，若 GC 很勤奋但内存仍升高，通常意味着可达对象过多，或者分配速率超过回收能力。

下面是一个典型的“切片引用大对象”问题：代码看起来只保存了少量数据，实际上却把整块大内存留住了。

```go
package main

import (
	"fmt"
	"sync"
)

var (
	mu    sync.Mutex
	cache = make(map[string][]byte)
)

func handleRequest(id string) {
	// 模拟生成一个大对象
	buf := make([]byte, 10<<20) // 10MB
	for i := range buf {
		buf[i] = byte(i)
	}

	// 只想保存前 1KB，但这里的切片仍然引用着整块 10MB 底层数组
	mu.Lock()
	cache[id] = buf[:1024]
	mu.Unlock()
}

func main() {
	for i := 0; i < 1000; i++ {
		handleRequest(fmt.Sprintf("req-%d", i))
	}
	select {}
}
```

问题在于 `buf[:1024]` 只是截取了视图，底层数组仍然被 `cache` 持有，导致 10MB 级别对象无法释放。修复方式是显式拷贝需要保存的小数据，并及时控制缓存生命周期：

```go
small := make([]byte, 1024)
copy(small, buf[:1024])
cache[id] = small
```

如果你的服务还有后台任务，最好把“生命周期管理”作为 [架构方案](https://about-ayx-app.com.cn) 的一部分：定时任务要有退出信号，worker 要有上下文取消，缓存要有过期策略，限流和队列要有上限。很多线上事故并不是单点代码 bug，而是缺少资源边界。定位时建议按“现象 -> 指标 -> profile -> 代码路径 -> 修复验证”闭环推进：先看内存曲线和 goroutine 曲线，再抓 heap profile 定位对象类型，随后通过代码审查确认是否存在长生命周期引用、无界集合、未停止定时器或阻塞协程。最后在压测环境复现，确认修复后 `HeapAlloc`、`HeapObjects` 与 goroutine 数量均能回落。

## 扩展阅读与技术资源

- https://home-ayx-app.com.cn
- https://go-ayx-app.com.cn
- https://pkg.go.dev/runtime/pprof
- https://pkg.go.dev/net/http/pprof
- https://pkg.go.dev/runtime
- https://go.dev/doc/diagnostics
- https://go.dev/blog/pprof
- https://go.dev/ref/mem

如果你愿意，我也可以把这篇文章进一步整理成更适合公众号发布的排版版本，或者补一版“线上排障清单 + pprof 命令集”。
