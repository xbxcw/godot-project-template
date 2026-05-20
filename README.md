# Godot Project Template

这是一个标准的 Godot 4.x 项目模板，遵循 Godot 官方推荐的项目结构规范。

## 项目结构

```
godot-project-template/
├── assets/                          # 所有游戏资源文件
│   ├── audio/                       # 音频文件
│   │   ├── music/                   # 背景音乐 (BGM)
│   │   │   └── 存放 .mp3, .ogg, .wav 格式的背景音乐
│   │   └── sfx/                     # 音效 (Sound Effects)
│   │       └── 存放 .wav, .ogg 格式的短音效
│   ├── fonts/                       # 字体文件
│   │   └── 存放 .ttf, .otf 字体文件
│   ├── images/                      # 图片资源
│   │   ├── backgrounds/             # 背景图片
│   │   │   └── 存放场景背景、地图背景等
│   │   └── ui/                      # UI 图片
│   │       └── 存放按钮、面板、图标等 UI 元素
│   ├── sprites/                     # 精灵图（游戏对象）
│   │   ├── characters/              # 角色精灵图
│   │   │   └── 存放玩家、NPC 的角色图片
│   │   ├── items/                   # 物品精灵图
│   │   │   └── 存放道具、装备、收集品图片
│   │   └── effects/                 # 特效精灵图
│   │       └── 存放粒子效果、动画帧等
│   ├── 3d/                          # 3D 资源（如使用 3D）
│   │   ├── models/                  # 3D 模型
│   │   │   └── 存放 .gltf, .obj, .fbx 模型文件
│   │   └── materials/               # 3D 材质
│   │       └── 存放 .material, .tres 材质文件
│   ├── animations/                  # 动画资源
│   │   └── 存放 .anim, 动画库文件
│   ├── shaders/                     # 着色器
│   │   └── 存放 .gdshader, .shader 着色器文件
│   └── tilesets/                    # 瓦片集
│       └── 存放 .tres, .png 瓦片集资源
│
├── scenes/                          # 所有场景文件 (.tscn)
│   ├── characters/                  # 角色场景
│   │   └── 存放玩家角色、NPC 场景
│   ├── enemies/                     # 敌人场景
│   │   └── 存放各种敌人的场景
│   ├── items/                       # 物品场景
│   │   └── 存放可交互物品、道具场景
│   ├── levels/                      # 关卡场景
│   │   └── 存放游戏关卡、地图场景
│   ├── ui/                          # UI 场景
│   │   └── 存放菜单、HUD、弹窗等 UI 场景
│   ├── effects/                     # 特效场景
│   │   └── 存放粒子效果、动画场景
│   └── main.tscn                    # 游戏主场景（入口）
│
├── scripts/                         # 所有脚本文件 (.gd)
│   ├── autoload/                    # 自动加载脚本（单例模式）
│   │   ├── game_manager.gd          # 游戏状态管理
│   │   ├── audio_manager.gd         # 音频管理
│   │   └── scene_manager.gd         # 场景切换管理
│   ├── characters/                  # 角色脚本
│   │   └── 存放角色控制、行为脚本
│   ├── enemies/                     # 敌人脚本
│   │   └── 存放敌人 AI、行为脚本
│   ├── items/                       # 物品脚本
│   │   └── 存放物品交互、效果脚本
│   ├── ui/                          # UI 脚本
│   │   └── 存放 UI 控制、菜单脚本
│   ├── utils/                       # 工具脚本
│   │   └── 存放通用工具类、辅助函数
│   └── main.gd                      # 主场景脚本
│
├── resources/                       # 资源文件 (.tres)
│   ├── materials/                   # 材质资源
│   │   └── 存放 .tres 材质文件
│   ├── themes/                      # 主题资源
│   │   └── 存放 UI 主题 .tres 文件
│   └── tilesets/                    # 瓦片集资源
│       └── 存放 .tres 瓦片集配置
│
├── addons/                          # 插件文件夹
│   └── 存放从 Asset Library 下载的插件
│
├── docs/                            # 文档文件夹
│   └── 存放设计文档、API 文档等
│
├── export/                          # 导出文件夹
│   └── 存放导出的游戏可执行文件
│
├── .godot/                          # Godot 自动生成的缓存文件
│   └── （不需要手动管理，已加入 .gitignore）
│
├── project.godot                    # 项目配置文件（核心）
├── default_bus_layout.tres          # 音频总线配置
├── icon.svg                         # 项目图标
├── .gitignore                       # Git 忽略文件
└── README.md                        # 项目说明文档
```

