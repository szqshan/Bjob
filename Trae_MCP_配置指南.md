# 🎯 "这个B班值不值得上" - Trae MCP配置指南

## 📋 配置概述

这个指南教你如何在Trae AI IDE中配置"这个B班值不值得上"工作性价比计算器的MCP工具。

## 🚀 快速配置

### 方法一：使用PyPI包（推荐）

1. **安装包**
   ```bash
   pip install b-class-worth-calculator
   ```

2. **配置MCP服务器**
   
   在你的Trae配置文件中添加以下JSON配置：

   ```json
   {
     "mcpServers": {
       "Bjob": {
         "command": "uvx",
         "args": ["Bjob"],
       }
     }
   }
   ```

### 方法二：使用本地文件

如果你想使用本地开发版本：

```json
{
  "mcpServers": {
    "work-worth-calculator": {
      "command": "python",
      "args": ["d:\\MCP\\work_caculater\\MCP_PYPI_template.py"],
      "env": {
        "PYTHONPATH": "d:\\MCP\\work_caculater"
      }
    }
  }
}
```

## 📁 配置文件位置

### Windows
- 用户配置：`%APPDATA%\Trae\mcp_config.json`
- 项目配置：项目根目录下的 `mcp_config.json`

### macOS
- 用户配置：`~/Library/Application Support/Trae/mcp_config.json`
- 项目配置：项目根目录下的 `mcp_config.json`

### Linux
- 用户配置：`~/.config/Trae/mcp_config.json`
- 项目配置：项目根目录下的 `mcp_config.json`

## 🛠️ 完整配置示例

```json
{
  "mcpServers": {
    "work-worth-calculator": {
      "command": "b-class-worth-calculator",
      "args": [],
      "env": {},
      "description": "工作性价比计算器 - 帮你分析这个B班值不值得上",
      "timeout": 30000
    },
    "other-mcp-server": {
      "command": "other-command",
      "args": [],
      "env": {}
    }
  }
}
```

## 🎯 可用工具

配置成功后，你将获得以下MCP工具：

### 1. `calculate_job_worth` - 工作性价比计算
```
参数：
- annual_salary: 年薪总包（元）
- country: 工作国家/地区（默认：中国）
- work_days_per_week: 每周工作天数（默认：5）
- wfh_days_per_week: 每周居家办公天数（默认：0）
- annual_leave_days: 年假天数（默认：5）
- legal_holidays: 法定假日天数（默认：11）
- paid_sick_leave: 带薪病假天数（默认：0）
- daily_work_hours: 每日总工时（小时，默认：8）
- commute_hours: 每日通勤时间（小时，默认：1）
- rest_hours: 每日休息摸鱼时间（小时，默认：1）
- education: 学历水平（默认：本科）
- experience: 工作经验（默认：3-5年）
- city_level: 城市等级（默认：二线城市）
- work_environment: 工作环境（默认：一般）
```

### 2. `compare_jobs` - 工作对比
```
参数：
- job1_data: 第一份工作的JSON数据
- job2_data: 第二份工作的JSON数据
```

### 3. `get_calculation_template` - 获取计算模板
```
无参数，返回JSON格式的参数模板
```

### 4. `get_ppp_factors` - 获取PPP转换因子
```
无参数，返回支持的国家和地区列表
```

## 🔧 故障排除

### 问题1：命令未找到
```
Error: 'b-class-worth-calculator' is not recognized
```

**解决方案：**
1. 确保已安装包：`pip install b-class-worth-calculator`
2. 检查Python环境是否正确
3. 重启Trae AI

### 问题2：权限错误
```
Permission denied
```

**解决方案：**
1. 以管理员身份运行Trae
2. 检查文件路径权限
3. 使用绝对路径

### 问题3：模块导入错误
```
ModuleNotFoundError
```

**解决方案：**
1. 检查PYTHONPATH环境变量
2. 确保所有依赖已安装：`pip install -r requirements.txt`
3. 使用虚拟环境

## 📊 使用示例

### 在Trae中调用工具

1. **计算单个工作性价比**
   ```
   @work-worth-calculator calculate_job_worth
   年薪：350000
   国家：中国
   每周工作天数：5
   居家办公天数：2
   年假：12天
   工作环境：优秀
   ```

2. **对比两份工作**
   ```
   @work-worth-calculator compare_jobs
   工作1：{"annual_salary": 350000, "wfh_days_per_week": 2, ...}
   工作2：{"annual_salary": 280000, "wfh_days_per_week": 4, ...}
   ```

## 🎉 验证配置

配置完成后，你可以通过以下方式验证：

1. **检查MCP服务器状态**
   - 在Trae中查看MCP服务器列表
   - 确认"work-worth-calculator"显示为活跃状态

2. **测试工具调用**
   - 尝试调用`get_calculation_template`工具
   - 应该返回参数模板信息

3. **运行完整计算**
   - 使用`calculate_job_worth`进行一次完整计算
   - 检查返回结果是否包含性价比分数

## 📞 技术支持

如果遇到问题：

1. **检查日志**
   - Trae控制台输出
   - MCP服务器日志

2. **常见解决方案**
   - 重启Trae AI
   - 重新安装包
   - 检查网络连接

3. **联系支持**
   - GitHub Issues
   - 技术文档

---

🎯 **恭喜！你现在可以在Trae中使用"这个B班值不值得上"工具了！**

让数据指导你的职业选择，告别盲目跳槽！ 🚀