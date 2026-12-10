# Steam 创意工坊上传与更新操作指南

适用项目：**Ottoman Eyalet Expansion**（EU4 1.37.x，Steam AppID `236850`，需要 Domination DLC）

本指南说明如何把本项目发布到 Steam 创意工坊，以及后续如何更新同一个条目。目录与字段均以当前项目实际文件为准。

---

## 1. 目录与上传范围

| 路径 | 作用 | 是否进入创意工坊 |
| --- | --- | --- |
| `decisions/`、`events/`、`common/`、`localisation/`、`docs/eyalet_area_tag_map.csv` | 模组本体 | 是 |
| `descriptor.mod` | 模组描述文件（名称、路径、版本、支持版本、标签） | 是，放在上传文件夹内 |
| `README.md` | 模组内详细说明 | 是（可选，但建议保留） |
| `thumbnail.png` | 创意工坊预览图（当前 512×512 PNG，约 789 KB） | 上传时单独选择，同时也保留在文件夹内 |
| `.steam_upload/OttomanEyaletExpansion/` | **发布暂存目录**，内容应与本模组本体一致 | **只上传这个文件夹** |
| `docs/steam_workshop_description_zh.txt` | 创意工坊页面简介（BBCode） | 否，仅用于复制粘贴 |
| `docs/steam_workshop_upload_guide.md` | 本指南 | 否 |
| `.git/`、`.trae/`、`_lib3.png`、`奥斯曼行省扩展_项目要求_v1.4_LLM_READABLE.md` | 开发文件 | 否，绝不能上传 |

当前暂存目录应只包含以下文件（多一个都应在发布前清理）：

```text
descriptor.mod
README.md
thumbnail.png
common/event_modifiers/ottoman_overseas_eyalet_modifiers.txt
common/scripted_triggers/ottoman_eyalet_mapping_triggers.txt
decisions/ottoman_overseas_eyalet_decisions.txt
events/ottoman_overseas_eyalet_events.txt
docs/eyalet_area_tag_map.csv
localisation/ottoman_overseas_eyalet_l_english.yml
localisation/ottoman_overseas_eyalet_l_simp_chinese.yml
```

---

## 2. 发布前必须先确认的项

1. **是否已经发布过**
   - 打开 Steam → 创意工坊 → 你的文件（Your Files / Files you've posted），或检查当前 `.mod` 里是否已有 `remote_file_id`。
   - 已有条目：走“第 5 节 后续更新”，不要重新创建。
   - 没有条目：走“第 4 节 首次上传”。

2. **校验脚本通过**
   当前开发机上执行：

   ```powershell
   node C:\Users\zhh\AppData\Local\Temp\oe_check.js
   ```

   末尾必须是 `ALL CHECKS PASSED`。该脚本检查括号、本地化 BOM、中英键一致、关键决议逻辑、README 关键内容等。

3. **暂存目录已同步**
   源目录改动后必须重新同步 `.steam_upload/OttomanEyaletExpansion`，否则会上传旧文件。同步命令见第 3 节。

4. **描述文件内容是最新的**
   `docs/steam_workshop_description_zh.txt` 已同步当前机制：按目标 TAG 一个决议，占领该 TAG 历史首府后才显示；首次执行触发“创建XX行省”，之后触发“划分XX行省行政区”。发布时直接复制粘贴到创意工坊页面即可；若之后再改机制，记得同步更新该文件。

5. **版本号**
   `descriptor.mod` 当前为 `version = "1.0.2"`、`supported_version = "1.37.*"`。每次更新建议递增 `version`，并在更新说明（changenote）中写明改动。

6. **缩略图**
   - 当前 `thumbnail.png`：512×512，PNG，806,892 字节（约 789 KB）。
   - Steam 预览图建议 512×512，JPG/PNG，文件小于 1 MB；当前文件满足要求。
   - 若替换图片，保持同样的尺寸和小于 1 MB，避免上传失败。

7. **Steam / 游戏前置条件**
   - Steam 客户端已登录，账号拥有 EU4。
   - 首次上传需要同意 Steam 创意工坊法律协议。
   - 上传前关闭正在写入模组文件的编辑器或脚本。

8. **不要上传的内容**
   - `.git`、`.trae`、需求文档、`_lib3.png`、本指南、描述 txt。
   - 已删除的 `common/on_actions/ottoman_overseas_eyalet_on_actions.txt` 不应再出现在暂存目录。

---

## 3. 同步暂存目录（每次发布前执行）

在项目根目录 `c:\Users\zhh\Desktop\奥斯曼行省扩展` 打开 PowerShell，执行：

