# 内网晋升公告制作 Skill（Kiro）

一个用于 [Kiro](https://kiro.dev) 的 Agent Skill：根据**晋升名单 Excel + 个人照片 + 晋升理由**，一键生成内网晋升公告的 H5 单页应用（主海报 + 每人晋升理由详情页），并导出静态海报图片。

## 解决什么问题

过去做一版晋升公告，HRBP 要先找**设计师**做海报、再找**前端**开发 H5 页面，多轮改稿、等排期，常要 1-2 周。

用这个 Skill，**HRBP 一个人**准备好素材，对 Kiro 说一句「帮我做一版晋升公告」，半小时内直接产出 H5 + 海报，无需设计师和前端。

## 安装

把本仓库的 `SKILL.md` 放到 Kiro 的 skills 目录：

- macOS / Linux：`~/.kiro/skills/内网晋升公告制作/SKILL.md`
- Windows：`%USERPROFILE%\.kiro\skills\内网晋升公告制作\SKILL.md`

重启 Kiro 即可被识别。

## 使用

1. 准备素材放在同一文件夹：
   - 晋升名单 Excel（姓名、职级、一级组织、二级组织、晋升后职级）
   - 每人照片（jpg/png，建议正方形）+ 晋升理由 txt
   - 公司 logo（白色版本 png）
2. 在 Kiro 中说：「帮我做一版部门晋升公告」
3. Kiro 会核对素材、生成 H5 交付包并导出静态海报

详细流程见 [`SKILL.md`](./SKILL.md)。

## 交付物

```
H5交付包/
├── index.html          单页应用（主海报 + 弹窗交互）
├── promotion_data.js   人员数据
├── images/             照片
└── README.txt          说明
```

## License

MIT
