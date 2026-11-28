# DML-6｜JSONB：飲料客製化這種「每筆都不一樣」的資料

> 💻 DBeaver（資料庫：`cafe_db`）｜ 🎯 學完你會：存 JSON、取值、用條件查詢，也知道什麼時候不該用

> [!TIP]
> **📥 本章範例檔下載**：本章**不需要下載檔案**，SQL 都在講義裡，切換到 `cafe_db` 跟著執行即可。還沒有 `cafe_db`？先做 [DDL-1 建立資料庫](./1建立資料庫.md)。

## 🎬 情境

點飲料時，每杯的要求都不同：

- 拿鐵：半糖、微冰、換燕麥奶、自備環保杯
- 美式：無糖、正常冰
- 黑糖拿鐵：全糖、熱的、加肉桂粉和雙倍濃縮

如果每種要求都開一個欄位，表會多出幾十個幾乎都是空的欄位。這種**每筆內容都不同**的資料，適合放進 `JSONB` 欄位。

![開一堆欄位還是用一個 JSONB 欄位](./images/jsonb_vs_columns.svg)

## 1. JSON 長什麼樣？

就是一組「名稱：內容」：

```json
{"sugar": "半糖", "ice": "微冰", "bring_cup": true}
```

PostgreSQL 有兩種型別：**選 `JSONB` 就對了**。

| 型別 | 儲存方式 | 查詢速度 | 建議 |
|---|---|---|---|
| `JSON` | 原文照存 | 較慢 | 只想原樣保留內容時才用 |
| `JSONB` | 轉成二進位 | 快，還可建索引 | **一般都用這個** |

## 2. 建表與寫入

```sql
CREATE TABLE coffee_orders (
    order_id      SERIAL PRIMARY KEY,
    item_name     VARCHAR(50) NOT NULL,
    base_price    INT NOT NULL,
    customization JSONB
);

INSERT INTO coffee_orders (item_name, base_price, customization) VALUES
('經典拿鐵', 95,  '{"sugar": "半糖", "ice": "微冰", "milk": "燕麥奶", "bring_cup": true}'),
('美式咖啡', 70,  '{"sugar": "無糖", "ice": "正常冰", "bring_cup": false}'),
('黑糖拿鐵', 135, '{"sugar": "全糖", "ice": "熱", "toppings": ["肉桂粉", "雙倍濃縮"], "bring_cup": true}');
```

## 3. 取值：-> 和 ->>

先記住一句話：**`->` 拿出來的還是 JSON；`->>` 拿出來的是一般文字。**

把 JSON 想成一個**分格便當盒**，每一格都貼了標籤（`sugar`、`ice`、`milk`…）：

- `->'sugar'`（一個箭頭）：把 `sugar` 那一格**連盒子一起**拿出來。拿到的還是 JSON，所以會看到雙引號：`"半糖"`。
- `->>'sugar'`（兩個箭頭）：把格子裡的菜**倒出來**，只剩內容本身，是一般文字：`半糖`。

| 寫法 | 讀作 | 拿到什麼 | 資料型別 | 經典拿鐵的結果 |
|---|---|---|---|---|
| `customization->'sugar'` | 一個箭頭 | 還是 JSON（連盒子） | `jsonb` | `"半糖"`（有雙引號） |
| `customization->>'sugar'` | 兩個箭頭 | 一般文字（倒出來） | `text` | `半糖`（沒有雙引號） |

![JSONB 的 -> 與 ->> 取值差異](./images/jsonb_arrows.svg)

親眼看看差別，`pg_typeof()` 會告訴你拿到的是什麼型別：

```sql
SELECT
    item_name,
    customization->'sugar'             AS 一個箭頭,
    pg_typeof(customization->'sugar')  AS 一個箭頭的型別,
    customization->>'sugar'            AS 兩個箭頭,
    pg_typeof(customization->>'sugar') AS 兩個箭頭的型別
FROM coffee_orders;
```

