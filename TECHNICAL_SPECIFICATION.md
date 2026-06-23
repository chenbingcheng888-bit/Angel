# 微信接龙自动参与机器人 - 技术文档

## 1. 项目概述

### 1.1 项目名称
微信接龙自动参与机器人（WeChat Jielong Auto Bot）

### 1.2 目的
在 Windows 电脑端微信自动检测群内接龙消息，并每天自动参与一次接龙，无需人工干预。

### 1.3 核心功能
- ✅ 后台监听指定微信群
- ✅ 自动检测接龙格式消息
- ✅ 每天限制参与一次
- ✅ 自动生成参与内容并发送
- ✅ 参与记录持久化存储

---

## 2. 系统架构

### 2.1 架构图
```
┌─────────────────────────────────────┐
│   Windows 微信 PC 客户端             │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│     wxauto 库                        │
│  (微信自动化接口层)                  │
└─────────────────┬───────────────────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   ┌─────────────┐    ┌──────────────┐
   │ 消息监听模块 │    │ 消息发送模块  │
   └─────────────┘    └──────────────┘
        │                   ▲
        │                   │
        └───────┬───────────┘
                ▼
    ┌────────────────────────┐
    │  接龙检测&处理模块      │
    │ - 格式识别             │
    │ - 内容解析             │
    │ - 日期检查             │
    └────────────────────────┘
                │
                ▼
    ┌────────────────────────┐
    │  数据持久化模块         │
    │ - JSON 配置文件        │
    │ - 参与记录             │
    └────────────────────────┘
```

### 2.2 核心模块

| 模块名称 | 职责 | 关键类 |
|--------|------|-------|
| 消息监听 | 定时获取群消息 | `MessageListener` |
| 格式识别 | 判断是否为接龙 | `JielongDetector` |
| 内容解析 | 提取序号并生成回复 | `ContentParser` |
| 日期管理 | 控制每天一次参与 | `DailyManager` |
| 数据存储 | 保存参与记录 | `ConfigManager` |
| 业务协调 | 调度各模块工作 | `DailyJielongBot` |

---

## 3. 技术栈

### 3.1 开发语言
- **Python 3.8+**

### 3.2 主要依赖

| 库名 | 版本 | 用途 |
|-----|------|------|
| `wxauto` | 1.0+ | 微信 PC 客户端自动化 |
| `re` | 内置 | 正则表达式匹配 |
| `json` | 内置 | 配置文件序列化 |
| `datetime` | 内置 | 日期时间管理 |
| `os` | 内置 | 文件系统操作 |
| `time` | 内置 | 延时和定时控制 |

### 3.3 环境要求
- Windows 10/11
- 微信 PC 版已安装并登录
- Python 3.8 或以上

---

## 4. 核心数据结构

### 4.1 配置文件格式 (jielong_config.json)

```json
{
  "last_participated_date": "2026-06-23",
  "participated_time": "2026-06-23T10:30:45.123456",
  "group_name": "你的群名",
  "my_name": "你的昵称",
  "version": "1.0",
  "statistics": {
    "total_participated": 5,
    "consecutive_days": 2
  }
}
```

### 4.2 接龙消息格式

**标准格式：**
```
#接龙
粽香渐远，书香又近。该读书了。
请接龙——

1. 小明
2. 小红
3. 小王
```

**检测条件：**
- 包含关键字：接龙、报名、签到、点菜、投票、打卡
- 包含数字标记：`\d+\.` (如 `1.`, `2.`, `3.`)

### 4.3 参与内容生成规则

```
算法：
1. 提取现有接龙中的所有序号（1, 2, 3, ...）
2. 获取最大序号：max_num = max(nums)
3. 下一个序号：next_num = max_num + 1
4. 生成内容："{next_num}. {用户名}"
```

---

## 5. API 设计

### 5.1 主类：DailyJielongBot

