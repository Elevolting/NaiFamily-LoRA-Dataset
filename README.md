# 奶家人（奶龙生物群系）LoRA 训练集 · NaiFamily LoRA Dataset

本仓库收录 **「奶家人 / 奶龙生物群系」20 个角色与生态概念** 的标准化 LoRA 图像训练集。全集经过多轮去重（SHA-256 + 感知哈希/特征聚类）、清晰度与字幕水印筛查、三视图造型对照及人工全量目视复核，统一按连续编号整理归档。

> **仓库结构说明**：为保持 Git 仓库轻量化与高速访问，本仓库正文提供 **20 个角色的四格三视图（`turnarounds/`）** 与 **每角色 25 张代表性样图（`samples/`，共 500 张）** 供在线预览；**完整无损原图与 `.txt` 标注按角色打包为 20 个独立 ZIP**，请前往 [Releases (`v1.0`)](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/tag/v1.0) 按需下载。

---

## 一、数据集总览

- **涵盖角色**：20 个（`01_奶龙` ~ `20_野生狗奶`）
- **完整体量**：**4,533 张图片**（原图无损 PNG/JPG）+ **704 个配对 `.txt` 文本标注**，合计 **5,237 个文件（3.57 GB）**
- **在线样图**：20 角色 × 25 张 = **500 张**（`samples/`）
- **子集分层规范**：
  - **核心大图角色（`01_奶龙`、`02_奶蛙`）**：分为 `完整训练集`（`_full_`）与 `精选训练集`（`_sel_`）。
  - **常规与少图角色（`03_牛来` ~ `20_野生狗奶`）**：分为 `截图训练集`（`_cap_`，视频实帧裁剪 + 单视角三视图补充）与 `AI扩充训练集`（`_ai_`，含同名 `.txt` 标注）。
- **质量控制标准**：
  - 截图均为原始视频帧无损裁剪，无截屏二次压缩；
  - 经过精确去重、连帧聚类去重、字幕/大黑边/糊帧/非目标角色剔除；
  - 所有配对 `.txt` 标注与图片文件名严格一一对应，零孤立标注、零损坏文件。

---

## 二、20 角色完整统计与下载索引

点击各角色的 **预览样图** 可直接在线查看 25 张代表性图片；点击 **Release 下载** 可直接获取对应角色的完整无损压缩包：

