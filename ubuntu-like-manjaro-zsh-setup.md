Manjaro 的终端之所以好用，核心在于它预装了 **Zsh**，配置了 **Oh My Zsh** (或者类似的框架)，并默认启用了 **Powerlevel10k** 主题以及 **高亮** 和 **自动补全** 插件。

要在 Ubuntu 上完美复刻这种体验，我们需要按顺序安装这些组件。以下是步骤：

### 1. 安装基础环境 (Zsh & Git)

首先，确保系统里有 Zsh 和 Git。Ubuntu 默认是 Bash。

```bash
sudo apt update
sudo apt install zsh git curl fonts-powerline -y

```

### 2. 安装 Oh My Zsh

这是管理 Zsh 配置的核心框架。在终端运行以下官方安装脚本：

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

```

*安装过程中如果询问是否将 Zsh 设为默认 Shell，请选择 **Y** (Yes)。*

---

### 3. 安装 "灵魂" 插件 (复刻 Manjaro 的操作感)

Manjaro 终端之所以“顺手”，是因为它能根据历史记录自动补全命令，并且命令输错时会变红。我们需要手动安装这两个核心插件：

**A. 安装 `zsh-autosuggestions` (自动建议/补全)**

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

```

**B. 安装 `zsh-syntax-highlighting` (语法高亮)**

```bash
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

```

---

### 4. 安装 Powerlevel10k 主题 (复刻 Manjaro 的视觉感)

Manjaro 默认的绿色/灰色且带图标的主题通常是 Powerlevel10k 的变种。这是目前最快、最美观的主题。

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k

```

---

### 5. 修改配置文件

现在我们需要编辑 `.zshrc` 文件，把刚才下载的东西启用。

使用你喜欢的编辑器（如 `nano` 或 `vim`）打开配置文件：

```bash
nano ~/.zshrc

```

找到并修改以下两处（**请仔细对照修改**）：

**A. 修改主题 (Theme)**
找到 `ZSH_THEME="robbyrussell"` 这一行，修改为：

```bash
ZSH_THEME="powerlevel10k/powerlevel10k"

```

**B. 启用插件 (Plugins)**
找到 `plugins=(git)` 这一行，修改为（注意插件之间是用**空格**分隔，不是逗号）：

```bash
plugins=(
    git
    zsh-autosuggestions
    zsh-syntax-highlighting
    sudo
    extract
)

```

*> 注：我顺便帮你加了 `sudo` (按两下 ESC 自动加 sudo) 和 `extract` (通过 `x` 命令解压任何文件)，这两个也是 Manjaro 用户常用的便捷功能。*

保存并退出（在 Nano 中按 `Ctrl+O` 回车保存，然后 `Ctrl+X` 退出）。

---

### 6. 应用更改与字体配置

应用新的配置：

```bash
source ~/.zshrc

```

**关键步骤：Powerlevel10k 配置向导**
当你运行上面的命令后，Powerlevel10k 会自动启动配置向导。

1. 它会问你是否安装 **Meslo Nerd Font**。**一定要选 Yes (y)**。这是显示 Manjaro 那种漂亮图标的关键。
2. 之后它会通过一系列问题（如“你看见钻石图标了吗？”）来调整显示效果。
3. 在风格选择时，你可以选择 **Rainbow** (彩虹) 或 **Lean** (简洁)，Manjaro 的默认风格比较接近 **Pure** 或带有 Manjaro 配色的 **Lean** 模式。

### 7. (可选) 彻底复刻 Manjaro 的特有别名

Manjaro 还有一些方便的 `alias`（别名）。如果你习惯了它们，可以在 `~/.zshrc` 的最底部添加：

```bash
# 放在 ~/.zshrc 最底部
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'
alias ..='cd ..'
alias ...='cd ../..'

