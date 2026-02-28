# OpenClaw 多 Agent Bindings 配置问题与故障排除经验

**文档版本**: v1.0  
**创建日期**: 2026-02-27  
**作者**: 投资总监团队  
**状态**: 正式发布

---

## 一、问题概述

### 1.1 背景
在添加技术部门（6个Agent）时，遇到了飞书群消息路由绑定问题，导致所有群的消息都被路由到投资总监（main），而不是预期的对应Agent。

### 1.2 核心问题
- Gateway 使用旧配置或缓存配置
- 技术部门Agent缺少`identity`字段导致未正确注册
- 飞书群ID与Agent映射关系丢失

---

## 二、故障排除过程

### 2.1 排查步骤

1. **检查日志** - 查看Gateway日志中的`dispatching to agent`记录
2. **验证配置** - 使用`openclaw config get bindings`确认配置是否正确
3. **检查Agent注册** - 使用`openclaw agents list`查看Agent是否正确注册
4. **重启Gateway** - 使用`pkill -f "openclaw-gateway"`完全停止后重启

### 2.2 发现的关键问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 所有消息路由到main | Gateway缓存旧配置 | 完全重启Gateway进程 |
| security_engineer未注册 | 缺少`identity`字段 | 在openclaw.json中添加identity配置 |
| 技术部门bindings无效 | Agent未正确加载 | 重启Gateway加载最新配置 |

### 2.3 重要经验

1. **Gateway缓存问题**: OpenClaw Gateway会缓存配置，必须使用`pkill`完全停止进程后重启
2. **Agent注册要求**: 每个Agent必须在配置中有`identity`字段才能被正确注册
3. **配置验证**: 使用`openclaw config get`验证配置，使用`openclaw agents list`验证Agent注册
4. **日志分析**: 关键日志关键词`dispatching to agent`可查看路由目标

---

## 三、当前 Bindings 配置（v1.0）

### 3.1 飞书群绑定关系

| 群ID | Agent | 群类型 | requireMention |
|------|-------|--------|----------------|
| oc_82658c8c45583836073881843522b532 | main | 投资决策群 | false |
| oc_725adf5302cf4921c364060ef28eaa4c | market_researcher | 投研报告群 | false |
| oc_7ebf25b8df06420789dffa0827fb543d | index_investor | 指数投资群 | false |
| oc_0d0f8834fee0bf50e3932fa99144e1c7 | operations_specialist | 风控运营群 | false |
| oc_d7705d97aef606601544d72b753cf786 | tech_lead | 技术运维群 | false |
| oc_d479a20d59051b4bb6df30574da3624d | security_engineer | 安全告警群 | false |

### 3.2 Agent 列表（16个）

#### 投资部门（10个）
| Agent ID | 名称 | Emoji | 状态 |
|----------|------|------|------|
| main | 投资总监 | 🎯 | ✅ |
| asset_allocator | 资产配置专家 | 📊 | ✅ |
| index_investor | 指数投资专家 | 📈 | ✅ |
| value_investor | 价值投资专家 | 💎 | ✅ |
| market_researcher | 市场研究员 | 🔍 | ✅ |
| risk_manager | 风险管理官 | 🛡️ | ✅ |
| data_analyst | 数据分析师 | 📊 | ✅ |
| fund_accountant | 基金会计 | 🧮 | ✅ |
| operations_specialist | 运营专员 | ⚙️ | ✅ |
| report_writer | 报告撰写员 | 📝 | ✅ |

#### 技术部门（6个）
| Agent ID | 名称 | Emoji | 状态 |
|----------|------|------|------|
| tech_lead | 技术负责人 | 🧭 | ✅ |
| sre_engineer | 平台运维/SRE | 🧯 | ✅ |
| integration_engineer | 集成工程师 | 🔌 | ✅ |
| data_engineer | 数据工程师 | 🧱 | ✅ |
| security_engineer | 安全工程师 | 🔐 | ✅ |
| qa_engineer | 测试工程师 | 🧪 | ✅ |

---

## 四、配置模板

### 4.1 Agent 配置模板

```json
{
  "id": "<agent_id>",
  "name": "<agent_id>",
  "workspace": "/Users/uohigher/.openclaw/workspace-<agent_id>",
  "agentDir": "/Users/uohigher/.openclaw/agents/<agent_id>/agent",
  "identity": {
    "name": "<中文名称>",
    "emoji": "<emoji>"
  },
  "model": "minimax-cn/MiniMax-M2.5"
}
```

### 4.2 Bindings 配置模板

```json
{
  "bindings": [
    {
      "agentId": "<agent_id>",
      "match": {
        "channel": "feishu",
        "accountId": "main",
        "peer": {
          "kind": "group",
          "id": "<群ID>"
        }
      },
      "requireMention": false
    }
  ]
}
```

### 4.3 配置检查命令

```bash
# 验证配置
openclaw config get bindings

# 验证Agent注册
openclaw agents list

# 重启Gateway
pkill -f "openclaw-gateway"
sleep 2
openclaw gateway start
```

---

## 五、故障排除 checklist

- [ ] 检查日志：`grep "dispatching to agent" /tmp/openclaw/openclaw-*.log`
- [ ] 验证配置：`openclaw config get bindings`
- [ ] 检查Agent：`openclaw agents list`
- [ ] 确认Agent有identity字段
- [ ] 完全重启Gateway（不是restart，是pkill + start）
- [ ] 在对应群测试消息路由

---

## 六、版本历史

| 版本 | 日期 | 变更内容 |
|------|------|----------|
| v1.0 | 2026-02-27 | 初始版本，记录Bindings配置和故障排除经验 |

---

**文档状态**: 已归档到技术部门  
**下次评审**: 每月一次
