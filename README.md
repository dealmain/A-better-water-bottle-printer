# 6000ml 桶装水打印（大肥鱼版）

给《深空当铺》的水瓶打印机（Bottle Printer）增加第四个打印按钮。

## 功能

- 新增按钮：**打印桶装水**
- 每次打印消耗 **30 kJ** 电池能量
- 输出：游戏原版 **6000ml 桶装水** 物品（`water_jug`，使用 `Items/water_container4` 的 `xl` 模型；空瓶，可在饮水处灌装）
- 需要打印机电池槽里有电、输出格有空位

## 使用

1. 在releases分栏点击“ 桶装水打印，下载A_better_water_bottle_printer.zip ”<img width="1256" height="462" alt="154d85ab27f1393073b7cef9dc5a4023" src="https://github.com/user-attachments/assets/80cb64ef-f907-44c4-a9d8-2a84ea3969b3" />

2. 下载Assets分栏里的第一个文件A_better_water_bottle_printer.zip<img width="1251" height="527" alt="b4579e9d3185a22451436a38037079d2" src="https://github.com/user-attachments/assets/c4035aa9-a032-4749-b685-b80b5fc2b875" />

3. 如下图所示打开本地文件<img width="1146" height="655" alt="image" src="https://github.com/user-attachments/assets/7a869a31-cb1d-4aae-a59a-047eac6a4aed" />
4. 打开Mods文件夹，将A_better_water_bottle_printer.zip解压在此处，解压后的文件应当是这样的<img width="533" height="89" alt="image" src="https://github.com/user-attachments/assets/406e07c2-8a23-4e0d-a448-d36d441ce1f9" />



1. 启动游戏，在「模组」菜单启用 **6000ml 桶装水打印（大肥鱼版）**，按提示“审核并启用”，然后重启游戏。
2. 打开任意一台水瓶打印机，把电池放进电池槽。
3. 点击控制栏最下面的「打印 6000ml 桶装水」。
4. 输出格会出现一个 6000ml 桶装水瓶，拿去饮水处灌满即可。

## 注意

- 打印出来的是**空瓶**，和原版小/中/大水瓶一致，需要自己灌水。
- 如果存档里还有本模组打印的瓶子，卸载模组前请先处理掉，否则会变成“未知物品”。
- 电池电量不足 30 kJ 时按钮不会生效（和原版按钮行为一致）。

## 实现方式

- Harmony Postfix 挂在 `MachineBottlePrinter.BottlePrinter()` 上，向打印机控制面板的 `MachineryStack` 追加一个 `MachineryButton`。
- 不再自制物品，直接生成游戏原版 `water_jug`（6000ml 桶装水，`Items/water_container4` 的 `xl` 模型）。
- 旧版本打印的 `bottle_6000ml` 会在加载时映射到 `water_jug`，避免旧存档出现未知物品。
- 打印逻辑复刻原版 `TryPrint`：检查电池 → 扣 30 kJ → 检查输出格 → 放入桶装水。
