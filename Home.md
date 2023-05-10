
### 核心模块

```sh
## 核心
 src/ltask.c \    # *** 主文件(含lua接口)
 src/service.c \  # *** 服务
 src/message.c \  # *** 消息

 service/service.lua # lua封装（协程的核心）1000行代码

## 其它
 src/queue.c \    # 队列
 src/sysinfo.c \  # 系统信息  用于获取cpu核心数
 src/config.c \   # 配置
 src/lua-seri.c \ # 序列化
 src/systime.c \  # 系统时间
 src/timer.c \    # 定时器
 src/sysapi.c \   # 系统API
 src/logqueue.c \ # 日志队列
 src/debuglog.c   # 调试日志
 ```

### 主要结构

ltask的服务有两种，一种是普通服务，一种是独占服务。独占服务最多只能有32(常量`MAX_EXCLUSIVE`)个，所以独占服务的id始终是小于32的。独占服务只能在bootstrap时创建，并绑定到线程中。
ltask默认会启动一个名为`root`的独占服务，id为1。

问题1：如果线程被独占了，该线程还能服务别的服务吗？

#### 启动ltask

```lua
local boot = require "ltask.bootstrap"

local function toclose(f)
	return setmetatable({}, {__close=f})
end
-- ...
boot.init(config)
local _ <close> = toclose(boot.deinit)
boot.init_timer()
boot.init_socket()
```

boot.init会调用c函数ltask_init，进行数据的初始化，会创建`struct ltask`结构体，并挂在userdata上。

主要结构如下：
```c
struct ltask {
	const struct ltask_config *config;   // 核心数量和队列数量配置
	struct worker_thread *workers;       // 工作线程
	struct exclusive_thread exclusives[MAX_EXCLUSIVE];  // 独占线程
	struct service_pool *services;  // 服务池
	struct queue *schedule;         // 调度器队列，长度与服务池一致
	struct timer *timer;            // 定时器
	atomic_int schedule_owner;
	atomic_int active_worker;
	atomic_int thread_count;
	FILE *logfile;
};
```

#### 启动线程

#### 启动独占服务

跟启动普通服务一样，都需要调用`boot.new_service`来创建一个服务。不一样的是，还需要额外调用`boot.new_thread`与工作线程绑定。

启动root服务稍微不一样，需要固定服务id。
```lua
	local sid = boot.new_service(label, config.init_service, id)
	boot.new_thread(sid)  -- 绑定独占线程，绑定线程id

    -- 启动root
    boot.new_service('root', config.init_service, 1)
    boot.init_root(1)
```

#### 新增服务

```c
struct service {
	lua_State *L;
	lua_State *rL;
	struct queue *msg;
	struct message *out;
	struct message *bounce;
	int status;
	int receipt;
	int thread_id;   // 绑定工作线程
	service_id id;
	char label[32];
	struct memory_stat stat;
};

struct service_pool {  // 服务池
	int mask;
	int queue_length;
	unsigned int id;
	struct service **s;
};

struct worker_thread {  // 工作线程
	struct ltask *task;  // 持有ltask指针
	int worker_id;  // 工作线程id，从0开始
	service_id running;
	atomic_int service_ready;
	atomic_int service_done;
	int term_signal;
	int sleeping;
	int wakeup;
	struct cond trigger;  // ??? 并发的重点
};

// 独占线程
struct exclusive_thread {
	struct ltask *task;
	struct queue *sending;   // 
	int thread_id;
	int term_signal;
	service_id service;    // 关联服务
	struct sockevent event;
};
```


```lua
-- main.lua

init_config()
boot.init(config)
local _ <close> = toclose(boot.deinit)  -- 设置回收回调函数
boot.init_timer()
boot.init_socket()

-- 初始化独占
local id = 0
for i, t in ipairs(config.exclusive) do
	local label = type(t) == "table" and t[1] or t
	id = i + 1
	exclusive_thread(label, id)
end
```



```c
static int
ltask_newservice(lua_State *L) {
	struct ltask *task = (struct ltask *)get_ptr(L, "LTASK_GLOBAL");
	const char *label = luaL_checkstring(L, 1);
	const char *filename_source = luaL_checkstring(L, 2);
	unsigned int sid = luaL_optinteger(L, 3, 0);

	service_id id = service_new(task->services, sid);
	newservice(L, task, id, label, filename_source, NULL);
	lua_pushinteger(L, id.id);
	return 1;
}
```


```c
// ltask.c:653
	if (ecount+1 < MAX_EXCLUSIVE) {
		e[1].task = NULL;            // ????
	}
```



### 插入消息
```c
	struct ltask *task = (struct ltask *)get_ptr(L, "LTASK_GLOBAL");
	struct message * m = message_new(&msg);
	if (service_push_message(task->services, msg.to, m)) {
		message_delete(m);
		return luaL_error(L, "push message failed");
	}
	check_message_to(task, msg.to);
```

### API

- `ltask` c api
    - `pack` 序列化打包
    - `unpack` 序列化解包
    - `remove` 删除序列化的包
    - `unpack_remove` 解包并删除
    - `send_message` 发送消息
    - `send_message_direct` todo 发送消息
    - `recv_message` 从调度器拿一条消息
    - `touch_service`
    - `message_receipt`
    - `self` 查询自己地址
    - `timer_add`
    - `now` 当前时间戳，第一个返回值单位是秒，第二个是厘秒
    - `walltime`
    - `pushlog`
    - `poplog`
    - `mem_limit`
    - `mem_count`
    - `label` 返回label
    - `counter` 
- `ltask` service.lua 二次封装的接口
    - `ltask.log(...)`
    - `ltask.post_message(to, ...)`
    - `ltask.error(addr, session, errobj)`
    - `ltask.suspend(session, co)`
    - `ltask.call(address, ...)` 向别的服务请求
    - `ltask.send(address, ...)` 向别的服务发送消息
    - `ltask.send_direct(address, ...)`
    - `ltask.syscall(address, ...)`
    - `ltask.sleep(ti)` 单位是厘秒
    - `ltask.timeout(ti, func)` 定时执行，单位也是厘秒
    - `ltask.wait(token)`
    - `ltask.multi_wait(token)`
    - `ltask.wakeup(token, ...)`
    - `ltask.multi_wakeup(token, ...)`
    - `ltask.interrupt(token, errobj)`
    - `ltask.multi_interrupt(token, errobj)`
    - `ltask.fork(func, ...)`
    - `ltask.current_session()`
    - `ltask.no_response()`
    - `ltask.spawn(name, ...)` 启动一个服务
    - `ltask.kill(addr)`
    - `ltask.register(name)`
    - `ltask.queryservice(name)` 查询一个服务的地址
    - `ltask.uniqueservice(name, ...)`
    - `ltask.request(obj)`
    - `ltask.parallel(task)`
    - `ltask.quit()`
    - `ltask.dispatch(handler)`
    - `ltask.signal_handler(f)	-- root only`
    - `ltask.post_message(address, session, type, msg, sz)`
    - `ltask.error(address, session, errobj)`
    - `ltask.schedule_message()` 从调度器拿一条消息

问题2：counter采用闭包实现，为什么？

ltask除去c函数api以外，在`service/service.lua` 中封装了许多接口。