**執行結果**

| item_name | 一個箭頭 | 一個箭頭的型別 | 兩個箭頭 | 兩個箭頭的型別 |
|---|---|---|---|---|
| 經典拿鐵 | "半糖" | jsonb | 半糖 | text |
| 美式咖啡 | "無糖" | jsonb | 無糖 | text |
| 黑糖拿鐵 | "全糖" | jsonb | 全糖 | text |

> [!TIP]
> **看雙引號就知道**：結果有雙引號 `"…"`，代表它還是 JSON；沒有雙引號，才是一般文字。

### 差別在哪裡會出問題？

**情況 1：拿來比較，要用兩個箭頭 `->>`**

「哪些訂單是半糖？」

```sql
-- ✅ 兩個箭頭：文字 = 文字
SELECT item_name
FROM coffee_orders
WHERE customization->>'sugar' = '半糖';
```

**執行結果**

| item_name |
|---|
| 經典拿鐵 |

```sql
-- ❌ 一個箭頭：JSON = 文字
SELECT item_name
FROM coffee_orders
WHERE customization->'sugar' = '半糖';
```

> 🛑 **資料庫回應**：`invalid input syntax for type json`

左邊是 JSON，資料庫就想把右邊的 `'半糖'` 也當成 JSON 來讀。但 JSON 裡的文字一定要包雙引號，`半糖` 沒有，所以讀不懂、直接報錯。

**情況 2：還要往裡面拿，中間要用一個箭頭 `->`**

黑糖拿鐵的 `toppings` 是一個清單 `["肉桂粉", "雙倍濃縮"]`。想拿出第一個加料：

```sql
-- ✅ 先用 -> 拿到清單（還是 JSON，可以繼續往裡拿），最後一層才用 ->> 倒出文字
SELECT customization->'toppings'->>0 AS 第一個加料
FROM coffee_orders
WHERE item_name = '黑糖拿鐵';
```

**執行結果**

| 第一個加料 |
|---|
| 肉桂粉 |

`0` 代表清單的第 1 個，電腦從 0 開始數。

```sql
-- ❌ 第一層就用 ->>：已經倒出來變成文字，就不能再往裡拿
SELECT customization->>'toppings'->>0
FROM coffee_orders
WHERE item_name = '黑糖拿鐵';
```

> 🛑 **資料庫回應**：`operator does not exist: text ->> integer`

**口訣：要再往裡拿，用一個箭頭；拿到最後要用了，用兩個箭頭。**

| 你要做什麼 | 用哪個 |
|---|---|
| 顯示在報表上、拿來比較（`=`、`LIKE`）、轉型（`::BOOLEAN`、`::INT`） | `->>` 兩個箭頭 |
| 還要往裡面一層一層拿 | `->` 一個箭頭，最後一層再換成 `->>` |

### 名稱不存在，會得到 NULL

美式咖啡和黑糖拿鐵都沒有 `milk` 這一格：

```sql
SELECT item_name, customization->>'milk' AS 換奶
FROM coffee_orders;
```

**執行結果**

| item_name | 換奶 |
|---|---|
| 經典拿鐵 | 燕麥奶 |
| 美式咖啡 | *NULL* |
| 黑糖拿鐵 | *NULL* |

沒有 `milk` 的那幾筆顯示 `NULL`，不會報錯。

## 4. 用 JSON 內容當條件

**自備環保杯的訂單**，可以折 5 元。`->>` 取出來是文字，要用 `::BOOLEAN` 轉型：

```sql
SELECT item_name, base_price - 5 AS 折扣後
FROM coffee_orders
WHERE (customization->>'bring_cup')::BOOLEAN = true;
```

**執行結果**

| item_name | 折扣後 |
|---|---:|
| 經典拿鐵 | 90 |
| 黑糖拿鐵 | 130 |

