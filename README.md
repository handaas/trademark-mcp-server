# 商标注册信息

[该MCP服务提供全面的商标信息查询功能，包括商标搜索、商标概况统计等，帮助用户进行商标查询、情况分析和状态跟踪。](https://www.handaas.com/)


## 主要功能

- 🔍 企业关键词模糊搜索
- 📄 商标信息搜索
- 📊 企业商标概况统计
- 📈 商标统计分析
- 🔎 商标详情查询
- 📑 在申与已注册商标检索
- ⚖️ 企业开庭公告明细查询

## 环境要求

- Python 3.10+
- 依赖包：python-dotenv, requests, mcp

## 本地快速启动

### 1. 克隆项目
```bash
git clone https://github.com/handaas/trademark-mcp-server
cd trademark-mcp-server
```

### 2. 创建虚拟环境&安装依赖

```bash
python -m venv mcp_env && source mcp_env/bin/activate
pip install -r requirements.txt
```

### 3. 环境配置

复制环境变量模板并配置：

```bash
cp .env.example .env
```

编辑 `.env` 文件，配置以下环境变量：

```env
INTEGRATOR_ID=your_integrator_id
SECRET_ID=your_secret_id
SECRET_KEY=your_secret_key
```

### 4. streamable-http启动服务

```bash
python server/mcp_server.py streamable-http
```

服务将在 `http://localhost:8000` 启动。

#### 支持启动方式 stdio 或 sse 或 streamable-http

### 5. Cursor / Cherry Studio MCP配置

```json
{
  "mcpServers": {
    "handaas-mcp-server": {
      "type": "streamableHttp",
      "url": "http://127.0.0.1:8000/mcp"
    }
  }
}
```

## STDIO版安装部署

### 设置Cursor / Cherry Studio MCP配置

```json
{
  "mcpServers": {
    "trademark-mcp-server": {
      "command": "uv",
      "args": ["run", "mcp", "run", "{workdir}/server/mcp_server.py"],
      "env": {
        "PATH": "{workdir}/mcp_env/bin:$PATH",
        "PYTHONPATH": "{workdir}/mcp_env",
        "INTEGRATOR_ID": "your_integrator_id",
        "SECRET_ID": "your_secret_id",
        "SECRET_KEY": "your_secret_key"
      }
    }
  }
}
```

## 使用官方Remote服务

### 1. 直接设置Cursor / Cherry Studio MCP配置

```json
{
  "mcpServers": {
    "trademark-mcp-server":{
      "type": "streamableHttp",
      "url": "https://mcp.handaas.com/trademark/trademark_bigdata?token={token}"  
      }
  }
}
```

### 注意：integrator_id、secret_id、secret_key及token需要登录 https://www.handaas.com/ 进行注册开通平台获取


## 可用工具

本服务共提供 **7 个工具**：

| 序号 | 工具英文名 | 工具中文名 | 核心说明 |
| ---: | --- | --- | --- |
| 1 | `trademark_bigdata_fuzzy_search` | 关键词查询企业 | 按企业名称、人名、品牌、产品、岗位等关键词模糊查询相关企业列表 |
| 2 | `trademark_bigdata_trademark_search` | 商标搜索 | 为用户提供商标信息的搜索功能，用户可以根据商标名称、申请号、申请人名称或代理机构名称等条件进行… |
| 3 | `trademark_bigdata_trademark_profile` | 商标概况 | 统计企业名下商标总量、有效状态分布及国际分类结构 |
| 4 | `trademark_bigdata_trademark_stats` | 商标统计 | 根据输入的企业相关信息（如企业名称、注册号、统一社会信用代码或企业ID）和主体类型，返回该企业的商… |
| 5 | `trademark_bigdata_detail` | 商标详情 | 根据商标 ID 查询单个商标详情 |
| 6 | `trademark_bigdata_register_search` | 商标注册检索 | 按关键词与尼斯国际分类号（1-45）检索在申/已注册商标近似冲突记录 |
| 7 | `trademark_bigdata_court_hearings` | 开庭公告 | 查询企业作为原告或被告涉及的开庭公告案由、法院与开庭时间 |

### 1. trademark_bigdata_fuzzy_search
**功能**: 企业关键词模糊查询

根据提供的企业名称、人名、品牌、产品、岗位等关键词模糊查询相关企业列表。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 查询各类信息包含匹配关键词的企业
- `pageIndex` (可选): 分页开始位置
- `pageSize` (可选): 分页结束位置 - 一页最多获取50条数据

**返回值**:
- `total`: 总数
- 其他企业相关信息

### 2. trademark_bigdata_trademark_search
**功能**: 商标信息搜索

根据商标名称、申请号、申请人名称或代理机构名称等条件进行查询，并通过商标状态进一步过滤结果。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 商标名称/申请号/申请人名称/代理机构名称
- `keywordType` (可选): 搜索方式 - 商标名称，申请号，申请人，代理机构，默认匹配全部
- `pageIndex` (可选): 页码 - 从1开始
- `pageSize` (可选): 分页大小 - 一页最多获取50条数据
- `tmStatus` (可选): 商标状态 - 驳回复审中，撤销/无效宣告申请审查中，初审公告等

**返回值**:
- `resultList`: 商标列表
  - `_id`: 商标id
  - `tmAgentName`: 代理机构名称
  - `tmAgentNameId`: 代理机构id
  - `tmCompanyNameId`: 申请人id
  - `tmName`: 商标名称
  - `tmImage`: 商标图片链接
  - `tmApplicationTime`: 申请日期
  - `tmCompanyName`: 申请人名称
  - `tmRegNum`: 申请号
  - `tmRegTime`: 注册日期
  - `tmServiceContents`: 商品服务项
  - `tmStatus`: 商标状态
  - `tmTrialTime`: 初审公告日期
- `total`: 商标数量

### 3. trademark_bigdata_trademark_profile
**功能**: 企业商标概况统计

根据输入的企业标识信息，返回与该企业相关的商标概况信息，包括商标总数、商标类别、商标状态列表等。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型 - name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码

**返回值**:
- `tmTypeList`: 涵盖商标类别
- `tmCount`: 商标数量
- `tmNumberThisYear`: 最近一年申请商标数
- `tmInvalidNumber`: 无效商标数
- `tmStatusList`: 商标状态列表
- `tmValidNumber`: 有效商标数
- `tmStatusStat`: 商标状态统计

### 4. trademark_bigdata_trademark_stats
**功能**: 企业商标统计分析

根据输入的企业相关信息，返回该企业的商标申请趋势、商标注册趋势、商标状态统计及商标类别统计等信息。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型 - name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码

**返回值**:
- `tmRegTimeStat`: 商标注册趋势
  - `year`: 年份
  - `count`: 商标数量
- `tmAppTimeStat`: 商标申请趋势
  - `year`: 年份
  - `count`: 商标数量
- `tmStatusStat`: 商标状态统计
  - `tmStatus`: 商标状态
  - `count`: 商标数量
- `tmTypeStats`: 商标类别统计
  - `tmName`: 商标类别
  - `count`: 商标数量

### 5. trademark_bigdata_detail
**功能**: 商标详情查询

根据商标 ID 查询单个商标的详细注册与状态信息。

**参数**:
- `matchKeyword` (必需): 商标 ID

**返回值**:
- 单个商标的注册信息、类别与法律状态详情

### 6. trademark_bigdata_register_search
**功能**: 在申与已注册商标检索

按关键词与尼斯国际分类号（1-45）检索在申或已注册的商标记录。

**参数**:
- `matchKeyword` (必需): 商标名称关键词
- `trademarkType` (必需): 尼斯国际分类号（1-45）

**返回值**:
- 匹配该关键词与分类号的商标记录列表

### 7. trademark_bigdata_court_hearings
**功能**: 开庭公告

查询与企业相关的法院开庭公告明细，返回案号、案由、开庭日期、审理法院及原被告当事人信息，用于排查劳动争议、商标侵权或合同纠纷动向。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 企业名称/注册号/统一社会信用代码/企业id，如果没有企业全称则先调取fuzzy_search接口获取企业全称。
- `pageIndex` (可选): 页码 - 从1开始
- `pageSize` (可选): 分页大小 - 一页最多获取50条数据，范围 1-50
- `keywordType` (可选): 主体类型 - 主体类型枚举（name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码)

