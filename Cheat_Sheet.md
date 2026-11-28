# Cheat Sheet: Python, pandas và công cụ Data Analysis / Data Engineering

> **Cách dùng:** đừng đọc từ đầu đến cuối. Bấm `Cmd+F`, gõ thứ cần tìm (ví dụ `groupby`, `to_datetime`, `merge`).
> **Cách đọc ghi chú:** dòng bắt đầu bằng `#` là lời giải thích. Dấu `=>` nghĩa là "kết quả / ý nghĩa bằng lời đời thường".
> Tên biến và tên hàm giữ tiếng Anh (như quy ước khi viết code thật), phần ghi chú trong file này viết bằng tiếng Việt để dễ nhớ.
> Học được gì mới, anh tự ghi thêm ví dụ của mình vào cuối mỗi mục.

## Mục lục
0. pandas giống Google Sheets / Excel ở đâu
1. Python cơ bản hay dùng
2. pandas: đọc, ghi, xem dữ liệu
3. pandas: chọn, lọc, sắp xếp
4. pandas: làm sạch (ô trống, trùng, kiểu dữ liệu, chữ)
5. pandas: ngày tháng
6. pandas: gộp bảng
7. pandas: groupby, agg, pivot
8. pandas: cột mới, điều kiện, đổi giá trị
9. Công thức cho project cohort / repeat purchase
10. NumPy
11. Biểu đồ: matplotlib, seaborn
12. Jupyter
13. Data engineering: ETL, kiểm tra chất lượng, logging
14. SQL cơ bản với sqlite3
15. Regex
16. File, thư mục, cấu trúc project
17. Git
18. Môi trường (venv, pip)
19. Đọc lỗi và debug
20. Quy ước đặt tên

---

## 0. pandas giống Google Sheets / Excel ở đâu

Anh đã quen Sheets nên cứ nghĩ: **pandas = Sheets nhưng viết bằng chữ, và làm được với hàng triệu dòng.**

| Trong Google Sheets | Trong pandas | Ghi nhớ nhanh |
|---|---|---|
| Một sheet (bảng) | `DataFrame` (thường đặt tên `df`) | Cả bảng |
| Một cột | `Series`, lấy bằng `df["tên_cột"]` | Một cột của bảng |
| Ô trống | `NaN` (ngày bị trống là `NaT`) | Ô chưa có dữ liệu |
| Filter (bộ lọc) | `df[df["price"] > 20]` | Giữ lại dòng thỏa điều kiện |
| Sort | `sort_values("cột")` | Sắp xếp |
| Remove duplicates | `drop_duplicates()` | Xóa dòng trùng |
| Pivot table | `groupby(...)` hoặc `pivot_table(...)` | Gom nhóm rồi tính |
| VLOOKUP / XLOOKUP | `merge(..., how="left")` | Kéo cột từ bảng khác theo khóa chung |
| Dán bảng mới nối tiếp phía dưới | `concat([df1, df2])` | Nối bảng theo chiều dọc |
| ARRAYFORMULA tạo cột mới | `df["mới"] = df["a"] * df["b"]` | Tính cả cột một lần |
| IF | `np.where(điều_kiện, giá_trị_đúng, giá_trị_sai)` | Nếu... thì... không thì... |
| SUMIF / COUNTIF | `df[điều_kiện]["cột"].sum()` hoặc `groupby` | Cộng/đếm có điều kiện |
| COUNTUNIQUE | `nunique()` | Đếm giá trị khác nhau |
| QUERY | `df.query("...")` hoặc SQL | Lọc kiểu câu lệnh |
| TRIM, LOWER | `.str.strip()`, `.str.lower()` | Xử lý chữ |
| REGEXEXTRACT | `.str.extract(r"...")` | Cắt phần khớp mẫu |
| DATEVALUE | `pd.to_datetime(...)` | Đổi chữ thành ngày |

---

## 1. Python cơ bản hay dùng

```python
# --- Các kiểu dữ liệu và đổi qua lại ---
int("5"); float("3.5"); str(10); bool(0)
# => đổi chữ "5" thành số 5, số 10 thành chữ "10"...
type(x)                       # => cho biết x là kiểu gì (số, chữ, danh sách...)
isinstance(x, (int, float))   # => True nếu x là số nguyên hoặc số thập phân

# --- Các "hộp đựng" dữ liệu ---
my_list = [1, 2, 3]           # list: danh sách có thứ tự, sửa được
my_tuple = (1, 2)             # tuple: có thứ tự, KHÔNG sửa được
my_set = {1, 2, 3}            # set: chỉ giữ giá trị khác nhau (tự bỏ trùng)
my_dict = {"a": 1, "b": 2}    # dict: tra từ khóa ra giá trị, như từ điển

my_list.append(4)             # => thêm 1 phần tử vào cuối danh sách
my_list.extend([5, 6])        # => thêm nhiều phần tử cùng lúc
my_dict.get("c", 0)           # => tra "c"; không có thì trả 0 (không báo lỗi)
my_dict.items()               # => lấy từng cặp (từ khóa, giá trị) để duyệt
list(my_dict.keys())          # => danh sách các từ khóa
list(my_dict.values())        # => danh sách các giá trị
set(a) & set(b)               # => những giá trị có ở CẢ a và b
set(a) - set(b)               # => những giá trị có ở a mà KHÔNG có ở b

# --- Comprehension: viết vòng lặp tạo danh sách chỉ trong 1 dòng ---
squares = [n ** 2 for n in range(10)]
# => bình phương của 0 đến 9: [0, 1, 4, 9, ...]
evens = [n for n in range(10) if n % 2 == 0]
# => chỉ giữ số chẵn: [0, 2, 4, 6, 8]
lookup = {name: len(name) for name in ["ab", "abc"]}
# => tạo từ điển: {"ab": 2, "abc": 3}

# --- f-string: chèn biến vào câu chữ ---
print(f"{name}: {value:,.2f}")   # => giá trị 1234.5 in ra "1,234.50" (có dấu phẩy ngàn, 2 số lẻ)
print(f"{ratio:.1%}")            # => 0.253 in ra "25.3%"
print(f"{x=}")                   # => in "x=5": tiện để debug, thấy cả tên lẫn giá trị

# --- Hàm: gói một việc thành một cái tên để gọi lại ---
def add(a, b=0, *, scale=1):
    """Một dòng mô tả hàm này làm gì."""
    return (a + b) * scale
# b=0: nếu không truyền b thì mặc định b = 0
# dấu * : sau dấu này phải ghi rõ tên khi gọi, ví dụ add(1, 2, scale=3)

# --- Bắt lỗi: chương trình không chết khi gặp lỗi ---
try:
    value = int(text)              # thử chuyển chữ thành số
except ValueError as error:
    print("Không phải số:", error) # => chạy khi chuyển thất bại
else:
    print("OK")                    # => chỉ chạy khi KHÔNG có lỗi
finally:
    print("luôn chạy")             # => chạy dù có lỗi hay không

# --- Hàm có sẵn hay dùng ---
len(x); sum(x); min(x); max(x)     # độ dài, tổng, nhỏ nhất, lớn nhất
sorted(x, reverse=True)            # => sắp xếp giảm dần
for i, item in enumerate(items, start=1): ...
# => duyệt từng phần tử và có luôn số thứ tự (bắt đầu từ 1)
for a, b in zip(list1, list2): ...
# => duyệt song song hai danh sách, như ghép từng cặp
any(cond for item in items)        # => True nếu CÓ ÍT NHẤT MỘT phần tử đúng
all(cond for item in items)        # => True nếu TẤT CẢ phần tử đều đúng

# --- Chạy trực tiếp hay được import ---
if __name__ == "__main__":
    main()
# => đoạn này chỉ chạy khi gõ: python ten_file.py
#    khi file khác import nó thì đoạn này bị bỏ qua (như một "công tắc")

# --- Import: mượn công cụ có sẵn ---
import pandas as pd                          # mượn cả thư viện, đặt tên ngắn là pd
from pathlib import Path                     # chỉ mượn đúng một công cụ
from collections import Counter, defaultdict
from itertools import combinations
```