```python
class DailyJielongBot:
    """微信接龙自动参与机器人"""
    
    def __init__(self, group_name: str, my_name: str, 
                 config_file: str = 'jielong_config.json')
    """初始化机器人"""
    
    def load_config() -> None
    """从配置文件加载历史记录"""
    
    def save_config() -> None
    """保存参与记录到配置文件"""
    
    def check_new_day() -> None
    """检查是否跨越到新的一天"""
    
    def is_jielong(msg: str) -> bool
    """判断消息是否为接龙格式"""
    
    def generate_jielong_content(msg: str) -> str
    """生成接龙参与内容"""
    
    def run(check_interval: int = 5) -> None
    """启动监听循环"""
```

### 5.2 方法详细说明

#### is_jielong(msg: str) -> bool

**功能：** 判断消息是否为接龙格式

**参数：**
- `msg` (str): 待检测的消息内容

**返回值：**
- `bool`: True 表示是接龙消息，False 表示不是

**逻辑：**
```
检测关键字 AND 检测数字标记
```

**示例：**
```python
msg = """
#接龙
粽香渐远，书香又近。该读书了。
请接龙——

1. 小明
2. 小红
"""
result = bot.is_jielong(msg)  # True
```

#### generate_jielong_content(msg: str) -> str

**功能：** 生成接龙参与内容

**参数：**
- `msg` (str): 原始接龙消息

**返回值：**
- `str`: 格式为 "N. 用户名" 的参与内容

**流程：**
```
1. 使用正则表达式提取所有序号
2. 找到最大的序号
3. 拼接为 "{max+1}. {my_name}"
```

**示例：**
```python
msg = "1. 小明\n2. 小红"
content = bot.generate_jielong_content(msg)
# content = "3. 你的昵称"
```

---

## 6. 状态管理

### 6.1 状态转移图

```
┌──────────────┐
│   程序启动     │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ 加载配置文件  │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│  检查是否已参与(今天)  │
└──────┬───────────────┘
       │
   ┌───┴───┐
   │       │
   ▼       ▼
[已参与]  [未参与]
   │       │
   │       ▼
   │   ┌─────────────────┐
   │   │  进入监听循环    │
   │   └────┬────────────┘
   │        │
   │   ┌────┴────────┐
   │   ▼             ▼
   │ [有消息]   [无消息]
   │   │
   │   ▼
   │ [是接龙?]
   │   │
   │   ├─[是]→发送→标记已参与
   │   │
   │   └─[否]→继续
   │
   ▼
[每日重置(00:00)]
```

### 6.2 状态变量

| 变量名 | 类型 | 说明 | 初值 |
|-------|------|------|------|
| `participated_today` | bool | 今天是否已参与 | False |
| `today_date` | date | 当前日期 | 系统日期 |
| `last_msg` | str | 上一条消息 | '' |

---

## 7. 流程设计

### 7.1 主流程（run 方法）

```
START
  │
  ├─ 打印启动日志
  │
  ├─ 切换到目标群聊
  │
  ├─ 进入无限循环
  │  │
  │  ├─ 检查日期是否跨越(check_new_day)
  │  │
  │  ├─ IF 今天已参与 THEN
  │  │    └─ 等待 5 秒，继续循环
  │  │
  │  ├─ ELSE
  │  │    ├─ 获取最后一条消息
  │  │    │
  │  │    ├─ IF 消息不同 AND 是接龙 THEN
  │  │    │    ├─ 生成参与内容
  │  │    │    ├─ 发送消息
  │  │    │    ├─ 标记今天已参与
  │  │    │    ├─ 保存配置
  │  │    │    └─ 打印成功日志
  │  │    │
  │  │    └─ 等待 5 秒
  │  │
  │  └─ [键盘中断时退出循环]
  │
  ├─ 打印停止日志
  │
END
```

### 7.2 消息检测流程

```
获取消息
   │
   ▼
消息是否新的?
   │
   ├─[否]→ 跳过
   │
   └─[是]→ 是否为接龙?
           │
           ├─[否]→ 跳过
           │
           └─[是]→ 今天是否已参与?
                   │
                   ├─[是]→ 跳过
                   │
                   └─[否]→ 生成并发送内容
```

---

## 8. 错误处理

### 8.1 异常类型