| 编号与角色 | 子集构成（图数 / TXT 数） | 完整包体积 | 预览样图 | Release 下载 (`v1.0`) |
| :--- | :--- | :---: | :---: | :---: |
| `01_奶龙` | 完整 1,907（含 48 TXT）· 精选 250 | 1,454.1 MB | [25 张样图](./samples/01_奶龙/) | [01_Nailoong.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/01_Nailoong.zip) |
| `02_奶蛙` | 完整 371（含 36 TXT）· 精选 276 | 376.6 MB | [25 张样图](./samples/02_奶蛙/) | [02_Naiwa.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/02_Naiwa.zip) |
| `03_牛来` | 截图 131 | 106.2 MB | [25 张样图](./samples/03_牛来/) | [03_Niulai.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/03_Niulai.zip) |
| `04_奶鼠` | 截图 130 · AI扩充 36（36 TXT） | 128.3 MB | [25 张样图](./samples/04_奶鼠/) | [04_Naishu.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/04_Naishu.zip) |
| `05_肥嘟嘟` | 截图 126 · AI扩充 44（44 TXT） | 292.3 MB | [25 张样图](./samples/05_肥嘟嘟/) | [05_Feidudu.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/05_Feidudu.zip) |
| `06_奶蛋` | 截图 124 · AI扩充 36（36 TXT） | 114.0 MB | [25 张样图](./samples/06_奶蛋/) | [06_Naidan.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/06_Naidan.zip) |
| `07_奶狗` | 截图 124 · AI扩充 36（36 TXT） | 115.8 MB | [25 张样图](./samples/07_奶狗/) | [07_Naigou.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/07_Naigou.zip) |
| `08_豆奶` | 截图 118 · AI扩充 40（40 TXT） | 233.0 MB | [25 张样图](./samples/08_豆奶/) | [08_Dounai.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/08_Dounai.zip) |
| `09_小奶蛙` | 截图 83 · AI扩充 36（36 TXT） | 87.2 MB | [25 张样图](./samples/09_小奶蛙/) | [09_Xiaonaiwa.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/09_Xiaonaiwa.zip) |
| `10_奶鸡` | 截图 69 · AI扩充 36（36 TXT） | 89.7 MB | [25 张样图](./samples/10_奶鸡/) | [10_Naiji.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/10_Naiji.zip) |
| `11_西格玛奶蛙` | 截图 45 · AI扩充 36（36 TXT） | 76.8 MB | [25 张样图](./samples/11_西格玛奶蛙/) | [11_SigmaNaiwa.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/11_SigmaNaiwa.zip) |
| `12_奶鲸` | 截图 42 · AI扩充 36（36 TXT） | 100.8 MB | [25 张样图](./samples/12_奶鲸/) | [12_Naijing.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/12_Naijing.zip) |
| `13_奶茶` | 截图 30 · AI扩充 36（36 TXT） | 66.2 MB | [25 张样图](./samples/13_奶茶/) | [13_Naicha.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/13_Naicha.zip) |
| `14_奶兔` | 截图 29 · AI扩充 36（36 TXT） | 63.7 MB | [25 张样图](./samples/14_奶兔/) | [14_Naitu.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/14_Naitu.zip) |
| `15_奶瓶` | 截图 28 · AI扩充 36（36 TXT） | 58.6 MB | [25 张样图](./samples/15_奶瓶/) | [15_Naiping.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/15_Naiping.zip) |
| `16_奶猫` | 截图 18 · AI扩充 36（36 TXT） | 56.6 MB | [25 张样图](./samples/16_奶猫/) | [16_Naimao.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/16_Naimao.zip) |
| `17_奶鱼` | 截图 12 · AI扩充 36（36 TXT） | 55.8 MB | [25 张样图](./samples/17_奶鱼/) | [17_Naiyu.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/17_Naiyu.zip) |
| `18_奶鲸娘` | AI扩充 36（36 TXT） | 61.7 MB | [25 张样图](./samples/18_奶鲸娘/) | [18_NaijingNiang.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/18_NaijingNiang.zip) |
| `19_小跳奶蛙` | AI扩充 36（36 TXT） | 58.5 MB | [25 张样图](./samples/19_小跳奶蛙/) | [19_XiaotiaoNaiwa.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/19_XiaotiaoNaiwa.zip) |
| `20_野生狗奶` | AI扩充 32（32 TXT） | 63.5 MB | [25 张样图](./samples/20_野生狗奶/) | [20_YeshengGounai.zip](https://github.com/Elevolting/NaiFamily-LoRA-Dataset/releases/download/v1.0/20_YeshengGounai.zip) |

---

## 三、奶龙生物群系图鉴（三视图与生物介绍）

四格三视图统一按 **左上正面、右上侧面、左下背面、右下特写** 排列，用于训练前核对各生物核心造型特征。

> 牛来与野生狗奶四格为依据参考素材生成的 AI 白底示意图，侧面和背面细节包含推测；野生狗奶包装上的配料、营养表及其他小字为生成内容，不代表真实产品信息。

### 01. 奶龙（Nailoong）
- **定位**：奶龙生物群系的源头核心角色，也是本数据集体量最大的主角。
- **外形特征**：通体明亮暖黄色短毛/圆润 3D 恐龙体型，淡米白色椭圆大肚皮，绿色圆瞳大眼，背部至短粗尾巴排列一列小尖棘，四肢短胖、表情丰富夸张。
- **数据集**：完整训练集 1,907 张（含 48 组标注）+ 精选训练集 250 张 · [查看 25 张样图](./samples/01_奶龙/)

<img src="./turnarounds/01_奶龙_四格.jpg" width="640" alt="01_奶龙 四格三视图" />

---

### 02. 奶蛙（Naiwa）
- **定位**：奶龙二创生态中最具代表性的“奶系青蛙”主力角色。
- **外形特征**：融合奶龙的明黄配色、圆润肚皮与青蛙大眼凸眶、宽口特征，双足直立，肢体柔软且自带喜感，常见于各类“奶家杯”与二创剧情短片。
- **数据集**：完整训练集 371 张（含 36 组标注）+ 精选训练集 276 张 · [查看 25 张样图](./samples/02_奶蛙/)

<img src="./turnarounds/02_奶蛙_四格.jpg" width="640" alt="02_奶蛙 四格三视图" />

---

### 03. 牛来（Niulai）
- **定位**：奶系宇宙热门联动角色，以强喜剧张力和魔性表情著称。
- **外形特征**：金黄色短毛、双足直立的胖壮 3D 公牛造型，头顶一对灰黑色弯角与双侧尖耳，白色宽大鼻梁与厚唇，四肢末端为深色牛蹄。
- **数据集**：截图训练集 131 张（含全身与多角度镜头） · [查看 25 张样图](./samples/03_牛来/)

<img src="./turnarounds/03_牛来_四格.jpg" width="640" alt="03_牛来 AI 白底四格参考" />

---

### 04. 奶鼠（Naishu）
- **定位**：奶家族高活跃度“鼠化”成员。
- **外形特征**：圆滚滚暖黄色鼠身配浅米色肚皮，头顶一对圆大招风鼠耳，圆溜溜大眼配突出门牙/小胡须特征，身后带细长小鼠尾。
- **数据集**：截图训练集 130 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/04_奶鼠/)