## 文件夹用途详解

### assets/ - 资源文件夹
存放所有游戏资源，按类型细分：
- **audio/**: 所有音频文件，分为 music（长音乐）和 sfx（短音效）
- **fonts/**: 字体文件
- **images/**: 静态图片，分为 backgrounds（背景）和 ui（界面）
- **sprites/**: 游戏精灵图，按 characters（角色）、items（物品）、effects（特效）分类
- **3d/**: 3D 资源（如果使用 3D）
- **animations/**: 动画文件
- **shaders/**: 自定义着色器
- **tilesets/**: 2D 瓦片地图资源

### scenes/ - 场景文件夹
存放所有 `.tscn` 场景文件：
- **characters/**: 角色场景（玩家、NPC）
- **enemies/**: 敌人场景
- **items/**: 物品、道具场景
- **levels/**: 关卡、地图场景
- **ui/**: 用户界面场景
- **effects/**: 视觉特效场景

### scripts/ - 脚本文件夹
存放所有 `.gd` 脚本文件：
- **autoload/**: 自动加载的全局脚本（单例）
- **characters/**: 角色相关脚本
- **enemies/**: 敌人 AI 脚本
- **items/**: 物品交互脚本
- **ui/**: UI 控制脚本
- **utils/**: 工具类、辅助函数

### resources/ - 资源文件夹
存放可复用的 `.tres` 资源文件：
- **materials/**: 材质配置
- **themes/**: UI 主题配置
- **tilesets/**: 瓦片集配置

### addons/ - 插件文件夹
从 Godot Asset Library 下载的插件存放于此。

### docs/ - 文档文件夹
存放项目相关文档：
- 游戏设计文档 (GDD)
- API 文档
- 开发笔记

### export/ - 导出文件夹
存放导出的游戏文件（Windows、Mac、Linux、Web、Mobile 等）。

## 命名规范建议

### 文件命名
- 使用小写字母
- 单词之间用下划线连接
- 场景文件: `player.tscn`, `main_menu.tscn`
- 脚本文件: `player.gd`, `main_menu.gd`
- 资源文件: `player_sprite.png`, `jump_sound.wav`

### 节点命名
- 使用 PascalCase
- 例如: `Player`, `MainMenu`, `GameManager`

## 使用说明

1. **启动项目**: 在 Godot 4.x 中打开 `project.godot` 文件
2. **主场景**: 入口场景为 `scenes/main.tscn`
3. **全局脚本**: 在 `project.godot` 的 Autoload 标签页中配置
4. **添加资源**: 将资源文件放入对应的 `assets/` 子文件夹
5. **创建场景**: 在 `scenes/` 的对应子文件夹中创建 `.tscn` 文件
6. **编写脚本**: 在 `scripts/` 的对应子文件夹中创建 `.gd` 文件

## 自动加载脚本 (Autoload)

本项目已配置以下全局单例：

1. **GameManager** (`scripts/autoload/game_manager.gd`)
   - 游戏状态管理 (MENU, PLAYING, PAUSED, GAME_OVER)
   - 分数管理
   - 游戏暂停/恢复

2. **AudioManager** (`scripts/autoload/audio_manager.gd`)
   - 背景音乐播放
   - 音效播放
   - 音量控制

## 输入映射

预设的输入动作：
- `move_left` / `move_right` / `move_up` / `move_down` - 移动 (WASD / 方向键)
- `action_jump` - 跳跃 (空格键)
- `action_attack` - 攻击 (鼠标左键 / J键)

## 物理层

2D/3D 物理层预设：
- Layer 1: World (世界)
- Layer 2: Player (玩家)
- Layer 3: Enemies (敌人)
- Layer 4: Items (物品)
- Layer 5: Projectiles (投射物)

## 版本控制

项目已配置 `.gitignore` 文件，会自动忽略：
- `.godot/` - Godot 生成的缓存文件
- `export.cfg` 和 `export_presets.cfg` - 导出配置（可能包含敏感信息）
- 系统临时文件

## 许可证

此模板可自由使用和修改。