---

## 2. pandas: đọc, ghi, xem dữ liệu

```python
import pandas as pd

# --- Đọc dữ liệu vào ---
df = pd.read_csv("data/file.csv")                       # => đọc file CSV thành bảng df
df = pd.read_csv("file.csv", encoding="utf-8-sig")      # => sửa lỗi ký tự lạ ở đầu file (file xuất từ Excel)
df = pd.read_csv("file.csv", sep=";")                   # => file ngăn cách bằng dấu ; thay vì dấu ,
df = pd.read_csv("file.csv", usecols=["a", "b"])        # => chỉ đọc 2 cột này cho nhẹ
df = pd.read_csv("file.csv", dtype={"zip": str})        # => ép cột zip là chữ (giữ số 0 ở đầu)
df = pd.read_csv("file.csv", parse_dates=["created"])   # => đọc luôn cột created thành ngày
df = pd.read_excel("file.xlsx", sheet_name="Sheet1")    # => đọc file Excel
df = pd.read_json("file.json")                          # => đọc file JSON

# --- Ghi dữ liệu ra ---
df.to_csv("out.csv", index=False, encoding="utf-8-sig")
# => index=False: không ghi thêm cột số thứ tự 0,1,2... vào file
df.to_excel("out.xlsx", index=False)                    # => ghi ra Excel
df.to_parquet("out.parquet")                            # => ghi file nhẹ, giữ kiểu dữ liệu (cần: pip install pyarrow)

# --- Nhìn qua bảng lần đầu (làm việc này với MỌI bảng mới) ---
df.shape                       # => (số dòng, số cột)
df.columns.tolist()            # => danh sách tên cột
df.dtypes                      # => kiểu dữ liệu của từng cột (số, chữ, ngày...)
df.info()                      # => kiểu dữ liệu + số ô có dữ liệu mỗi cột
df.head()                      # => 5 dòng đầu
df.tail()                      # => 5 dòng cuối
df.sample(5)                   # => 5 dòng ngẫu nhiên (xem cho đỡ thiên lệch)
df.describe()                  # => thống kê nhanh cho cột số: đếm, trung bình, nhỏ nhất, lớn nhất...
df.describe(include="object")  # => thống kê cho cột chữ
df.isna().sum()                # => số ô TRỐNG của từng cột
df.duplicated().sum()          # => số dòng bị TRÙNG
df["col"].nunique()            # => số giá trị khác nhau trong cột
df["col"].unique()             # => liệt kê các giá trị khác nhau
df["col"].value_counts(dropna=False)
# => đếm mỗi giá trị xuất hiện mấy lần (dropna=False: đếm cả ô trống)
df["col"].value_counts(normalize=True)
# => thay vì đếm, cho ra tỷ lệ (0.25 = 25%)

# --- Hiển thị đầy đủ khi in ra Terminal ---
pd.set_option("display.max_columns", None)   # => hiện hết các cột, không rút gọn bằng dấu ...
pd.set_option("display.width", 200)          # => cho dòng in ra rộng hơn
```

---

## 3. pandas: chọn, lọc, sắp xếp

```python
# --- Chọn cột ---
df["a"]                         # => một cột (kiểu Series)
df[["a", "b"]]                  # => nhiều cột: nhớ DÙNG HAI CẶP NGOẶC [[ ]]

# --- Chọn dòng ---
df.loc[0:5, ["a", "b"]]         # => chọn theo TÊN nhãn (lấy cả dòng số 5)
df.iloc[0:5, 0:2]               # => chọn theo VỊ TRÍ (không lấy dòng số 5)
# nhớ: loc = Label (nhãn), iloc = Index position (vị trí)

# --- Lọc dòng theo điều kiện (dùng & | ~ và bọc từng điều kiện bằng ngoặc) ---
df[df["price"] > 20]
# => giữ các dòng có price lớn hơn 20
df[(df["price"] > 20) & (df["country"] == "Vietnam")]
# => VÀ: thỏa cả hai điều kiện
df[(df["a"] == 1) | (df["b"] == 2)]
# => HOẶC: thỏa một trong hai
df[~df["code"].isin(["STAFF", "TEST"])]
# => dấu ~ nghĩa là KHÔNG: loại các dòng có code là STAFF hoặc TEST
df[df["email"].notna()]
# => giữ các dòng có email (không trống)
df[df["name"].str.contains("Serum", na=False)]
# => giữ các dòng có tên chứa chữ "Serum" (na=False: ô trống coi như không khớp)
df.query("price > 20 and country == 'Vietnam'")
# => cách viết khác, dễ đọc hơn, giống hàm QUERY trong Sheets

# --- Sắp xếp ---
df.sort_values("created_at")                               # => tăng dần theo ngày
df.sort_values(["email", "created_at"], ascending=[True, False])
# => xếp email A-Z, trong mỗi email xếp ngày mới nhất lên trước

# --- Khác ---
df.nlargest(10, "revenue")      # => 10 dòng có revenue lớn nhất
df.nsmallest(10, "revenue")     # => 10 dòng nhỏ nhất
df.drop(columns=["a", "b"])     # => bỏ 2 cột này
df.drop_duplicates(subset=["order_id"], keep="first")
# => nếu order_id trùng thì chỉ giữ dòng xuất hiện đầu tiên
df.reset_index(drop=True)       # => đánh lại số thứ tự 0,1,2... sau khi lọc
df.set_index("order_id")        # => lấy cột order_id làm nhãn dòng
```

