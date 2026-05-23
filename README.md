# JeriStore

[JeriBot](https://github.com/PYLinTech/JeriBot) 官方商店仓库，提供人格、技能、记忆和工具扩展包。

## 目录结构

```
JeriStore/
├── Personalities/          # 人格包
│   ├── List.json           # 人格列表索引
│   └── {uploader}/         # 上传者目录
│       ├── {id}.zip        # 包文件
│       └── {id}.ico        # 列表图标
├── Skills/                 # 技能包
│   ├── List.json
│   └── ...
├── Memories/               # 记忆包
│   ├── List.json
│   └── ...
└── Tools/                  # 工具包
    ├── List.json
    └── ...
```

## List.json 格式

每个分类目录下的 `List.json` 包含该分类的所有可用包。`zip` 和 `icon` 是商店前端展示与安装所需字段：

```json
{
  "type": "personality",
  "packages": [
    {
      "id": "default",
      "uploader": "PYLinTech",
      "name": "默认人格",
      "description": "简短描述",
      "version": "1.0.0",
      "update_time": 1747728000000,
      "zip": "Personalities/PYLinTech/default.zip",
      "icon": "Personalities/PYLinTech/default.ico",
      "md5": "9a2292dc1ba0b118d68863d78140be98"
    }
  ]
}
```

字段说明：

- `id`: 包唯一标识，全商店内保持唯一。
- `uploader`: 上传者标识。
- `zip`: ZIP 下载地址，支持相对于源根目录的路径，也支持 `http://` 或 `https://` 绝对地址。
- `icon`: 列表图标，支持相对于源根目录的路径、`http(s)` 地址或 base64/data URL。
- `md5`: ZIP 文件 MD5，十六进制。

注意：
- 请勿在字段当中填写诸如`..`等非法路径，程序已作校验处理。

## ZIP 包结构

每个 `.zip` 包必须包含：

1. `manifest.json` — 包元数据
2. `favicon.ico` — 安装后本地图标
3. 数据文件 — 实际内容文件，在 `manifest.json` 的 `load` 数组中声明

### manifest.json 格式

```json
{
  "type": "personality",
  "id": "default",
  "uploader": "PYLinTech",
  "name": "默认人格",
  "description": "详细描述",
  "version": "1.0.0",
  "update_time": 1747728000000,
  "load": ["data/default.json"]
}
```

- `type`: 包类型，支持 `personality`、`skill`、`memory`、`tool`
- `id`: 包唯一标识符
- `uploader`: 上传者标识
- `name`: 显示名称
- `description`: 详细说明
- `version`: 语义化版本号
- `update_time`: 更新时间戳，单位毫秒
- `load`: 需要加载的文件列表，相对于 ZIP 根目录

## 添加新包

1. 准备包内容文件、`favicon.ico` 和 `manifest.json`
2. 打包为 `.zip`，文件必须位于 ZIP 根目录，不要再套一层文件夹
3. 计算 ZIP 的 MD5
4. 将 `.zip` 和列表图标放入 `{Type}/{uploader}/` 目录
5. 更新对应分类的 `List.json`，填写 `zip`、`icon` 和 `md5`

## 商店源配置

JeriBot 默认配置两个源：

- **国内源**: `https://raw.giteeusercontent.com/PYLinTech/JeriStore/raw/main/`
- **国际源**: `https://raw.githubusercontent.com/PYLinTech/JeriStore/main/`

用户也可以配置自定义源，其结构应与本仓库一致。

## 许可证

MIT License - 详见 [LICENSE](LICENSE)
