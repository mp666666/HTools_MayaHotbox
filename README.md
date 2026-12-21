![HTools 1.0 for 3ds Max · Maya 式手势轮盘。面工具轮盘示意，向右划选倒角面。](./assets/htools.png)

<p align="center">
  <a href="https://github.com/mp666666/HTools_MayaHotbox/raw/main/HTools_MayaHotbox_1.0_CHS_ENU_Native_%E5%AE%8C%E6%95%B4%E5%8C%85.zip"><strong>下载 HTools 1.0 完整包</strong></a>　·　<a href="https://htools.rth1.xyz/">查看手势演示</a>　·　<a href="#english">English</a>
</p>

**HTools** 把 Maya 风格的手势轮盘带到 3ds Max。按住触发键，朝命令的方向划动，松开就能执行。配合 <kbd>Shift</kbd>，轮盘会根据选中的点、边或面显示相应的建模工具。

适用于 **3ds Max 2021–2027**，已在 **2022 和 2024** 的中英文版中实测。个人和商业项目均可免费使用全部功能。

## 安装与更新

1. 保存场景和轮盘设置，完整解压下载的 ZIP。把 `HTools_MayaHotbox_1.0_CHS_ENU_Native.mzp` 拖入 Max 视口，等待安装校验通过。覆盖安装会保留已有布局和快捷键。
2. 首次使用时，打开「自定义 → 热键编辑器」，在 **H Tools** 分类下给「热盒触发」绑定单键，例如 <kbd>Space</kbd>，再给「打开设置」分配一个空闲组合键。
3. 如需自动启动，在「自定义 → 首选项 → MAXScript」勾选「加载启动脚本」，然后重启 Max。这个全局开关也会运行其他启动脚本。若保持关闭，每次启动 Max 后用「打开设置」快捷键即可启用轮盘与实时对称。

<details>
<summary>下载备用入口、安装自检与 SHA-256</summary>

若下载没有开始，打开[完整包文件页](./HTools_MayaHotbox_1.0_CHS_ENU_Native_完整包.zip)，点击 **Download raw file**。解压后可查看 `00_安装说明_Install.txt`。

检查自动启动时，重启 Max 后先不要打开插件设置。通过「脚本 → 运行脚本」运行同包的 `HTools_1.0_Native_Check.ms`。该脚本只检查状态。正常结果为轮盘和实时对称已就绪、文件差异 0、已加载模块 22 / 22。

**完整包 SHA-256**

```text
6ba6553fc8af67342f98a6c3ed017cbdc69bdee96a35bc7b09ab30879ce7f4fb
```

</details>

## 试一次手势

在「可编辑多边形」中选中一个面。使用出厂布局时，按住 <kbd>Shift</kbd> 和触发键，向右划到 **倒角面**，高亮后松开。同一个轮盘里，向下划可以 **挤出面**。想先调整参数，点击命令右侧的小方框。

| 想做什么 | 操作 |
| --- | --- |
| 进入子菜单或取消 | 悬停展开，<kbd>Backspace</kbd> 返回上一级。回到中心松开或按 <kbd>Esc</kbd> 取消。 |
| 精确输入数值 | 左右拖动，按住 <kbd>Shift</kbd> 粗调或 <kbd>Ctrl</kbd> 微调。按 <kbd>Tab</kbd> 输入数值，<kbd>Enter</kbd> 确认。 |
| 使用实时对称 | 在可编辑多边形或编辑多边形修改器上选择对称轴。拓扑模式先选中缝边，右键点击「对称」可重新匹配。 |
| 自定义轮盘 | 在设置中调整命令和位置，<kbd>Ctrl</kbd> + <kbd>S</kbd> 保存。在「外观配色」切换 Max 或 Maya 图标和玻璃效果。 |

<a name="english"></a>
<details>
<summary><strong>English · Quick start</strong></summary>

HTools brings Maya-style marking menus and live symmetry to 3ds Max 2021–2027. We tested the English and Simplified Chinese editions of 3ds Max 2022 and 2024.

1. [Download the bilingual installer](https://github.com/mp666666/HTools_MayaHotbox/raw/main/HTools_MayaHotbox_1.0_CHS_ENU_Native_%E5%AE%8C%E6%95%B4%E5%8C%85.zip) and extract the ZIP. Save your scene and drag the `.mzp` file into a viewport. Updates keep your layouts and hotkeys.
2. In **Customize → Hotkey Editor → H Tools**, assign a single key such as <kbd>Space</kbd> to **Hotbox Trigger** and a separate shortcut to **Open Settings**.
3. For automatic startup, enable **Customize → Preferences → MAXScript → Load Startup Scripts** and restart Max. This also runs other installed startup scripts. To keep it off, use **Open Settings** once per session.
4. Select a face on an Editable Poly. With the default layout, hold <kbd>Shift</kbd> and your trigger, move right to **Bevel Faces**, then release. Click the small square for options. Press <kbd>Esc</kbd> to cancel.

We developed HTools with assistance from OpenAI’s GPT. All features are free for personal and commercial projects. [Leave an optional tip](https://htools.rth1.xyz/#support) to support maintenance.

</details>

## 开发与支持

我们在 **GPT** 的协助下完成了 HTools 的开发、调试和回归测试。

本仓库提供安装包和使用说明。核心代码保持私有，具体使用条款见包内的 `HTools_1.0_Native_License.md`。

如果 HTools 让你的建模工作更顺手，欢迎[自愿赞赏，支持后续维护](https://htools.rth1.xyz/#support)。是否赞赏都不影响下载、功能或授权。
