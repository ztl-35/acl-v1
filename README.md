# ACL Survey Track Paper

## Title
From Internalization to Socialization: A Survey on the Evolution of LLM Agents for Knowledge-Intensive Tasks

## Folder Structure
```
acl-survey-track/
├── ACL27-survey.pdf                # 原始大纲文件
├── draft/                          # 论文主要工作目录
│   ├── main.tex                    # 主 LaTeX 文件
│   ├── Makefile                    # 编译脚本
│   ├── acl.sty                     # ACL 官方样式文件
│   ├── acl_natbib.bst              # ACL 参考文献样式
│   ├── custom.bib                  # 示例参考文献
│   ├── sections/                   # 各章节文件
│   │   ├── abstract.tex            # 摘要
│   │   ├── introduction.tex        # 第1章：引言
│   │   ├── preliminaries.tex       # 第2章：预备知识
│   │   ├── evolution.tex           # 第3章：核心演化框架
│   │   ├── domain_adaptation.tex   # 第4章：领域适配与设计原则
│   │   ├── evaluation.tex          # 第5章：评估基准与方法
│   │   ├── challenges.tex          # 第6章：开放挑战与未来方向
│   │   ├── conclusion.tex          # 第7章：结论
│   │   └── limitations.tex         # Limitations
│   ├── bib/
│   │   └── references.bib          # 参考文献数据库
│   ├── appendix/
│   │   └── comparison_table.tex    # 附录：完整对比表
│   ├── figures/                    # 图片目录
│   └── tables/                     # 表格目录
├── templates/                      # ACL 模板文件
├── figures/                        # 外部图表
├── notes/                          # 笔记与参考资料
├── references/                     # 外部参考文献 PDF
└── data/                           # 数据文件
```

## 论文大纲

### 核心贡献
- **原创框架**：三阶段演化（内化 → 外源 → 社会化）+ 三大知识瓶颈
- **系统性综述**：200+ 篇工作，以知识处理机制为纬
- **实用设计指南**：跨领域适配分析 + 任务-能力决策框架
- **评估路线图**：三阶段诊断式评估协议

### 三阶段演化路径
1. **知识内化 (Internalization)** — 利用LLM参数知识，自我反思
2. **知识外源 (Externalization)** — 引入外部检索与工具
3. **知识社会化 (Socialization)** — 多智能体协作与共享记忆

### 三大知识瓶颈
- **知识不透明性** → 驱动内化阶段
- **知识碎片化** → 驱动外源阶段  
- **知识惰性** → 驱动社会化阶段

## 编译方法

### 本地编译（需安装 LaTeX）
```bash
cd draft
make          # 编译论文
make view     # 编译并打开PDF
make clean    # 清理临时文件
```

### 在线编译（推荐）
1. 访问 Overleaf: https://www.overleaf.com/latex/templates/association-for-computational-linguistics-acl-conference/jvxskxpnznfj
2. 上传 `draft/` 目录下的所有文件
3. 将 `main.tex` 设为主文件
4. 使用 `pdfLaTeX` 编译器编译

### 安装 LaTeX（macOS）
```bash
brew install --cask basictex
# 安装后需将 TeX 加入 PATH:
export PATH="/Library/TeX/texbin:$PATH"
```

## 致谢
本文基于 ACL 官方 LaTeX 模板，可在以下链接获取：
https://github.com/acl-org/acl-style-files
