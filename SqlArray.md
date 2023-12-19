# SqlArray 結構

`SqlArray` 是一個用於 Microsoft SQL Server 的自定義型別，它提供了一種操作數組的方式，並且支援 SQL Server 的操作。

## 特性

- `Serializable`: 表明此類型可序列化。
- `SqlUserDefinedType`: 標記為 SQL Server 使用者自定義類型。

## 屬性

- `Data`: 存儲 double 型數組的屬性。
- `IsNull`: 標記結構是否為 null 的屬性。
- `Length`: 返回數組長度的屬性。
- `LongLength`: 返回數組長度的長整型版本。
- `Rank`: 返回數組的維度。

## 方法

- `Add`: 將兩個 `SqlArray` 實例的元素逐一相加。
- `Subtract`: 將兩個 `SqlArray` 實例的元素逐一相減。
- `Multiply`: 將兩個 `SqlArray` 實例的元素逐一相乘。
- `Divide`: 將兩個 `SqlArray` 實例的元素逐一相除。
- `Dot`: 計算兩個 `SqlArray` 實例的點積。
- `Negate`: 對 `SqlArray` 實例的每個元素取反。
- `Square`: 對 `SqlArray` 實例的每個元素求平方。
- `Sqrt`: 對 `SqlArray` 實例的每個元素求平方根。
- `Abs`: 對 `SqlArray` 實例的每個元素取絕對值。
- `Exp`: 對 `SqlArray` 實例的每個元素求 e 的指數。
- `Log`: 對 `SqlArray` 實例的每個元素求自然對數。
- `Log10`: 對 `SqlArray` 實例的每個元素求底數為 10 的對數。
- `Pow`: 對 `SqlArray` 實例的每個元素進行指定次方運算。
- `Clip`: 對 `SqlArray` 實例的每個元素進行裁剪，使其值位於指定的最小值和最大值之間。
- `L2Norm`: 計算 `SqlArray` 實例的 L2 范數（歐幾里得長度）。
- `ArgMax`: 返回 `SqlArray` 實例中最大元素的索引。
- `ArgMin`: 返回 `SqlArray` 實例中最小元素的索引。
- `Concate`: 將多個 `SqlArray` 實例串接成一個新的實例。
- `Parse`: 從 `SqlString` 解析出一個 `SqlArray` 實例。
- `ToString`: 將 `SqlArray` 實例轉換為其字符串表示形式。
- `Read`: 從二進制流讀取 `SqlArray` 實例。
- `Write`: 將 `SqlArray` 實例寫入二進制流。
- `Deserialize`: 從 `SqlBytes` 反序列化 `SqlArray` 實例。
- `Serialize`: 將 `SqlArray` 實例序列化為 `SqlBytes`。


## 建構子

- `SqlArray(double[])`: 通過一個 double 型數組創建一個 `SqlArray` 實例。
- `SqlArray(bool)`: 創建一個指定 null 狀態的 `SqlArray` 實例。

## 類型轉換

- 從 `SqlString` 到 `SqlArray`。
- 從 `string` 到 `SqlArray`。
- 從 `SqlArray` 到 `string`。

## 使用示例

### 創建和操作

```sql
Declare @array1 SqlArray
set @array1=SqlArray::Parse('1,2,3') --解析
Declare @array2 SqlArray
set @array2=cast('4.1,5.3,6.7' as SqlArray) --轉型

--轉字串以及點積
select @array1,@array1.ToString(),SqlArray::Dot(@array1,@array2)

```