| 异常 | 原因 | 处理方式 |
|-----|------|--------|
| `FileNotFoundError` | 配置文件不存在 | 创建新的配置文件 |
| `json.JSONDecodeError` | 配置文件格式错误 | 使用默认配置 |
| `Exception` (wxauto) | 微信通信失败 | 打印错误并继续 |
| `KeyboardInterrupt` | 用户中断 | 优雅退出 |

### 8.2 错误恢复策略

```python
try:
    # 主循环逻辑
except KeyboardInterrupt:
    # 优雅退出
except Exception as e:
    # 打印错误并继续运行
    # 增加等待时间避免频繁出错
    time.sleep(check_interval * 2)
```

---

## 9. 性能指标

### 9.1 资源消耗

| 指标 | 目标值 |
|-----|-------|
| CPU 占用 | < 1% |
| 内存占用 | < 50MB |
| 磁盘写入 | 每次参与时 ~1KB |
| 网络流量 | 取决于消息量 |

### 9.2 响应时间

| 操作 | 时间 |
|-----|------|
| 消息检测延迟 | 5-10 秒 |
| 消息发送延迟 | < 2 秒 |
| 启动时间 | < 3 秒 |

---

## 10. 配置与部署

### 10.1 安装步骤

```bash
# 1. 克隆或下载项目
git clone https://github.com/chenbingcheng888-bit/Angel.git
cd Angel

# 2. 创建虚拟环境（可选但推荐）
python -m venv venv
venv\Scripts\activate

# 3. 安装依赖
pip install -r requirements.txt

# 4. 编辑配置
# 打开 jielong_bot.py，修改 GROUP_NAME 和 MY_NAME
```

### 10.2 配置参数

编辑 `jielong_bot.py` 的主块：

```python
if __name__ == "__main__":
    GROUP_NAME = "你的群名"      # 📌 修改为实际群名
    MY_NAME = "你的昵称"          # 📌 修改为你的微信昵称
    CHECK_INTERVAL = 5            # 检查间隔（秒），推荐 3-10
    
    bot = DailyJielongBot(GROUP_NAME, MY_NAME)
    bot.run(check_interval=CHECK_INTERVAL)
```

### 10.3 Windows 后台运行

**方案 1：使用任务计划程序**

```
1. Win+R 输入 taskschd.msc
2. 右侧 - 创建基本任务
3. 设置触发器为开机时间
4. 操作：启动程序 -> python 脚本路径
5. 勾选"如果任务已在运行，不启动新实例"
```

**方案 2：使用 nohup（PowerShell）**

```powershell
Start-Process -WindowStyle Hidden python -ArgumentList "jielong_bot.py"
```

---

## 11. 测试用例

### 11.1 单元测试

```python
def test_is_jielong():
    """测试接龙识别"""
    msg = "1. 小明\n2. 小红"
    assert bot.is_jielong(msg) == True
    
    msg = "随便聊天"
    assert bot.is_jielong(msg) == False

def test_generate_content():
    """测试内容生成"""
    msg = "1. 小明\n2. 小红"
    content = bot.generate_jielong_content(msg)
    assert content == "3. 你的昵称"
```

### 11.2 集成测试

```python
def test_daily_limit():
    """测试每天一次限制"""
    # 第一次参与
    bot.run_single_cycle()  # 应该参与
    assert bot.participated_today == True
    
    # 第二次参与同一天
    bot.run_single_cycle()  # 应该不参与
    assert bot.participated_today == True
```

---

## 12. 监控与日志

### 12.1 日志输出示例

```
🤖 接龙机器人已启动
📍 监听群：日常交流群
👤 用户名：小王
⏱️  检查间隔：5秒
==================================================

🔍 检测到接龙消息：
   #接龙
粽香渐远，书香又近。该读书了。
请接龙——...

✅ 已发送：4. 小王
💾 已保存参与记录
==================================================

📅 新的一天，可以参与接龙
```

### 12.2 日志级别