**返回值**:
- `total`: 开庭公告总数
- `resultList`: 开庭公告列表（含案号、案由、开庭日期、审理法院、原告与被告信息等）

## 使用场景

1. **商标代理机构**: 查询竞争对手的商标布局情况
2. **企业品牌保护**: 监控自己的商标资产，评估品牌保护情况
3. **竞争对手分析**: 了解竞争对手的商标布局判断其市场策略
4. **法律咨询**: 进行商标查询、情况分析和状态跟踪
5. **市场研究**: 进行市场竞争分析和品牌研究

## 使用注意事项

1. **企业全称要求**: 在调用需要企业全称的接口时，如果没有企业全称则先调取trademark_bigdata_fuzzy_search接口获取企业全称
2. **分页限制**: 一页最多获取50条数据
3. **商标状态**: 支持按多种商标状态进行筛选查询
4. **搜索方式**: 支持精确匹配和模糊匹配多种搜索方式

## 使用提问示例

### trademark_bigdata_fuzzy_search (企业关键词模糊搜索)
1. 帮我查找包含"华为"关键词的企业信息
2. 搜索与"小米"相关的企业列表
3. 查询名称中包含"苹果"的公司

### trademark_bigdata_trademark_search (商标信息搜索)
1. 查询"华为"商标的详细信息
2. 搜索苹果公司申请的所有商标
3. 查找申请号为"80206640"的商标信息

### trademark_bigdata_trademark_profile (企业商标概况统计)
1. 华为技术有限公司的商标概况如何？
2. 查询腾讯科技的商标总数和分类情况
3. 阿里巴巴集团有多少个注册商标？

### trademark_bigdata_trademark_stats (企业商标统计分析)
1. 分析华为近几年的商标申请趋势
2. 查询苹果公司的商标注册趋势分析
3. 腾讯的商标类别分布统计情况

### trademark_bigdata_detail (商标详情查询)
1. 根据商标 ID 查询该商标的注册详情与法律状态

### trademark_bigdata_register_search (在申与已注册商标检索)
1. 在第 9 类国际分类中检索包含指定品牌词的在申与已注册商标
