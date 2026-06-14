

# PDF 批量压缩脚本

基于 Ghostscript 的 PDF 批量压缩脚本，支持自定义压缩质量（低/中/高），自动保留原文件并生成压缩后的副本。

## 依赖

- **Zsh shell**（脚本使用 Zsh 语法，macOS 和大多数 Linux 发行版默认包含，若使用 Bash 请自行调整）
- [**Ghostscript**](https://www.ghostscript.com/index.html)（`gs` 命令）
  - Ubuntu/Debian: `sudo apt install ghostscript`
  - macOS: `brew install ghostscript`
  - Windows WSL: `sudo apt install ghostscript`

## 安装

1. 下载或复制脚本，保存为 `compress_pdf.sh`。
2. 赋予执行权限：
   ```bash
   chmod +x compress_pdf.sh

## 用法

```bash
./compress_pdf.sh "<文件列表或通配符>" "<质量档位>"
```

**参数说明**：

| 参数                 | 说明                                                         | 示例                               |
| -------------------- | ------------------------------------------------------------ | ---------------------------------- |
| `<文件列表或通配符>` | 可接收两种格式：<br>1. 通配符模式（如 `*.pdf`）——查找当前目录下所有匹配文件<br>2. 空格分隔的文件名列表（如 `file1.pdf file2.pdf`）——直接指定文件 | `"*.pdf"`<br>`"doc1.pdf doc2.pdf"` |
| `<质量档位>`         | `low`、`medium`、`high` 之一                                 | `medium`                           |

**质量档位说明**：

| 档位     | Ghostscript 设置 | 用途                             |
| -------- | ---------------- | -------------------------------- |
| `low`    | `/screen`        | 最低质量，适合屏幕查看、减小体积 |
| `medium` | `/ebook`         | 中质量，平衡大小与可读性（默认） |
| `high`   | `/printer`       | 高质量，适合打印                 |

## 示例

```bash
# 压缩当前目录所有 PDF 为中等质量
./compress_pdf.sh "*.pdf" medium

# 压缩指定两个文件为高质量
./compress_pdf.sh "report.pdf manual.pdf" high

# 低质量批量压缩
./compress_pdf.sh "*.pdf" low
```

## 输出

- 每个原文件会被压缩，生成的新文件位于**原文件所在目录**，命名格式为 `原文件名_compressed.pdf`。
- 例如：`report.pdf` → `report_compressed.pdf`
- 控制台输出会显示：
  - 压缩前后文件大小（MB）
  - 操作成功/失败状态
  - 错误详情（如 Ghostscript 退出码）

## 注意事项

1. **文件名中的特殊字符**：脚本安全处理了文件名中的空格、括号、中文（UTF-8）等字符，但**文件列表模式**（非通配符）仍要求文件名之间**以空格分隔**。若文件名本身包含空格，请使用通配符模式或自行调整脚本。
2. **仅处理普通文件**：脚本会自动跳过符号链接、目录等，仅压缩普通文件。
3. **Ghostscript 兼容性**：请确保 `gs` 命令可用，且版本支持 `-dPDFSETTINGS` 参数（通常 Ghostscript 9.0+ 均支持）。
4. **递归子目录**：当前脚本仅处理当前目录（`maxdepth 1`），如需处理子目录，可修改 `find` 命令中的 `-maxdepth 1` 为 `-mindepth 1`（不限制深度）或指定其他深度值。
5. **覆盖风险**：如果压缩后的文件名与已有文件同名（一般不会），新文件会覆盖旧文件。脚本会使用 `_compressed` 后缀避免冲突。

## 常见问题

### Q: 为什么提示“未找到任何 PDF 文件”？

A: 检查通配符或文件列表是否正确，确认文件扩展名是否为 `.pdf`（大小写敏感），以及当前目录是否包含目标文件。

### Q: Ghostscript 报错退出码非零？
A: 常见原因：输入文件损坏、权限不足、磁盘空间不足或 Ghostscript 版本不兼容。请尝试手动执行 `gs` 命令排查。

### Q: 如何自定义输出目录？

A: 可将 `OUTPUT_FILE` 变量中的 `DIRNAME` 改为你想要的目标目录，例如：
```bash
OUTPUT_FILE="/path/to/output/${BASENAME}_compressed.pdf"
```
