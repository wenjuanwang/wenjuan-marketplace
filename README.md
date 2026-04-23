# 问卷网 Claude 插件市场

这是一个用于发布问卷网 Claude Code 插件的 marketplace 仓库。

该仓库提供符合 Claude Code 官方规范的 marketplace 定义，方便用户统一发现和安装问卷网相关插件。目前覆盖的使用场景包括：问卷调研、考试测评、信息收集、投票活动、满意度调查、在线支付表单以及 360 评估等。

## Marketplace 信息

- 名称：`wenjuan-marketplace`
- 维护者：`wenjuanwang`
- 联系邮箱：`wenjuan@idiaoyan.com`

Marketplace 配置文件位于：`.claude-plugin/marketplace.json`

## 当前收录插件

### wenjuan-survey-plugin

- 插件仓库：`https://github.com/wenjuanwang/wenjuan-survey-plugin`
- 插件说明：适用于问卷网场景的 Claude 插件，支持问卷调查、考试测评、收集表单、投票评选、满意度调查、在线收款以及 360 评估等能力。

## 仓库用途

这个仓库保持最小化结构，主要用于发布 Claude Code 所需的 marketplace 元数据，让用户可以通过独立的问卷网插件市场发现并安装相关插件。

后续如果有新的问卷网插件，也可以继续通过该 marketplace 统一接入和分发。

## 目录结构

```text
.
├── .claude-plugin/
│   └── marketplace.json
└── README.md
```

其中：

- `.claude-plugin/marketplace.json`：Claude Code marketplace 配置文件
- `README.md`：仓库说明文档
