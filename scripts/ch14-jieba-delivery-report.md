# 第14章交付报告（教师可见，不进入学生导航）

## 修改文件清单

- 新增 `docs/Presentations/14-jieba.html`（演示 22 页）
- 新增 `docs/Practice/sop14-jieba.html`
- 更新 `docs/Presentations/index.html`（增加第14项）
- 更新 `docs/Practice/index.html`（侧栏与列表）
- 更新 `docs/Practice/sop13-platform.html`（页脚下一节链接）
- 新增 `docs/data/三国演义.txt`（与根目录 `data/三国演义.txt` 同内容，供 Pages 相对路径下载）
- 新增 `docs/data/README.md`
- 更新 `data/README.md`（登记语料）
- 本报告：`scripts/ch14-jieba-delivery-report.md`

未改动既有 01–13 章正文内容与公共样式文件（仅 sop13 页脚增加下一节链接）。

## 编号冲突

仓库原无 `14-*` / `sop14-*`，采用第14章编号，无覆盖冲突。

## 数据文件

| 项 | 值 |
|---|---|
| 文件名 | `三国演义.txt` |
| 位置 | `data/三国演义.txt`；Pages 下载副本 `docs/data/三国演义.txt` |
| 字节大小 | 1,795,281 |
| 编码 | UTF-8（`file -bi`：`charset=utf-8`；严格 decode 通过） |
| 内容判断 | 小说正文（罗贯中《三国演义》开篇与收束），非 HTML 错误页 |
| SHA256 | `48922aa73c07e0b9c6e23a9cf5cf61f1779dd33e11947a1eaac364f1c50f65c4` |
| 来源 | 教师已放入仓库（当时为未跟踪文件）；**未在页面或 README 中编造具体版本/出版社来源** |

说明：Python 文本模式 `open(..., encoding="utf-8")` 会规范化换行，字符数约 **604703**；按字节解码含 `\r` 时字符数约 608315。页面与参考代码以 `open` 读入为准。

## jieba 与统计结果（验证环境）

- Python：本机 miniconda `python3`
- jieba：`0.42.1`
- 教学构造句：`诸葛亮与刘备商议，关羽和张飞随后赶来。`
  - 精确：`['诸葛亮', '与', '刘备', '商议', '，', '关羽', '和', '张飞', '随后', '赶来', '。']`
  - 全模式/搜索：均额外切出 `诸葛`
- 全文：分词总数约 **404786**
- 过滤前不同词语：**46446**；过滤后：**46402**；减少种类 **44**；减少出现总次数 **11381**
- 过滤一致性：`counts` 去掉 `excludes` 后与 `counts_filtered` 完全一致；保留词频不变
- 停用词表中 `诗曰` 在本语料基础过滤后未命中，综合脚本中已去掉该项；其余示例停用词均有命中
- 过滤前 Top20：曹操 929，孔明 825，将军 759，却说 647，玄德 570，关公 509，丞相 482，二人 462，不可 430，荆州 420，孔明曰 382，不能 380，玄德曰 377，如此 370，张飞 348，商议 340，如何 332，主公 326，军士 306，吕布 299
- 过滤后 Top20：曹操 929，孔明 825，玄德 570，关公 509，孔明曰 382，玄德曰 377，张飞 348，吕布 299，刘备 266，孙权 263，云长 261，赵云 254，东吴 249，司马懿 221，周瑜 217，汉中 210，后主 197，蜀兵 190，袁绍 189，马超 183
- 名称归并守恒示例：诸葛亮+孔明=981；关羽+关公+云长=779；刘备+玄德=836

## 实验目录结构

1. 练习：1.1–1.12（含完整脚本）
2. 任务：A/B 必做，C 选做
3. 实验结果与作业 / 雨课堂提交

## 链接与验收

| 检查项 | 结果 |
|---|---|
| 本地 `Presentations/14-jieba.html` | HTTP 200 |
| 本地 `Practice/sop14-jieba.html` | HTTP 200 |
| 本地 `data/三国演义.txt` 下载 | HTTP 200，SHA256 一致 |
| 相对路径 | `../data/三国演义.txt`（不用站点根 `/data/`） |
| 理论页无练习/作业 | 通过 |
| 实验页无教师私有路径 / Agent 指令 | 通过 |
| Reveal.js / 样式 | 沿用第10章同款配置与视觉变量 |

发布后建议复查：

- https://shaoxunyuan.github.io/PythonCourse/Presentations/14-jieba.html
- https://shaoxunyuan.github.io/PythonCourse/Practice/sop14-jieba.html
- https://shaoxunyuan.github.io/PythonCourse/data/三国演义.txt

## 未解决问题 / 注意

1. 语料具体版本与著录来源在仓库中未标明，交付时如实记录，未编造。
2. GitHub Pages 仅部署 `docs/`，故另存 `docs/data/` 副本供下载；根目录 `data/` 仍保留原始语料供仓库使用。
3. 词频结果依赖 jieba 词典与版本，学生环境可能略有差异。
4. 过滤后 Top20 仍含“东吴”“汉中”“蜀兵”“后主”等，属预期教学点（停用词不能保证只剩人物名）。