---

## 4. pandas: làm sạch

```python
# --- Đổi tên cột ---
df = df.rename(columns={"Created at": "created_at"})
# => đổi tên một cột cụ thể (tên cũ: tên mới)
df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
# => đổi hàng loạt: bỏ khoảng trắng thừa, viết thường, thay dấu cách bằng _

# --- Ô trống (NaN) ---
df["a"].isna().sum()                         # => đếm ô trống của cột a
df["a"] = df["a"].fillna(0)                  # => điền số 0 vào ô trống
df["a"] = df["a"].fillna(df["b"])            # => ô trống của a thì lấy giá trị cột b điền vào
df["a"] = df["a"].fillna(df["a"].median())   # => điền bằng số trung vị của cột
df = df.dropna(subset=["email"])             # => xóa các dòng mà email bị trống

# --- Dòng trùng ---
df.duplicated().sum()                        # => đếm dòng trùng
df = df.drop_duplicates()                    # => xóa dòng trùng
df[df.duplicated(keep=False)]
# => hiện TẤT CẢ các bản trùng để mình xem trước khi xóa

# --- Kiểu dữ liệu ---
df["qty"] = df["qty"].astype(int)            # => ép cột thành số nguyên
df["price"] = pd.to_numeric(df["price"], errors="coerce")
# => đổi chữ thành số; giá trị nào không đổi được thì thành NaN (không báo lỗi)
df["status"] = df["status"].astype("category")
# => kiểu "nhóm": nhẹ hơn khi cột chỉ có vài giá trị lặp lại

# --- Làm sạch chữ (.str dùng được trên cột chữ) ---
df["s"].str.strip()                  # => bỏ khoảng trắng đầu và cuối
df["s"].str.lower()                  # => viết thường hết
df["s"].str.upper()                  # => VIẾT HOA hết
df["s"].str.title()                  # => Viết Hoa Chữ Cái Đầu Mỗi Từ
df["s"].str.replace("-", " ", regex=False)   # => thay "-" bằng dấu cách
df["s"].str.contains("abc", na=False)        # => True nếu chứa "abc"
df["s"].str.startswith("US")                 # => True nếu bắt đầu bằng "US"
df["s"].str.split(" ").str[0]                # => cắt theo dấu cách rồi lấy từ đầu tiên
df["s"].str.extract(r"(\d+)")                # => lấy số đầu tiên trong chuỗi (dùng regex)
df["s"].str.len()                            # => độ dài chuỗi

# --- Đổi giá trị ---
df["product"] = df["product"].replace({"Old Name": "New Name"})
# => đổi tên cũ thành tên mới
df["country"] = df["code"].map({"US": "United States"})
# => tra bảng: mã US thành "United States"; mã không có trong bảng thì thành NaN

# --- Giá trị bất thường (quy tắc IQR) ---
q1, q3 = df["price"].quantile([0.25, 0.75])      # => mốc 25% và 75% của dữ liệu
iqr = q3 - q1                                    # => khoảng giữa hai mốc
mask = df["price"].between(q1 - 1.5 * iqr, q3 + 1.5 * iqr)
# => True với giá nằm trong khoảng bình thường, False với giá quá xa (nghi bất thường)
```

---

## 5. pandas: ngày tháng

```python
# --- Đổi chữ thành ngày (LUÔN ghi format nếu đã biết dạng ngày) ---
pd.to_datetime(s, format="%Y-%m-%d %H:%M:%S")      # => dạng 2025-06-03 14:22:10
pd.to_datetime(s, format="%d/%m/%Y %H:%M")         # => dạng 03/06/2025 14:22 (NGÀY trước, tháng sau)
pd.to_datetime(s, format="%Y-%m-%dT%H:%M:%S%z")    # => dạng 2026-05-03T14:22:10+00:00 (có chữ T và múi giờ)
pd.to_datetime(s, errors="coerce")                 # => dòng nào không đổi được thì thành NaT (ngày trống), không báo lỗi
pd.to_datetime(s, dayfirst=True)                   # => khi chưa rõ format: ép đọc ngày trước tháng sau

# --- Bảng mã trong format ---
# %Y năm 4 số   %m tháng   %d ngày   %H giờ (24h)   %M phút   %S giây
# %b Jan   %B January   %a Mon   %A Monday   %z lệch múi giờ

# --- Bỏ múi giờ để các cột so sánh được với nhau ---
s = s.dt.tz_localize(None)                         # => xóa thông tin múi giờ, giữ nguyên giờ ghi trên đó
s = s.dt.tz_convert("Asia/Ho_Chi_Minh")            # => đổi sang giờ Việt Nam

# --- Chia dòng theo kiểu ngày bằng mask, rồi đổi từng nhóm bằng format riêng ---
has_slash = raw["created_at"].str.contains("/", na=False)   # => True với dòng dạng 03/06/2025
has_t = raw["created_at"].str.contains("T", na=False)       # => True với dòng dạng ...T14:22...
only_space = ~has_slash & ~has_t                            # => các dòng còn lại (dạng 2025-06-03 14:22:10)
# mask giống một dãy ô tick: dòng nào tick thì được chọn

# --- Lấy từng phần của ngày (cột phải là kiểu ngày) ---
s.dt.year                 # => năm
s.dt.month                # => tháng
s.dt.day                  # => ngày
s.dt.hour                 # => giờ
s.dt.dayofweek            # => thứ trong tuần (thứ Hai = 0)
s.dt.day_name()           # => "Monday"
s.dt.to_period("M")       # => năm-tháng, ví dụ 2025-06 (rất hay dùng để chia cohort)
s.dt.to_period("W")       # => theo tuần
s.dt.normalize()          # => bỏ giờ phút giây, chỉ giữ ngày
s.dt.floor("D")           # => làm tròn xuống đầu ngày

# --- Tính toán với ngày ---
(df["date2"] - df["date1"]).dt.days             # => số ngày giữa hai cột ngày
df["created_at"] + pd.Timedelta(days=30)        # => cộng thêm 30 ngày
df[df["created_at"] >= "2026-01-01"]            # => lọc từ ngày 1/1/2026 trở đi
df[df["created_at"].between("2025-11-01", "2025-11-30")]
# => lọc trong khoảng từ ngày này đến ngày kia

# --- Kiểm tra sau khi đổi ngày (rất nên làm) ---
s.isna().sum()            # => số dòng đổi thất bại (mong đợi: 0)
s.min(), s.max()          # => ngày nhỏ nhất và lớn nhất phải hợp lý với dữ liệu
```

---

