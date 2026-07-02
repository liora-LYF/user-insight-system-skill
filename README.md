# User Insight System Skill

用于构建完整用户认知系统，将评论、私信、行为路径、内容互动和转化数据转化为结构化用户洞察模型，并输出深色 SaaS Dashboard 风格的自包含 HTML 报告。

## 适用场景

- 品牌用户画像构建
- IP 内容方向制定
- 小红书 / 抖音内容策略
- 私域用户分层
- Campaign 策略前置分析
- 转化路径优化
- 产品卖点提炼
- 用户增长策略设计

## 文件结构

```text
user-insight-system-skill/
├── SKILL.md
├── README.md
├── .gitignore
├── agents/
│   └── openai.yaml
└── references/
    ├── analysis-framework.md
    ├── html-design-system.md
    ├── output-template.md
    └── qa-checklist.md
```

## 核心输出

1. 用户分层模型
2. 用户最关心的问题
3. 高频痛点
4. 情绪结构
5. 用户真实需求
6. 用户决策路径
7. 转化阻力分析
8. 内容机会点
9. 转化机会点
10. 品牌策略反哺建议

## 使用方式

```text
Use $user-insight-system-skill to build a user insight model.

产品/服务：
目标用户：
用户评论：
用户行为数据：
内容平台：
分析目标：
转化目标：
```

数据不足时，Skill 会进入 Data Confidence Mode，将结论标注为 Observed、Inferred 或 Hypothesis。

## HTML 视觉规范

默认交付为完整 HTML，页面结构为：

```text
Hero Section -> Metrics Cards -> Feature Grid (Skill模块) -> Workflow Section -> Output Preview -> CTA Section
```

视觉风格：

- Dark mode SaaS dashboard
- Glassmorphism 轻玻璃拟态
- Neon gradient：`#6C5CE7 -> #00D2FF -> #FF4ECD`
- Card：`rgba(255,255,255,0.06)`
- Border：`rgba(255,255,255,0.08)`
- Rounded card：16-24px
- Soft shadow + glow
- Hover lift effect
- Gradient button CTA
- Icon + title + description