<img src="./turnarounds/04_奶鼠_四格.jpg" width="640" alt="04_奶鼠 四格三视图" />

---

### 05. 肥嘟嘟（Feidudu）
- **定位**：奶系生态热门表情包与二创常客，风格呆萌圆润。
- **外形特征**：极度圆胖的暖黄/浅奶油色调小生物，脸颊鼓胀饱满，短小四肢与憨态可掬的微表情是核心识别点。
- **数据集**：截图训练集 126 张（全部去字幕水印）+ AI扩充训练集 44 组 · [查看 25 张样图](./samples/05_肥嘟嘟/)

<img src="./turnarounds/05_肥嘟嘟_四格.jpg" width="640" alt="05_肥嘟嘟 四格三视图" />

---

### 06. 奶蛋（Naidan）
- **定位**：奶家族经典蛋形衍生角色。
- **外形特征**：整体呈光滑圆润的椭圆鸡蛋轮廓，奶黄色外壳搭配标准奶系大眼与呆萌神情，结构极简但辨识度极高。
- **数据集**：截图训练集 124 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/06_奶蛋/)

<img src="./turnarounds/06_奶蛋_四格.jpg" width="640" alt="06_奶蛋 四格三视图" />

---

### 07. 奶狗（Naigou）
- **定位**：奶家族“犬化”人气角色。
- **外形特征**：暖黄色圆润小狗身形，双侧软塌垂耳与浅色肚皮，圆眼黑鼻配憨厚嘴部，背后带短翘尾巴。
- **数据集**：截图训练集 124 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/07_奶狗/)

<img src="./turnarounds/07_奶狗_四格.jpg" width="640" alt="07_奶狗 四格三视图" />

---

### 08. 豆奶（Dounai）
- **定位**：奶系宇宙经典 3D 衍生角色（已严格剔除非标准 2D 红围巾变体）。
- **外形特征**：以 3D 质感呈现的暖黄/淡奶色圆润角色，头身比紧凑、神态乖巧，与奶龙系画风高度统一。
- **数据集**：截图训练集 118 张 + AI扩充训练集 40 组 · [查看 25 张样图](./samples/08_豆奶/)

<img src="./turnarounds/08_豆奶_四格.jpg" width="640" alt="08_豆奶 四格三视图" />

---

### 09. 小奶蛙（Xiaonaiwa）
- **定位**：奶蛙的幼体/迷你化独立变体。
- **外形特征**：体型更娇小低矮、头身比更 Q 版，**通体纯黄无白肚皮**是与成年奶蛙最核心的区分特征。
- **数据集**：截图训练集 83 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/09_小奶蛙/)

<img src="./turnarounds/09_小奶蛙_四格.jpg" width="640" alt="09_小奶蛙 四格三视图" />

---