## 6. pandas: gộp bảng

```python
# --- Nối bảng theo chiều dọc (các bảng cùng cột) ---
pd.concat([df1, df2, df3], ignore_index=True)
# => dán 3 bảng nối tiếp nhau; ignore_index=True: đánh lại số thứ tự từ đầu
pd.concat(frames, ignore_index=True, sort=False)
# => bảng nào thiếu cột thì phần đó để trống (NaN)

# --- Ghép bảng cạnh nhau ---
pd.concat([df1, df2], axis=1)

# --- Merge: giống VLOOKUP/XLOOKUP, nhưng mạnh hơn ---
pd.merge(orders, customers, on="email", how="left")
# => giữ hết dòng của orders, kéo thêm thông tin từ customers theo cột email chung
pd.merge(a, b, left_on="id", right_on="order_id", how="inner")
# => hai bảng đặt tên cột khóa khác nhau: chỉ rõ bên trái, bên phải
pd.merge(a, b, on="key", how="left", validate="m:1")
# => báo lỗi nếu bảng b có khóa bị trùng (tránh số dòng tự tăng lên)
pd.merge(a, b, on="key", how="outer", indicator=True)
# => thêm cột _merge cho biết dòng đến từ đâu: left_only / right_only / both

# how= nghĩa là:
#   inner = chỉ giữ dòng có ở CẢ hai bảng
#   left  = giữ hết dòng bảng trái (dòng nào không khớp thì để trống)
#   right = giữ hết dòng bảng phải
#   outer = giữ tất cả dòng của cả hai bảng
# validate= "m:1" nghĩa là nhiều dòng ở bảng a ứng với một dòng ở bảng b
#   các mẫu khác: "1:1", "1:m", "m:m"

# --- Tìm các dòng không khớp được ---
merged = pd.merge(a, b, on="key", how="left", indicator=True)
merged[merged["_merge"] == "left_only"]
# => những dòng ở a mà b không có

# --- So sánh hai bảng có giống nhau không ---
pd.testing.assert_frame_equal(df1, df2, check_dtype=False)
# => giống thì im lặng; khác thì báo lỗi và chỉ ra chỗ khác
#    check_dtype=False: bỏ qua khác biệt vô hại như số nguyên 5 và số thực 5.0
```

---

## 7. pandas: groupby, agg, pivot

```python
# --- groupby: gom nhóm rồi tính, giống Pivot Table ---
df.groupby("country")["revenue"].sum()        # => tổng doanh thu theo từng nước
df.groupby("country")["revenue"].mean()       # => doanh thu trung bình theo nước
df.groupby("country").size()                  # => số dòng của mỗi nước
df.groupby("country")["email"].nunique()      # => số khách khác nhau của mỗi nước

# --- Nhiều phép tính một lúc, đặt tên cột kết quả cho dễ đọc ---
summary = df.groupby("country").agg(
    orders=("name", "nunique"),               # => số đơn khác nhau
    customers=("email", "nunique"),           # => số khách khác nhau
    revenue=("revenue", "sum"),               # => tổng doanh thu
    avg_price=("lineitem_price", "mean"),     # => giá trung bình
).reset_index()
# => kết quả là một bảng, mỗi nước một dòng

# --- Gom theo nhiều cột ---
df.groupby(["cohort_month", "period_index"])["email"].nunique()
# => đếm số khách khác nhau cho từng cặp (tháng cohort, tháng thứ mấy)

# --- Thêm số liệu của nhóm vào TỪNG dòng (số dòng giữ nguyên) ---
df["first_order_date"] = df.groupby("email")["created_at"].transform("min")
# => mỗi dòng đều ghi ngày mua đầu tiên của khách đó
df["order_number"] = df.groupby("email").cumcount() + 1
# => đánh số đơn của mỗi khách: 1, 2, 3... (cumcount bắt đầu từ 0 nên cộng 1)

# --- Pivot: xoay bảng dài thành bảng rộng ---
table = df.pivot(index="cohort_month", columns="period_index", values="customers")
# => mỗi dòng một cohort, mỗi cột một tháng
table = df.pivot_table(index="country", columns="status", values="revenue",
                       aggfunc="sum", fill_value=0, margins=True)
# => giống Pivot Table: có hàm tổng hợp, điền 0 vào ô trống, thêm dòng/cột tổng
pd.crosstab(df["country"], df["status"])
# => đếm số dòng cho từng cặp (nước, trạng thái)
pd.crosstab(df["country"], df["status"], normalize="index")
# => như trên nhưng cho ra tỷ lệ theo từng dòng

# --- Melt: xoay ngược, bảng rộng thành bảng dài ---
pd.melt(df, id_vars=["id"], var_name="metric", value_name="value")

# --- Tính theo dòng trước / dòng sau ---
df["prev_date"] = df.groupby("email")["created_at"].shift(1)
# => lấy giá trị của dòng ngay phía trên (trong cùng một khách)
df["cum_revenue"] = df.groupby("email")["revenue"].cumsum()
# => cộng dồn doanh thu của từng khách
df["rank"] = df["revenue"].rank(ascending=False)
# => xếp hạng, số lớn nhất hạng 1
df["pct_change"] = df["revenue"].pct_change()
# => tỷ lệ thay đổi so với dòng trước
df["rolling_7"] = df["revenue"].rolling(7).mean()
# => trung bình trượt 7 dòng liền nhau
```

---

## 8. pandas: cột mới, điều kiện, đổi giá trị

```python
import numpy as np

df["revenue"] = df["lineitem_price"] * df["lineitem_quantity"]
# => tạo cột mới: giá x số lượng, tính cho cả cột một lần (như ARRAYFORMULA)

# --- Nếu... thì... không thì... (giống IF) ---
df["size"] = np.where(df["revenue"] > 50, "big", "small")
# => revenue lớn hơn 50 thì ghi "big", ngược lại ghi "small"

# --- Nhiều điều kiện (điều kiện nào đúng trước thì lấy kết quả đó) ---
df["tier"] = np.select(
    [df["revenue"] >= 100, df["revenue"] >= 50],   # danh sách điều kiện, xét từ trên xuống
    ["high", "medium"],                            # kết quả tương ứng từng điều kiện
    default="low",                                 # không điều kiện nào đúng thì ghi "low"
)

# --- Chia khoảng ---
df["price_band"] = pd.cut(df["price"], bins=[0, 20, 40, 1000], labels=["low", "mid", "high"])
# => giá 0-20 là low, 20-40 là mid, 40-1000 là high
df["quartile"] = pd.qcut(df["price"], q=4, labels=False)
# => chia thành 4 nhóm có SỐ DÒNG bằng nhau (0 là thấp nhất, 3 là cao nhất)

# --- Áp một hàm tự viết lên từng ô (chậm với dữ liệu lớn, chỉ dùng khi cần) ---
df["len"] = df["name"].apply(len)

# --- Nối nhiều bước thành một chuỗi, đọc từ trên xuống ---
df = (
    df
    .assign(revenue=lambda d: d["price"] * d["qty"])   # => bước 1: tạo cột revenue
    .query("status != 'voided'")                       # => bước 2: bỏ đơn bị hủy
    .sort_values("created_at")                         # => bước 3: sắp theo ngày
)

# --- Tách một ô chứa nhiều giá trị thành nhiều dòng ---
df["items"] = df["items"].str.split(",")     # => "a,b,c" thành ["a", "b", "c"]
df = df.explode("items")                     # => mỗi phần tử một dòng riêng
```