```powershell
$src = 'c:\Users\zhh\Desktop\奥斯曼行省扩展'
$dst = Join-Path $src '.steam_upload\OttomanEyaletExpansion'

# 重建暂存目录，避免残留已删除的旧文件
Remove-Item $dst -Recurse -Force -ErrorAction SilentlyContinue

$files = @(
  'descriptor.mod',
  'README.md',
  'thumbnail.png',
  'common\event_modifiers\ottoman_overseas_eyalet_modifiers.txt',
  'common\scripted_triggers\ottoman_eyalet_mapping_triggers.txt',
  'decisions\ottoman_overseas_eyalet_decisions.txt',
  'events\ottoman_overseas_eyalet_events.txt',
  'docs\eyalet_area_tag_map.csv',
  'localisation\ottoman_overseas_eyalet_l_english.yml',
  'localisation\ottoman_overseas_eyalet_l_simp_chinese.yml'
)

foreach ($f in $files) {
  $target = Join-Path $dst $f
  New-Item -ItemType Directory -Force (Split-Path $target) | Out-Null
  Copy-Item (Join-Path $src $f) $target -Force
}

# 检查暂存目录内容
Get-ChildItem $dst -Recurse -File |
  ForEach-Object { $_.FullName.Substring($dst.Length + 1) }
```

输出的文件列表应与第 1 节完全一致。

---

## 4. 首次上传（创意工坊尚无条目）

### 4.1 把模组放进 EU4 用户目录

EU4 只识别 `Documents\Paradox Interactive\Europa Universalis IV\mod\` 下的 `.mod` 文件。先复制暂存目录和 `.mod` 文件：

```powershell
$dst = 'c:\Users\zhh\Desktop\奥斯曼行省扩展\.steam_upload\OttomanEyaletExpansion'
$mods = Join-Path $env:USERPROFILE 'Documents\Paradox Interactive\Europa Universalis IV\mod'
$modDir = Join-Path $mods 'OttomanEyaletExpansion'

Remove-Item $modDir -Recurse -Force -ErrorAction SilentlyContinue
Copy-Item $dst $modDir -Recurse -Force
Copy-Item (Join-Path $dst 'descriptor.mod') (Join-Path $mods 'OttomanEyaletExpansion.mod') -Force
```

确认 `Documents\...\mod\OttomanEyaletExpansion.mod` 中的 `path` 为：

```text
path = "mod/OttomanEyaletExpansion"
```

### 4.2 在启动器中上传

1. 通过 Steam 启动 EU4。
2. 打开启动器/游戏主菜单的 **Mods（模组）** 页面，找到 **Upload Mod（上传模组）** 或 **Mod Tools → Upload mod**。
   - 不同启动器版本的入口名称略有差异；若启动器没有该入口，可尝试游戏主菜单的 `Mods → Mod Tools`，或使用第 6 节的 SteamCMD 方式。
3. 选择/指向文件：`Documents\Paradox Interactive\Europa Universalis IV\mod\OttomanEyaletExpansion.mod`（如果界面是已安装模组列表，则选择 `OttomanEyaletExpansion`）。
4. 填写条目信息：
   - **Title**：`Ottoman Eyalet Expansion`
   - **Description**：粘贴 `docs/steam_workshop_description_zh.txt` 的全部内容（支持 BBCode）。
   - **Tags**：建议 `Historical`、`Alternative History`（与 `descriptor.mod` 一致），以及 `Gameplay`、`Translation` 等。
   - **Visibility**：首次建议先设为 **Private（私有）** 或 **Friends Only**，自测通过后再改为 Public。
   - **Preview image**：选择项目根目录或暂存目录中的 `thumbnail.png`。
5. 首次上传会要求勾选 **Steam Workshop Legal Agreement**。
6. 点击上传，等待完成，然后打开条目页面确认内容。

### 4.3 记录 publishedfileid

上传完成后，条目 ID 就是创意工坊 URL 中的数字：

```text
https://steamcommunity.com/sharedfiles/filedetails/?id=1234567890
                                                        └── publishedfileid