### 10. 奶鸡（Naiji）
- **定位**：奶家族禽类衍生角色。
- **外形特征**：暖黄胖圆小鸡身躯，头顶小鸡冠、正面小尖喙、两侧短小翅膀与鸡爪，融合奶系圆眼与绒感材质。
- **数据集**：截图训练集 69 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/10_奶鸡/)

<img src="./turnarounds/10_奶鸡_四格.jpg" width="640" alt="10_奶鸡 四格三视图" />

---

### 11. 西格玛奶蛙（Sigma Naiwa）
- **定位**：奶蛙的“西格玛男神（Sigma）”雕塑感梗化变体。
- **外形特征**：在奶蛙明黄肤色与蛙眼基础上，强化了**硬朗方下巴、锐利颧骨转角、颌下折线与高冷眯眼/嘟嘴神情**，反差喜剧感拉满。
- **数据集**：截图训练集 45 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/11_西格玛奶蛙/)

<img src="./turnarounds/11_西格玛奶蛙_四格.jpg" width="640" alt="11_西格玛奶蛙 四格三视图" />

---

### 12. 奶鲸（Naijing / Nai_DS_whale）
- **定位**：融合 DeepSeek 蓝鲸形象与奶龙体型的跨界“海陆两栖”成员。
- **外形特征**：**宝蓝色/亮蓝色鲸鱼涂装**搭配浅白腹部，保留奶系圆胖直立身躯、大眼与尾鳍，识别度极高。
- **数据集**：截图训练集 42 张（含多角度实体可动手办实拍）+ AI扩充训练集 36 组 · [查看 25 张样图](./samples/12_奶鲸/)

<img src="./turnarounds/12_奶鲸_四格.jpg" width="640" alt="12_奶鲸 四格三视图" />

---

### 13. 奶茶（Naicha）
- **定位**：奶家族饮品拟人化小众成员，常出没于“奶家杯”群像剧集。
- **外形特征**：圆筒奶茶杯身造型，奶黄/浅棕茶汤色调配顶部封口盖与吸管，杯身带奶系睁眼萌脸与短小四肢。
- **数据集**：截图训练集 30 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/13_奶茶/)

<img src="./turnarounds/13_奶茶_四格.jpg" width="640" alt="13_奶茶 四格三视图" />

---

### 14. 奶兔（Naitu）
- **定位**：奶家族“兔化”成员。
- **外形特征**：奶黄色圆润身体配一对修长竖立兔耳，淡色圆肚皮与短小圆球兔尾，整体柔和软萌。
- **数据集**：截图训练集 29 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/14_奶兔/)

<img src="./turnarounds/14_奶兔_四格.jpg" width="640" alt="14_奶兔 四格三视图" />

---

### 15. 奶瓶（Naiping）
- **定位**：奶家族器物拟人化成员。
- **外形特征**：经典婴儿奶瓶轮廓，透明/乳白瓶身配奶黄色盖环与奶嘴造型，瓶身附带奶系圆眼面部与短肢。
- **数据集**：截图训练集 28 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/15_奶瓶/)

<img src="./turnarounds/15_奶瓶_四格.jpg" width="640" alt="15_奶瓶 四格三视图" />

---

### 16. 奶猫（Naimao）
- **定位**：奶家族稀有“猫化”成员（已严格排除真猫素材）。
- **外形特征**：奶黄色圆胖小猫身形，头顶一对尖三角猫耳，圆眼小猫嘴配细长弯曲猫尾。
- **数据集**：截图训练集 18 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/16_奶猫/)

<img src="./turnarounds/16_奶猫_四格.jpg" width="640" alt="16_奶猫 四格三视图" />

---

### 17. 奶鱼（Naiyu）
- **定位**：奶家族超稀有水生微角色。
- **外形特征**：横向流线型胖圆金黄小鱼，保留奶系标志性大眼与圆润肤质，两侧配小胸鳍与剪尾。
- **数据集**：截图训练集 12 张 + AI扩充训练集 36 组 · [查看 25 张样图](./samples/17_奶鱼/)

<img src="./turnarounds/17_奶鱼_四格.jpg" width="640" alt="17_奶鱼 四格三视图" />

---