---

## 9. Công thức cho project cohort / repeat purchase

```python
# Giả định bảng `clean` có các cột: name (mã đơn), email, created_at (kiểu ngày),
# lineitem_name, status. Mỗi dòng của clean là một SẢN PHẨM trong đơn.

# --- Chuyển về mỗi dòng là một ĐƠN HÀNG ---
orders = clean.drop_duplicates("name").copy()
# => một đơn có nhiều sản phẩm nên có nhiều dòng; giữ một dòng cho mỗi đơn
orders = orders[orders["email"].notna()]
# => bỏ khách vãng lai (không có email thì không theo dõi được)

# --- Đánh số đơn của từng khách và tìm tháng cohort ---
orders = orders.sort_values(["email", "created_at"])
# => xếp theo khách, rồi theo thời gian (bắt buộc làm trước khi đánh số)
orders["order_number"] = orders.groupby("email").cumcount() + 1
# => đơn thứ 1, thứ 2, thứ 3... của mỗi khách
orders["order_month"] = orders["created_at"].dt.to_period("M")
# => tháng mà đơn này được đặt
orders["cohort_month"] = orders.groupby("email")["order_month"].transform("min")
# => tháng mua ĐẦU TIÊN của khách đó: đây chính là cohort của khách

# --- Đơn này cách tháng mua đầu bao nhiêu tháng ---
orders["period_index"] = (
    (orders["order_month"].dt.year - orders["cohort_month"].dt.year) * 12
    + (orders["order_month"].dt.month - orders["cohort_month"].dt.month)
)
# => 0 là tháng mua đầu, 1 là tháng sau đó, 2 là hai tháng sau...

# --- Bảng retention: bao nhiêu % khách của mỗi cohort quay lại ở tháng N ---
cohort_counts = (
    orders.groupby(["cohort_month", "period_index"])["email"]
    .nunique()                       # => đếm số khách khác nhau
    .reset_index(name="customers")
)
counts = cohort_counts.pivot(index="cohort_month", columns="period_index", values="customers")
# => mỗi dòng một cohort, mỗi cột một "tháng thứ N", ô là số khách
retention = counts.div(counts[0], axis=0)
# => chia mỗi dòng cho số khách tháng 0 của chính dòng đó => ra tỷ lệ (1.0 = 100%)

# --- Tỷ lệ mua lại (repeat purchase rate) ---
customer_orders = orders.groupby("email").size()     # => số đơn của mỗi khách
repeat_rate = (customer_orders > 1).mean()
# => tỷ lệ khách có từ 2 đơn trở lên (True tính là 1, False tính là 0 nên mean = tỷ lệ)

# --- Tỷ lệ mua lại theo sản phẩm mua đầu tiên ---
first_orders = orders[orders["order_number"] == 1][["name", "email"]]
# => chỉ giữ đơn đầu tiên của mỗi khách
first_product = (
    clean.merge(first_orders, on=["name", "email"])
    .drop_duplicates("name")[["email", "lineitem_name"]]   # => lấy dòng sản phẩm đầu tiên của đơn đầu
    .rename(columns={"lineitem_name": "first_product"})
)
first_product["repeated"] = first_product["email"].map(customer_orders) > 1
# => True nếu khách đó có hơn 1 đơn
first_product.groupby("first_product")["repeated"].agg(["mean", "size"])
# => mỗi sản phẩm đầu tiên: tỷ lệ quay lại (mean) và số khách (size)

# --- Số ngày giữa đơn 1 và đơn 2 ---
first_date = orders[orders["order_number"] == 1].set_index("email")["created_at"]
second_date = orders[orders["order_number"] == 2].set_index("email")["created_at"]
days_to_second = (second_date - first_date.loc[second_date.index]).dt.days
# => chỉ tính cho khách có đơn thứ 2; trừ ngày đơn 2 cho ngày đơn 1
days_to_second.describe()      # => trung bình, trung vị, nhỏ nhất, lớn nhất

# --- Sản phẩm hay mua cùng nhau ---
from itertools import combinations
from collections import Counter

baskets = clean.groupby("name")["lineitem_name"].apply(lambda s: sorted(set(s)))
# => mỗi đơn là một "giỏ": danh sách sản phẩm không trùng, xếp A-Z
pair_counts = Counter()
for items in baskets:
    pair_counts.update(combinations(items, 2))
# => với mỗi giỏ, lấy mọi cặp sản phẩm có thể ghép và đếm số lần xuất hiện
pair_counts.most_common(10)
# => 10 cặp sản phẩm xuất hiện cùng nhau nhiều nhất

# --- Nhớ ghi vào phần caveats ---
# Cohort mới có ít thời gian để khách quay lại, nên tỷ lệ thấp là chuyện bình thường,
# chưa chắc là khách bỏ đi (trong thống kê gọi là right-censoring).
```

---

## 10. NumPy

```python
import numpy as np

a = np.array([1, 2, 3])                       # => tạo mảng số
np.arange(0, 10, 2)                           # => 0, 2, 4, 6, 8 (bước nhảy 2)
np.linspace(0, 1, 5)                          # => 5 số cách đều từ 0 đến 1
np.zeros(3); np.ones((2, 3))                  # => mảng toàn số 0; mảng 2 dòng x 3 cột toàn số 1
a.mean(); a.std(); a.sum(); a.min(); a.max()  # => trung bình, độ lệch chuẩn, tổng, nhỏ nhất, lớn nhất
np.median(a)                                  # => trung vị (số nằm giữa khi xếp thứ tự)
np.percentile(a, [25, 75])                    # => mốc phần trăm 25% và 75%
np.where(a > 1, "yes", "no")                  # => IF cho cả mảng: lớn hơn 1 thì "yes", không thì "no"
np.select(conditions, choices, default=0)     # => nhiều điều kiện (xem mục 8)
np.nan                                        # => giá trị "trống" của số
np.isnan(x)                                   # => kiểm tra x có phải trống không
np.random.default_rng(42).integers(0, 10, 5)  # => 5 số ngẫu nhiên từ 0 đến 9; seed 42 giữ kết quả giống nhau mỗi lần chạy
```