```

---

### 总结

现在你的 Ubuntu 终端应该拥有了：

* **Powerlevel10k** 的极速响应和漂亮图标。
* **Autosuggestions** 的灰色幽灵文字（按右箭头键 -> 即可补全）。
* **Syntax Highlighting** 的命令纠错（绿色为正确命令，红色为错误）。

**下一步建议：**
如果你在配置 Powerlevel10k 向导时选错了风格，或者想换一种心情，随时可以在终端输入 `p10k configure` 重新开始配置。你想让我教你如何把终端的提示符改成 Manjaro 标志性的绿色吗？

要把终端的主色调改成 **Ubuntu 标志性的橘色**（官方色号通常是 `#E95420` 或 `#DD4814`），我们需要修改 Powerlevel10k 的配置文件。

因为我不知道你在第6步配置向导中选的是 **Rainbow**（彩虹色块风格，像经典的 Powerline）还是 **Lean**（简洁文字风格），我提供了两种方案，请根据你的实际情况选择。

### 准备工作

先获取 Ubuntu 官方橘色的 Hex 代码： **`#E95420`**

打开配置文件：

```bash
nano ~/.p10k.zsh

```

---

### 方案 A：如果你使用的是 Rainbow 风格（带背景色块）

这种风格下，你需要修改**目录（Current Directory）的背景色**，因为它是终端里最显眼的长条。

1. **搜索目录背景配置**
在 `nano` 中按 `Ctrl+W` 搜索：
`POWERLEVEL9K_DIR_BACKGROUND`
2. **修改颜色**
你会找到类似 `typeset -g POWERLEVEL9K_DIR_BACKGROUND=...` 的行。
将其修改为：
```bash
typeset -g POWERLEVEL9K_DIR_BACKGROUND='#E95420'

```


*(注意：一定要加上单引号)*
3. **(可选) 修改 OS 图标背景**
如果你开启了左侧的 OS 图标，也可以把它的背景改了。
搜索 `POWERLEVEL9K_OS_ICON_BACKGROUND`，同样改为 `'#E95420'`。

---

### 方案 B：如果你使用的是 Lean 风格（纯文字，无背景）

这种风格下，你需要修改**目录路径的文字颜色**。

1. **搜索目录前景色配置**
在 `nano` 中按 `Ctrl+W` 搜索：
`POWERLEVEL9K_DIR_FOREGROUND`
2. **修改颜色**
将其修改为：
```bash
typeset -g POWERLEVEL9K_DIR_FOREGROUND='#E95420'

```


3. **(可选) 让当前文件夹更醒目**
Powerlevel10k 通常会把“当前文件夹”加粗或变色。你可以搜索 `POWERLEVEL9K_DIR_ANCHOR_FOREGROUND` 并将其设为更亮一点的橘色（例如 `'#FF6E3A'`）或者保持一致。

---

### 方案 C：修改提示符 `❯` 的颜色

很多 Manjaro 用户喜欢那个绿色的 `❯` 箭头。如果你想把它变成 Ubuntu 橘色：

1. 搜索 `POWERLEVEL9K_PROMPT_CHAR_OK`
2. 你会看到类似 `_VIINS_FOREGROUND` 等几个变量（分别对应插入模式、普通模式等）。
3. 将它们的值都改为 `'#E95420'`。
```bash
typeset -g POWERLEVEL9K_PROMPT_CHAR_OK_{VIINS,VICMD,VIVIS,VIOWR}_FOREGROUND='#E95420'

```



---

### 最后一步：应用更改

修改完后，按 `Ctrl+O` 回车保存，`Ctrl+X` 退出。
然后在终端执行：

```bash
source ~/.p10k.zsh

```

### 💡 进阶技巧：让终端显示 Ubuntu 的 Logo

如果你之前的配置里显示的还是 Manjaro 的图标或者是 Debian 的螺旋，你可以强制指定为 Ubuntu 的 Logo：

在 `~/.p10k.zsh` 中搜索 `POWERLEVEL9K_OS_ICON_CONTENT_EXPANSION`，确保没有被注释掉，或者手动添加：

```bash
typeset -g POWERLEVEL9K_OS_ICON_CONTENT_EXPANSION=''

```

*(注意：这个图标需要你有 Nerd Font 字体才能正确显示，如果你之前选了 MesloLGS NF 就没问题)*