**有加料的訂單**：`?` 用來檢查某個名稱是否存在：

```sql
SELECT item_name, customization->'toppings' AS 加料
FROM coffee_orders
WHERE customization ? 'toppings';
```

**執行結果**

| item_name | 加料 |
|---|---|
| 黑糖拿鐵 | `["肉桂粉", "雙倍濃縮"]` |

## 5. 修改 JSON 裡的一個值

顧客改成去冰。`jsonb_set` 可以只改其中一項：

```sql
UPDATE coffee_orders
SET customization = jsonb_set(customization, '{ice}', '"去冰"')
WHERE order_id = 1
RETURNING customization->>'ice' AS 冰塊;
```

**執行結果**

| 冰塊 |
|---|
| 去冰 |

新值要寫成 JSON 格式，所以文字外面是 `'"去冰"'`，單引號裡面還有雙引號。

## 6. 什麼時候不該用 JSONB？

| 情況 | 建議 |
|---|---|
| 每筆都有，而且常拿來篩選或計算（金額、日期） | ❌ 開正常欄位 |
| 要和其他表關聯 | ❌ 開正常欄位加外來鍵 |
| 內容不固定，每筆差很多（客製備註、設定值） | ✅ 用 `JSONB` |

> [!TIP]
> 不確定時，先用正常欄位。JSONB 是處理例外情況的工具，不是用來偷懶省略資料表設計的。

## ⚠️ 常見卡關

| 問題 | 原因 | 怎麼解 |
|---|---|---|
| `invalid input syntax for type json` | JSON 裡用了單引號，或多了逗號 | JSON 內部一律雙引號，外層才用單引號 |
| `operator does not exist: text > integer` | `->>` 取出來是文字 | 加上轉型，如 `(x->>'qty')::INT` |
| `invalid input syntax for type json` | 用了 `->`（一個箭頭）去和文字比較 | 改用 `->>`（兩個箭頭） |
| DBeaver 把 `?` 當成參數 | 工具把 `?` 當佔位符 | 改用 `jsonb_exists(customization, 'toppings')` |

## ✍️ 動手練

**第 1 題**：查出所有「無糖」的訂單品名。

<details>
<summary>看答案</summary>

```sql
SELECT item_name
FROM coffee_orders
WHERE customization->>'sugar' = '無糖';
```

**執行結果**

| item_name |
|---|
| 美式咖啡 |

</details>

**第 2 題**：統計自備環保杯的杯數和總杯數。

<details>
<summary>看答案</summary>

```sql
SELECT
    COUNT(*) FILTER (WHERE (customization->>'bring_cup')::BOOLEAN) AS 自備杯數,
    COUNT(*) AS 總杯數
FROM coffee_orders;
```

**執行結果**

| 自備杯數 | 總杯數 |
|---:|---:|
| 2 | 3 |

`FILTER` 的意思是「只算符合條件的」。

</details>

## 🤖 問 AI 助教

> 我們要記錄設備的規格，筆電有 CPU 和記憶體，投影機有流明和解析度，規格差很多。請分析這適不適合用 JSONB，並比較另外開欄位的做法，給我建表語法讓我自己執行。

> 🎉 **DML 全部完成！** 休息一下。接著要學把 Excel 拆成多張表的思維。

## 🚀 接著做實戰專案

學完 JSONB，可以處理每一列欄位都不一樣的 Excel。

👉 **[實戰專案 2：IT 設備規格表](../app_projects/excel2_devices/README.md)**：把滿是空白欄位的設備清單，整理成一個規格欄位，再用 SQL 查詢和升級。

---

| 上一步 | 目錄 | 下一步 |
|:---|:---:|---:|
| [⬅️ DML-5 JOIN](./JOIN.md) | [🏠 第 4 章目錄](./README.md) | [觀念：Excel 到正規化 ➡️](./../範例資料庫/從Excel到關聯資料庫_正規化.md) |