---

## 11. Biểu đồ: matplotlib, seaborn

```python
import matplotlib.pyplot as plt
import seaborn as sns

# --- Biểu đồ đường ---
fig, ax = plt.subplots(figsize=(8, 4))        # => tạo khung vẽ rộng 8, cao 4
ax.plot(df["month"], df["revenue"], marker="o")   # => vẽ đường, mỗi điểm có chấm tròn
ax.set_title("Revenue by month")              # => tiêu đề biểu đồ
ax.set_xlabel("Month")                        # => tên trục ngang
ax.set_ylabel("Revenue (USD)")                # => tên trục dọc (nhớ ghi đơn vị)
plt.xticks(rotation=45)                       # => nghiêng nhãn trục ngang 45 độ cho khỏi đè nhau
plt.tight_layout()                            # => tự căn lề, nhãn không bị cắt mất
plt.savefig("charts/revenue.png", dpi=200)    # => lưu file PNG cho bài thuyết trình (dpi càng cao càng nét)
plt.show()                                    # => hiện biểu đồ

# --- Biểu đồ cột ---
df.groupby("country")["revenue"].sum().sort_values().plot(kind="barh", figsize=(7, 4))
# => doanh thu mỗi nước, xếp từ nhỏ đến lớn, vẽ cột nằm ngang (barh)

# --- Histogram (xem dữ liệu phân bố thế nào) ---
df["price"].plot(kind="hist", bins=20)        # => chia giá thành 20 khoảng và đếm số dòng mỗi khoảng

# --- Heatmap (bảng màu) cho cohort retention ---
fig, ax = plt.subplots(figsize=(11, 6))
sns.heatmap(
    retention,                  # bảng: dòng là cohort, cột là "tháng thứ N"
    annot=True, fmt=".0%",      # => ghi số trong từng ô, dạng phần trăm
    cmap="Blues",               # => bảng màu xanh: càng đậm càng cao
    vmin=0, vmax=0.5,           # => thang màu chạy từ 0% đến 50%
    cbar_kws={"label": "Share of cohort"},   # => chú thích cho thanh màu
    ax=ax,
)
ax.set_title("Monthly cohort retention")
plt.tight_layout()
plt.savefig("charts/cohort_heatmap.png", dpi=200)

# --- Mẹo ---
# - Mỗi biểu đồ chỉ nói MỘT điều, tiêu đề nên nêu luôn điều đó.
# - Trục nào cũng có tên và đơn vị.
# - Luôn dùng tight_layout() trước khi lưu để nhãn không bị cắt.
# - Định dạng trục thành % hoặc tiền:
from matplotlib.ticker import PercentFormatter, FuncFormatter
ax.yaxis.set_major_formatter(PercentFormatter(1.0))                 # => 0.25 hiện thành 25%
ax.yaxis.set_major_formatter(FuncFormatter(lambda v, _: f"${v:,.0f}"))   # => 1234 hiện thành $1,234
```

---

## 12. Jupyter

```python
%load_ext autoreload
%autoreload 2
# => đặt ở ô đầu tiên: khi sửa file .py thì notebook tự nạp code mới, khỏi restart

%timeit df["a"].sum()      # => đo thời gian chạy MỘT dòng
%%time                     # => (đặt ở dòng đầu của ô) đo thời gian chạy CẢ ô
df.head()                  # => biểu thức ở dòng cuối của ô sẽ tự hiển thị
display(df1); display(df2) # => hiện nhiều bảng trong cùng một ô
```

**Phím tắt** (nhấn `Esc` để vào chế độ lệnh):
- `A`: thêm ô phía trên, `B`: thêm ô phía dưới
- `DD` (hai lần D): xóa ô
- `M`: đổi ô thành chữ (Markdown), `Y`: đổi ô thành code
- `Shift+Enter`: chạy ô rồi xuống ô tiếp theo

**Khi notebook chạy lạ hoặc nhớ code cũ:** menu **Kernel, Restart**, rồi chạy lại các ô từ trên xuống.
**Trước khi gửi notebook cho người khác:** chọn **Restart & Run All** để chắc nó chạy được từ đầu đến cuối.

---

## 13. Data engineering: ETL, kiểm tra chất lượng, logging

```python
# --- ETL: lấy dữ liệu (Extract), biến đổi (Transform), ghi ra (Load) ---
# Mỗi bước là một hàm riêng, như dây chuyền nhà máy.
def extract(data_dir): ...                   # => đọc file thô, trả về bảng
def transform(raw): ...                      # => làm sạch, trả về bảng
def load(df, path): df.to_csv(path, index=False)   # => ghi bảng ra file

def run_pipeline():
    raw = extract("data")
    clean = transform(raw)
    load(clean, "data/clean.csv")

# --- Kiểm tra chất lượng: sai thì dừng ngay, đừng chạy tiếp với dữ liệu hỏng ---
assert len(clean) > 0, "bảng sạch đang trống"
# => assert: nếu điều kiện SAI thì chương trình dừng và in thông báo
assert clean["created_at"].notna().all(), "có ngày không đổi được"
assert clean["lineitem_price"].gt(0).all(), "có giá không dương"
assert clean["shipping_country"].nunique() == 9, "số nước không đúng 9"

def check(label, passed):
    print(f"[{'PASS' if passed else 'FAIL'}] {label}")
# => hàm in PASS/FAIL cho từng phép kiểm tra (dùng trong check.py)

# Những phép kiểm tra nên làm sau mỗi bước:
#   số dòng, tổng một cột tiền, số giá trị khác nhau, ngày nhỏ nhất/lớn nhất, có ô trống bất ngờ không.
#   Đối chiếu với NGUỒN GỐC (xem check.py).

# --- Logging: ghi nhật ký thay cho print ---
import logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",    # => mỗi dòng có giờ + mức độ + nội dung
    handlers=[logging.FileHandler("pipeline.log"), logging.StreamHandler()],
    # => vừa ghi vào file pipeline.log, vừa hiện lên màn hình
)
log = logging.getLogger(__name__)
log.info("Đã gộp %s file -> %s dòng", n_files, len(df))    # => thông tin bình thường
log.warning("Mã quốc gia lạ: %s", unknown_codes)           # => cảnh báo, chưa phải lỗi
log.error("Không thấy file: %s", path)                     # => lỗi

# --- Nhận tham số từ dòng lệnh (chạy: python run.py --data-dir data --save) ---
import argparse
parser = argparse.ArgumentParser()
parser.add_argument("--data-dir", default="data")          # => tham số có giá trị, mặc định "data"
parser.add_argument("--save", action="store_true")         # => công tắc: có ghi --save là True
args = parser.parse_args()

# --- File rất lớn: đọc từng phần ---
chunks = pd.read_csv("big.csv", chunksize=100_000)         # => đọc mỗi lần 100.000 dòng
result = pd.concat(chunk[chunk["status"] == "paid"] for chunk in chunks)
# => lọc từng phần rồi ghép lại, máy không bị tràn bộ nhớ

# --- Lưu file trung gian: dùng Parquet thay CSV ---
df.to_parquet("data/clean.parquet")           # => nhẹ, nhanh hơn CSV và giữ nguyên kiểu dữ liệu (ngày vẫn là ngày)
df = pd.read_parquet("data/clean.parquet")

# --- Đặt cấu hình ra file riêng ---
import json
config = json.load(open("config.json"))       # => đọc cấu hình từ file JSON
# hoặc YAML:  pip install pyyaml  rồi  import yaml; yaml.safe_load(open("config.yaml"))

# --- 5 nguyên tắc ---
# 1. Dữ liệu thô (raw) KHÔNG BAO GIỜ sửa. Mọi thay đổi ghi ra file mới.
# 2. Một hàm làm đúng một việc: dễ kiểm tra, dễ dùng lại.
# 3. Chạy lại từ đầu phải cho đúng kết quả cũ.
# 4. Bảng tra (mapping) để file riêng, không trộn vào phần xử lý.
# 5. Ghi lại đã loại bỏ gì và vì sao (số dòng cho từng quy tắc).
```