### 18. 奶鲸娘（Naijing-niang）
- **定位**：奶鲸的拟人萌娘化衍生变体。
- **外形特征**：圆胖天蓝色鲸鱼娘身形，蓝色渐变大波浪长发配头顶呆毛与鱼鳍耳饰，穿戴白色蕾丝女仆头饰、蓝色蝴蝶结与带小鲸鱼刺绣的白色围裙，身后有一条双片尾鳍蓝鲸尾。
- **数据集**：AI扩充训练集 36 组（36 TXT） · [查看 25 张样图](./samples/18_奶鲸娘/)

<img src="./turnarounds/18_奶鲸娘_四格.jpg" width="640" alt="18_奶鲸娘 四格三视图" />

---

### 19. 小跳奶蛙（Xiaotiao Naiwa）
- **定位**：融合“小跳蛙”极简扁圆体态与奶系配色的衍生小生物。
- **外形特征**：圆滚滚馒头状淡黄色身躯，灰橄榄色虹膜配黑色圆瞳，极简横线小嘴与低矮四足，主打极简呆萌感。
- **数据集**：AI扩充训练集 36 组（36 TXT） · [查看 25 张样图](./samples/19_小跳奶蛙/)

<img src="./turnarounds/19_小跳奶蛙_四格.jpg" width="640" alt="19_小跳奶蛙 四格三视图" />

---

### 20. 野生狗奶（Yesheng Gounai）
- **定位**：奶龙生物群系生态中的标志性二创 meme 饮品道具（触发词参考 `yeshenggounai`）。
- **外形特征**：白底蓝框利乐砖盒装饮料，印有“粤西特供 / 野生狗奶 / 100%野生狗奶”字样与草地小黄狗、飞溅牛奶插画，适合作为生态场景与角色互动道具合训。
- **数据集**：AI扩充训练集 32 组（32 TXT） · [查看 25 张样图](./samples/20_野生狗奶/)

<img src="./turnarounds/20_野生狗奶_四格.jpg" width="640" alt="20_野生狗奶 AI 白底四格参考" />

---

## 四、目录与文件命名规范

解压任意角色 ZIP 后，内部保持统一的 2 层目录结构：

```text
<编号_角色名>/
├── 完整训练集/        # 仅 01_奶龙、02_奶蛙：<角色>_full_0001.png (+ 同名 .txt)
├── 精选训练集/        # 仅 01_奶龙、02_奶蛙：<角色>_sel_0001.png
├── 截图训练集/        # 03–17：<角色>_cap_0001.png
└── AI扩充训练集/      # 04–20：<角色>_ai_0001.png + <角色>_ai_0001.txt
```

### 训练使用建议
- **单角色快速 LoRA**：`01_奶龙`、`02_奶蛙` 推荐直接使用 `精选训练集` 起步；若需更强泛化与丰富表情，可切换至 `完整训练集`。
- **多概念合训 / 少图角色**：`04`–`17` 推荐将 `截图训练集` 与 `AI扩充训练集` 按 1:1 或按步数加权混训，以兼顾原片质感与多视角泛化；`AI扩充训练集` 已内置配对 `.txt` 标注，截图子集可按目标底模（如 NoobAI / Illustrious / Flux / Anima / MOSS）统一补标。

---

## 五、声明与许可

- **署名**：[Elevolting](https://github.com/Elevolting)。对本项目中适用 CC 协议的内容进行署名时，请使用该 GitHub 账号名并附项目链接。
- 本项目中由维护者原创且依法有权授权的标注、说明文字及资料选择与编排（以其实际享有的权利为限），采用 [CC BY-NC-SA 4.0 国际许可协议](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)：使用时应署名、仅限非商业用途，改编后共享须遵守相同许可。协议正文及适用范围见 [LICENSE](./LICENSE)。
- 视频截图、动画画面、角色形象、商标及其他第三方材料的权利归各自权利人所有，**不因本项目协议而获得授权**；使用者应自行核实来源及所需授权。AI 生成素材中的第三方角色与其他受保护元素同样遵循上述边界。
- 资源仅供学术研究、模型训练技术交流与非商业用途。项目按现状提供，不保证素材适用于所有用途或已获得所有第三方授权。
- 若权利人对项目中的材料有疑问或提出移除请求，请通过 Issue 联系，维护者将核实并处理。