```

也可以从 Steam 客户端 **创意工坊 → 你的文件 → 已发布文件** 查看。

---

## 5. 后续更新（条目已存在）

### 5.1 更新流程

1. 修改项目源文件。
2. 运行校验脚本，确认 `ALL CHECKS PASSED`。
3. 递增 `descriptor.mod` 中的 `version`。
4. 执行第 3 节同步命令。
5. 把暂存目录重新复制到 `Documents\...\mod\OttomanEyaletExpansion`，并更新 `.mod` 文件。
6. 用同一个 `.mod` 文件再次执行 **Upload Mod**。
7. 在创意工坊页面确认：
   - 条目 ID 没有变化（没有生成重复条目）；
   - 描述、预览图、版本号已更新；
   - 如需填写更新说明，在更新对话框或网页端填写 changenote。

### 5.2 `remote_file_id` 放在哪里

EU4 的 `.mod` 文件使用字段名 `remote_file_id`（不是 `publishedfileid`）：

```text
name = "Ottoman Eyalet Expansion"
path = "mod/OttomanEyaletExpansion"
version = "1.0.2"
supported_version = "1.37.*"
remote_file_id = "1234567890"
tags = {
	"Historical"
	"Alternative History"
}
```

建议在**首次上传成功后**把该字段同时写入以下两个文件，之后所有同步/复制都会保留它：

1. `Documents\Paradox Interactive\Europa Universalis IV\mod\OttomanEyaletExpansion.mod`（启动器实际上传使用的文件）
2. 项目源文件 `descriptor.mod`，以及同步后的 `.steam_upload\OttomanEyaletExpansion\descriptor.mod`

注意：

- 如果 `.mod` 中没有 `remote_file_id`，再次上传通常会被当成新条目，产生重复的创意工坊页面。
- 如果启动器在上传后自动写入了 `remote_file_id`，只需核对数字是否与条目 URL 一致，不要删除。
- 手动复制 `descriptor.mod` 覆盖 `OttomanEyaletExpansion.mod` 时，要确认 `remote_file_id` 仍在；建议把它长期保存在源 `descriptor.mod` 中。

---

## 6. SteamCMD 方式（可选，适合脚本化上传）

如果不想用启动器，可用 SteamCMD 的 `workshop_build_item`。先准备一个 VDF，例如 `workshop_build_item.vdf`：

```text
"workshopitem"
{
	"appid" "236850"
	"publishedfileid" "0"
	"contentfolder" "C:/Users/<用户名>/Documents/Paradox Interactive/Europa Universalis IV/mod/OttomanEyaletExpansion"
	"previewfile" "C:/Users/<用户名>/Documents/Paradox Interactive/Europa Universalis IV/mod/OttomanEyaletExpansion/thumbnail.png"
	"visibility" "2"
	"title" "Ottoman Eyalet Expansion"
	"description" "在此粘贴创意工坊简介，双引号需转义"
	"changenote" "1.0.0 initial release"
}
```

字段说明：

| 字段 | 首次上传 | 后续更新 |
| --- | --- | --- |
| `publishedfileid` | `"0"` | 已发布条目的数字 ID |
| `visibility` | `0` 公开、`1` 好友、`2` 私有、`3` 隐藏 | 同左 |
| `contentfolder` | 模组内容文件夹（含 `descriptor.mod`） | 同左 |
| `previewfile` | 预览图路径 | 同左 |
| `changenote` | 首次发布说明 | 本次更新说明 |

执行：

```text
steamcmd +login <Steam账号> +workshop_build_item "C:\完整路径\workshop_build_item.vdf" +quit
```

注意事项：

- 首次上传后，从 SteamCMD 输出或创意工坊 URL 获取数字 ID，写入 VDF 的 `publishedfileid`，否则下次会新建条目。
- `contentfolder` 和 `previewfile` 建议使用纯 ASCII 路径；Windows 用户名含中文或项目路径含中文时，SteamCMD 可能无法读取。可把预览图复制到 `Documents\...\mod\OttomanEyaletExpansion\thumbnail.png` 后再引用。
- 描述中的双引号需要转义；较长的中文描述建议直接用启动器上传，更不容易出错。
- SteamCMD 登录可能需要 Steam Guard 验证码。

---

## 7. 首次上传与后续更新的区别（速查）

| 项目 | 首次上传 | 后续更新 |
| --- | --- | --- |
| 创意工坊条目 | 不存在，自动创建 | 已存在，更新原条目 |
| ID 字段 | 不填；或 SteamCMD 填 `"0"` | `.mod` 填 `remote_file_id`；SteamCMD 填 `publishedfileid` |
| 法律协议 | 需要同意 | 不需要 |
| 标题/描述/预览图 | 上传时填写 | 网页端可改，也可随上传更新 |
| 重复风险 | 无 | 缺少 ID 会生成重复条目 |
| 版本号 | 初始 `1.0.0` | 递增并在 changenote 说明 |

---

## 8. 发布后自检

1. 用另一个 Steam 账号或退出登录状态打开创意工坊页面，确认可见性符合预期。
2. 订阅条目，让 Steam 下载到 `workshop/content/281990/<id>/`。
3. 在启动器中启用模组，进入游戏确认：
   - 未占领目标 TAG 首府时，对应决议不显示；占领首府后才出现；
   - 首次点击触发“创建XX行省”，整个 Area 的合格省份被移交；
   - 行省已存在时再次点击触发“划分XX行省行政区”，治下合格省份全部移交；
   - 中文在 EU4DLL 双字节补丁下正常显示。
4. 若发现问题，修正后递增版本号并重复第 5 节更新流程。