| 级别 | 符号 | 说明 |
|-----|------|------|
| INFO | 🤖 ✅ 📍 | 正常信息 |
| WARNING | ⚠️ | 警告 |
| ERROR | ❌ | 错误 |
| DEBUG | 🔍 | 调试 |

---

## 13. 安全考虑

### 13.1 账号安全

⚠️ **风险提示：**
- 微信官方可能将自动化行为识别为异常
- 长期运行可能导致账号被限制或冻结
- 仅用于个人娱乐，不用于商业目的

### 13.2 隐私保护

- ✅ 不记录消息内容
- ✅ 只保存参与日期和用户名
- ✅ 配置文件本地存储

### 13.3 最佳实践

1. **合理延迟**：检查间隔不少于 3 秒
2. **每天一次**：严格执行"每天一次"限制
3. **群规遵守**：确保符合群聊规则
4. **账号多元**：不在同一账号频繁操作

---

## 14. 故障排查

### 14.1 常见问题

| 问题 | 原因 | 解决方案 |
|-----|------|--------|
| "找不到群" | 群名输入错误 | 检查微信中的精确群名 |
| "消息不发送" | 微信窗口不在前台 | 确保微信窗口可见 |
| "程序卡住" | wxauto 通信失败 | 重启微信和脚本 |
| "每天参与多次" | 配置文件损坏 | 删除 config 文件重新启动 |

### 14.2 调试模式

添加调试输出：

```python
DEBUG = True

if DEBUG:
    print(f"[DEBUG] 消息内容: {msg}")
    print(f"[DEBUG] 是否为接龙: {is_jielong(msg)}")
    print(f"[DEBUG] 已参与状态: {participated_today}")
```

---

## 15. 版本规划

### 15.1 v1.0（当前版本）
- ✅ 基础接龙检测和参与
- ✅ 每天一次限制
- ✅ 配置文件管理

### 15.2 v1.1（计划中）
- ⏳ 支持多群监听
- ⏳ 自定义参与规则
- ⏳ 图形化配置界面

### 15.3 v2.0（规划中）
- ⏳ Web 管理后台
- ⏳ 数据库存储
- ⏳ 统计分析功能
- ⏳ 支持 Mac/Linux

---

## 16. 开发指南

### 16.1 扩展功能

**示例：添加自定义参与内容生成器**

```python
class CustomContentParser:
    """自定义内容生成器"""
    
    def generate(self, original_msg, my_name):
        """可根据接龙类型返回不同内容"""
        if "点菜" in original_msg:
            return f"- {my_name}: 宫保鸡丁"
        else:
            # 默认逻辑
            return f"{next_num}. {my_name}"
```

### 16.2 添加新的检测规则

```python
def is_jielong_advanced(msg):
    """增强的检测规则"""
    # 原有规则
    basic_check = is_jielong(msg)
    
    # 新增规则：避免回复消息
    is_reply = msg.startswith("引用")
    
    return basic_check and not is_reply
```

---

## 17. 参考资源

### 17.1 依赖库文档
- [wxauto GitHub](https://github.com/unode/wxauto)
- [Python re 模块](https://docs.python.org/3/library/re.html)
- [Python json 模块](https://docs.python.org/3/library/json.html)

### 17.2 相关工具
- PyCharm：Python IDE
- Visual Studio Code：轻量级编辑器
- Git：版本控制

---

## 18. 许可证与免责声明

### 18.1 许可证
MIT License

### 18.2 免责声明
本项目仅供学习和研究使用。使用本项目可能违反微信服务条款。使用者需自行承担一切后果和法律责任。

---

## 附录 A：完整代码骨架

```python
"""
微信接龙自动参与机器人
Author: 开发者
Version: 1.0
"""

from wxauto import WeChat
import time
import re
from datetime import datetime
import json
import os

class DailyJielongBot:
    """主要机器人类"""
    pass

if __name__ == "__main__":
    GROUP_NAME = "你的群名"
    MY_NAME = "你的昵称"
    
    bot = DailyJielongBot(GROUP_NAME, MY_NAME)
    bot.run()
```

---

**文档版本**: v1.0  
**最后更新**: 2026-06-23  
**维护者**: 开发团队