---

## 14. SQL cơ bản với sqlite3

```python
import sqlite3
import pandas as pd

con = sqlite3.connect("data/shop.db")                   # => mở (hoặc tạo) cơ sở dữ liệu trong một file
df.to_sql("orders", con, if_exists="replace", index=False)
# => đưa bảng df vào database với tên "orders" (if_exists="replace": ghi đè nếu đã có)

result = pd.read_sql(
    """
    SELECT country,
           COUNT(DISTINCT email) AS customers,
           SUM(lineitem_price * lineitem_quantity) AS revenue
    FROM orders
    WHERE status != 'voided'
      AND discount_code != 'STAFF'
    GROUP BY country
    HAVING customers > 100
    ORDER BY revenue DESC
    LIMIT 10
    """,
    con,
)
# => đọc kết quả câu SQL thành bảng pandas
con.close()                                              # => đóng kết nối khi xong
```

**Thứ tự viết câu SQL:** `SELECT` (lấy cột nào) → `FROM` (từ bảng nào) → `JOIN ... ON` (ghép bảng) → `WHERE` (lọc dòng) → `GROUP BY` (gom nhóm) → `HAVING` (lọc nhóm) → `ORDER BY` (sắp xếp) → `LIMIT` (giới hạn số dòng).
**Dễ nhầm:** `WHERE` lọc dòng **trước** khi gom nhóm, `HAVING` lọc nhóm **sau** khi gom.

```sql
-- JOIN: ghép bảng (giống VLOOKUP)
SELECT o.name, c.segment
FROM orders o
LEFT JOIN customers c ON o.email = c.email;

-- Window function: đánh số đơn cho từng khách
SELECT email, created_at,
       ROW_NUMBER() OVER (PARTITION BY email ORDER BY created_at) AS order_number
FROM orders;
-- => PARTITION BY email: tính riêng cho từng khách; ORDER BY: xếp theo ngày

-- CTE (WITH): đặt tên cho một kết quả trung gian để dùng lại
WITH first_orders AS (
    SELECT email, MIN(created_at) AS first_date FROM orders GROUP BY email
)
SELECT * FROM first_orders;
```

---

## 15. Regex

```python
import re

re.search(r"\d+", "order 1042")          # => tìm chỗ khớp ĐẦU TIÊN; không có thì trả None
re.findall(r"\d+", "a1 b22 c333")        # => ['1', '22', '333']: lấy TẤT CẢ chỗ khớp
re.sub(r"\s+", " ", "a   b")             # => thay nhiều khoảng trắng bằng một dấu cách
re.match(r"^US", "US-123")               # => khớp ngay từ đầu chuỗi

# Trong pandas
df["s"].str.extract(r"(\d+)")                                    # => lấy số đầu tiên
df["s"].str.contains(r"^#\d{4}$", regex=True, na=False)          # => đúng dạng #1234
df["s"].str.replace(r"[^a-z0-9]", "", regex=True)                # => bỏ mọi ký tự không phải chữ thường hoặc số
```

| Ký hiệu | Nghĩa |
|---|---|
| `\d` | một chữ số |
| `\w` | một chữ cái, chữ số hoặc dấu gạch dưới |
| `\s` | một khoảng trắng |
| `.` | một ký tự bất kỳ |
| `*` | 0 lần hoặc nhiều lần |
| `+` | 1 lần hoặc nhiều lần |
| `?` | 0 hoặc 1 lần |
| `{3}` / `{2,4}` | đúng 3 lần / từ 2 đến 4 lần |
| `^` / `$` | đầu chuỗi / cuối chuỗi |
| `[abc]` | một trong các ký tự a, b, c |
| `[^abc]` | một ký tự KHÔNG phải a, b, c |
| `( )` | nhóm: phần nằm trong ngoặc là phần được lấy ra bởi extract |
| `a\|b` | a hoặc b |

---

## 16. File, thư mục, cấu trúc project

```python
from pathlib import Path

folder = Path("data")                              # => tạo "đường dẫn" tới thư mục data
folder.mkdir(exist_ok=True)                        # => tạo thư mục nếu chưa có
files = sorted(folder.glob("orders_export_*.csv")) # => tìm các file có tên khớp mẫu, xếp theo tên
for file in files:
    print(file.name, file.stem, file.suffix)
    # => name: tên đầy đủ, stem: tên bỏ đuôi, suffix: phần đuôi (.csv)
(folder / "raw.csv").exists()                      # => file raw.csv có tồn tại không? (dấu / để nối đường dẫn)
Path.cwd()                                         # => thư mục mà Python đang "đứng" (hay là nguyên nhân lỗi không thấy file)
Path(__file__).parent                              # => thư mục chứa file .py đang chạy

text = Path("notes.txt").read_text(encoding="utf-8")   # => đọc cả file chữ
Path("notes.txt").write_text("hello", encoding="utf-8")  # => ghi file chữ
```

