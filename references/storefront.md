# 门头系统与色值

## 门头构成（自下而上）

1. **基层/龙骨**：方管/角钢骨架，决定平整与承重。
2. **底板（立面材料）**：铝塑板（性价比主力）、铝单板（中高端/异形）、铝长城板/波浪板（自带肌理，不用再做造型层）、不锈钢板、木纹类（户外慎用实木）。
3. **字**：发光字选型见 channel-letters.md；白天看字壳材质，晚上看光型（正发光/背发光/通体）。
4. **光**：字内光源 + 可选立面洗墙灯带/灯管轮廓（见 lighting.md）。
5. **辅助面**：玻璃贴（单透/磨砂，见 print-films.md）、橱窗软膜灯箱。

## 底板选型一句话

- 预算型连锁：4mm 铝塑板（21 丝以上铝皮、氟碳）+ 无边字。
- 质感型：铝单板折边盒 + 不锈钢包边字/背发光字。
- 肌理型：铝长城板或波浪板通铺 + mini 字/背发光字（板已抢眼，字要收）。
- 餐饮夜市型：深色底板 + 树脂字或超级字 + 暖光 3000K。

## 色值桥接：RAL Classic（喷涂行业通用沟通口径）

铝单板、铝型材、长城板氟碳/粉末喷涂普遍按 **RAL 标准色卡**对色；RAL 官方只给实物色卡，下表 HEX 为公开数据集的屏幕近似值（由 CIELAB 换算），**只用于效果图与沟通，不可直接当调漆依据**，定版必须看实物色卡/样板。

| RAL | 英文名 | 中文习惯叫法 | HEX（近似） | 常见用途 |
|---|---|---|---|---|
| 9010 | Pure white | 纯白 | #F7F9EF | 底板白、字壳白 |
| 9016 | Traffic white | 交通白 | #F7FBF5 | 亮面白 |
| 9005* | Jet black | 墨黑 | 未核到（见缺口） | 黑底板 |
| 7016 | Anthracite grey | 炭灰 | #373F43 | 深灰底板、现代风门头 |
| 7004 | Signal grey | 信号灰 | #969992 | 浅灰立面 |
| 3020 | Traffic red | 交通红 | #C1121C | 门头正红（铝单板最常用红） |
| 3000 | Flame red | 火焰红 | #AF2B1E | 偏暗正红 |
| 1023 | Traffic yellow | 交通黄 | #FAD201 | 黄色底板/点缀 |
| 1003 | Signal yellow | 信号黄 | #E5BE01 | 金黄点缀 |
| 2004 | Pure orange | 纯橙 | #F44611 | 橙色品牌色 |
| 5015 | Sky blue | 天蓝 | #2874B2 | 蓝色底板 |
| 5002 | Ultramarine blue | 群青 | #00387A | 深蓝（电信蓝近似沟通色） |

*RAL 9005 本轮未取到带数值的公开页面原文，暂缺，见交付说明缺口清单。

数据源（GitHub 色值数据集与换算工具，只读参考、未运行其代码）：
- GitHub fundevogel/we-love-colors（RAL/Pantone 等色卡数据，面向 Scribus/GIMP/Inkscape 等）：https://github.com/fundevogel/we-love-colors
- GitHub k37z3r/ral-tones-to-css（RAL 色调 HEX/RGB/Lab 数据）：https://github.com/k37z3r/ral-tones-to-css
- GitHub pixelbrackets/ral-color-chart（RAL Classic 静态色表）：https://github.com/pixelbrackets/ral-color-chart
- 数值交叉核对：https://www.toolsvictory.com/design/color-tools/ral-to-hex-converter ；https://convertingcolors.com/list/ral.html ；https://www.arkitecna.com/arkicolors

## 厂家色卡的现实（重要）

- 铝塑板、长城板厂家色卡只有颜色名+实物样板，**不公开 HEX/RAL 对照**；同名色（如「香槟金」「电信蓝」）跨厂不一致。
- 正确流程：效果图阶段用 RAL 近似色沟通 → 下单前拿实物色卡/样板对色 → 同批备足防色差。
- 金属色（拉丝金银、镜面、香槟金）屏幕无法准确呈现，生图只能给氛围，定色必须看样板。