```
project/
├── data/              # dữ liệu vào và ra (raw không bao giờ sửa)
├── charts/            # file biểu đồ PNG
├── notebooks/         # analysis.ipynb
├── step01_*.py ...    # code xử lý, mỗi file là các hàm, một việc
├── dict_*.py          # chỉ chứa bảng tra (mapping)
├── check.py           # kiểm tra kết quả với dữ liệu gốc
├── NOTES.md           # ghi chú mỗi ngày
├── README.md          # project là gì, chạy thế nào
└── requirements.txt   # danh sách thư viện (tạo bằng pip freeze > requirements.txt)
```

---

## 17. Git

```bash
git init                              # => bắt đầu theo dõi thư mục này
git status                            # => xem file nào đã thay đổi
git add .                             # => chọn tất cả thay đổi để chuẩn bị lưu
git commit -m "Merge 3 export files into raw.csv"
# => lưu một "mốc" kèm lời nhắn; sau này có thể quay lại mốc này
git log --oneline                     # => xem danh sách các mốc đã lưu
git diff                              # => xem chính xác đã sửa gì (chưa add)
git restore file.py                   # => bỏ mọi thay đổi chưa lưu trong file (cẩn thận, mất luôn)

git remote add origin <url>           # => nối với kho trên GitHub
git push -u origin main               # => đẩy lên GitHub lần đầu
git push                              # => các lần sau
git pull                              # => kéo thay đổi mới từ GitHub về
```

**File `.gitignore`** (đặt ở thư mục gốc, mỗi dòng là thứ không đưa lên Git):

```
.venv/
Env/
__pycache__/
.ipynb_checkpoints/
.DS_Store
data/*.csv
```

- Dữ liệu thật của khách hàng **không bao giờ** đưa lên GitHub. Portfolio chỉ dùng dữ liệu giả lập.
- Commit nhỏ, lời nhắn rõ nghĩa: "Add unify_country step" tốt hơn "update".

---

## 18. Môi trường (venv, pip)

```bash
python3 -m venv .venv                 # => tạo "căn phòng riêng" cho thư viện của project này
source .venv/bin/activate             # => vào căn phòng đó (macOS/Linux)
deactivate                            # => ra khỏi căn phòng

pip install pandas numpy matplotlib seaborn   # => cài thư viện
pip install -r requirements.txt       # => cài đủ mọi thứ trong danh sách
pip freeze > requirements.txt         # => ghi danh sách thư viện + phiên bản đang dùng ra file
pip list                              # => xem đã cài những gì
pip install --upgrade pandas          # => nâng cấp lên bản mới

python --version                      # => xem phiên bản Python
which python                          # => xem đang dùng Python nằm ở đâu
```

**VS Code:** `Cmd+Shift+P`, gõ **Python: Select Interpreter**, chọn đúng môi trường.
Báo thiếu thư viện dù đã cài? Thường là đang chọn nhầm interpreter.

---

## 19. Đọc lỗi và debug

**Cách đọc lỗi (traceback): đọc từ DƯỚI lên.** Dòng cuối cùng cho biết loại lỗi và lý do, dòng ngay phía trên cho biết lỗi xảy ra ở đâu.

| Lỗi | Thường là do | Cách xử lý |
|---|---|---|
| `KeyError: 'col'` | Tên cột sai, hoặc cột đã bị đổi tên | `df.columns.tolist()` |
| `ModuleNotFoundError` | Import sai tên file, sai thư mục, thiếu thư viện | Kiểm tra tên, `pip install`, chọn đúng interpreter |
| `FileNotFoundError` | Đường dẫn sai, hoặc đang đứng nhầm thư mục | `Path.cwd()`, `Path("x").exists()` |
| `SettingWithCopyWarning` | Sửa trên một lát cắt của bảng | Dùng `.copy()` hoặc `.loc[mask, "col"] = ...` |
| `ValueError: time data ... does not match format` | Sai định dạng ngày | Xem mẫu thật bằng `s.head()`, dùng mask theo từng kiểu |
| `TypeError: unsupported operand` | Cộng trừ sai kiểu (chữ với số) | `df.dtypes`, rồi `astype` hoặc `to_numeric` |
| `NaN` xuất hiện sau `map` | Giá trị không có trong bảng tra | `df[col][~df[col].isin(my_dict)]` để tìm giá trị lạ |
| Số dòng tăng bất thường sau `merge` | Khóa bị trùng ở bảng bên phải | Thêm `validate="m:1"` |
| `AttributeError: Can only use .str accessor` | Cột không phải kiểu chữ | `df["c"].astype(str)` |
| `Module is not callable` | Import cả file thay vì import hàm | `from ten_file import ten_ham` |
| `Expected module name` | Tên file bắt đầu bằng số | Đổi tên: `step01_...` |

```python
# --- Debug bằng cách in ra ---
print(df.shape, df.columns.tolist())     # => xem kích thước và tên cột
print(df.head(3))                        # => xem 3 dòng đầu
print(f"{value=}")                       # => in cả tên biến lẫn giá trị

# --- Debug bằng cách dừng giữa chừng (trong Terminal) ---
breakpoint()
# => chương trình dừng tại đây, hiện dấu nhắc (Pdb). Gõ vào:
#    p tên_biến   xem giá trị biến
#    n            chạy một dòng tiếp theo
#    s            đi vào bên trong hàm đang gọi
#    c            chạy tiếp đến điểm dừng kế
#    l            xem đoạn code quanh dòng hiện tại
#    q            thoát

# --- Debug bằng VS Code ---
# Bấm vào lề trái cạnh số dòng để đặt chấm đỏ (điểm dừng), rồi nhấn F5.
# F10 = chạy một dòng   F11 = đi vào trong hàm   Shift+F11 = thoát ra khỏi hàm   F5 = chạy tiếp
```

**Thói quen tốt:** sau **mỗi bước biến đổi** dữ liệu, in `shape` và vài giá trị ra xem, đúng ý rồi mới làm bước tiếp theo. Thà tốn 10 giây kiểm tra còn hơn mất 1 giờ tìm lỗi.

---

## 20. Quy ước đặt tên

- Biến, hàm, tên cột: tiếng Anh, viết thường, nối bằng dấu gạch dưới (`first_order_date`, `unify_country`).
- Tên file Python: bắt đầu bằng **chữ**, không bắt đầu bằng số (`step01_merge_orders.py`), nếu không sẽ không import được.
- Hằng số (giá trị cố định): viết hoa hết (`DATA_DIR`).
- Hàm đặt tên bằng **động từ** (`merge_orders`, `build_cohort_table`), bảng dữ liệu đặt tên bằng **danh từ** (`orders`, `retention`).
- Comment và docstring trong code thật (project, portfolio) viết bằng tiếng Anh, giải thích **vì sao** làm thế, không chép lại code đang làm gì. File cheat sheet này là ngoại lệ vì chỉ dành cho riêng anh.
- Mỗi hàm một việc, tên hàm mô tả đúng việc đó.
