PythonLearning 🐍
我的 Python 學習紀錄庫。

這個 Repository 用來記錄 Python 的學習過程、程式練習、錯誤修正。

### Phase-01:

### Day 01｜2026/10/31
- **今天學到：**
  - 使用 'print()' 顯示文字。
  - 使用 '+'、'-'、'*'、'/' 進行數字運算。
- **練習內容：**
  - 在 'print()' 中輸入文字和數字。

### Day 02｜2026/11/01
- **今天學到：**
  - 變數與資料型態。
- **練習內容：**
  - 認識 Python 基本資料型態與變數操作。
  - 完成超商商品價格計算及結帳練習。

### Day 03｜2026/11/02
- **今天學到：**
  - 算術運算與資料型態轉換。
  - 基本運算：'+'、'-'、'*'、'/'。
  - 整數除法：'//'。
  - 取餘數：'%'。
  - 次方：'**'。
- **今天搞懂的地方：**
  - "**" 是次方，"***" 是錯誤語法。
  - '"50"' 是文字，'50' 是整數。
  - '/' 是一般除法，'//' 是整數除法，`%` 是取餘數。
### Day 04｜2026/11/03
- **今天學到：**
- 比較運算子與條件判斷（if、elif、else）
  - '>'大於、'<'小於、'>='大於或等於、'<='小於或等於、'=='等於、'!='不等於
-條件判斷:
  - 'if'：當條件成立時執行。
  - 'elif'：當前面的條件不成立時，繼續檢查其他條件。
  - 'else'：當前面的條件都不成立時執行。
- 理解條件成立與不成立時，程式執行流程的差異。
- 認識 Python 縮排的重要性。
- **注意事項**
  - '=' 是指定變數的值。
  - '==' 才是比較兩個值是否相等。
  - 條件判斷內部需要正確縮排。
  - 從 Day 05 開始，統一使用四個空格縮排
### Day 05｜2026/11/04
- **今天學到：**
  - Python 迴圈（Loop）：讓電腦自動重複執行工作
  - 語法：
    - for	開始迴圈
    - i	暫時儲存每次的數值
    - in	從某個範圍取值
    - range(X)	重複 X 次
  - range() 有第三個參數，可以控制每次增加多少
    - range(1(起點),11 (終點),2 (間隔)：從1(起點)到(終點)，代表每次增加2(間隔)(數字可替換)
      起點：1（包含）
      終點：11（不包含）
      間隔：2
  - Python 可以用 %（取餘數）判斷奇數與偶數
    - print(10 % 2)  # 0
    - print(11 % 2)  # 1
- **注意事項：**
  - for i in range(1, 21, 2):
     - if i % 2 == 0:
       - print(i)
    - range(1, 21, 2) 只會產生奇數。
    - i % 2 == 0 卻要求 i 必須是偶數。
    - 兩個條件互相矛盾，所以程式不會印出任何東西。
### Day 06｜2026/11/05
- **今天學到：**
  - 理解 while 迴圈的運作方式。
  - 學會使用條件控制迴圈停止。
  - 理解 +=、-= 的用途。
  - 認識 List（串列）與索引位置。
  - 使用 while 逐筆讀取 List。
  - 使用變數累加計算資料總和。
- **注意事項：**
  - while 的重要觀念：
    - 條件成立（True）：繼續執行。
    - 條件不成立（False）：停止迴圈。
    - 每次執行後要適當更新變數。
  - 無窮迴圈
    - 如果沒有更新變數，可能造成無窮迴圈。
  - 變數更新：+= 與 -=
    - count += 1 => count = count + 1 => 增加 1
    - count -= 1 => count = count - 1 => 減少 1
    - total += number => total = total + number => 累加數值
  - List 索引位置
    - Python 的 List 索引從 0 開始，而不是從 1 開始
- **今日錯誤：**
  - 錯誤一：number 初始值設定錯誤
    - 原因：number 一開始就是 5，迴圈只執行一次。
    - 修正觀念：如果要從第一個 List 位置開始，number 應該設定為 0。
  - 錯誤二：混淆 number 與 total
    - number 是目前讀取的位置。
    - total 是目前累積的總數。
    - 兩者負責不同工作，不能混為一談。  
  - 錯誤三：List 索引從 0 開始
    - 五筆資料的位置是：0、1、2、3、4
      因此五筆資料的迴圈條件可以寫成：
      while number < 5:
      不能寫成 number <= 5，否則會嘗試讀取不存在的 products[5]。-
### Day 07｜2026/11/06
- **今天學到：**
  - 今天學習如何控制迴圈的執行流程：
    - break：直接結束整個迴圈。
    - continue：跳過目前這一次迴圈，繼續下一次。
    - len()：取得 List 的資料數量。
    - range() 搭配 List 索引。
    - 將 for、if、break、continue 組合使用
  - len()：取得 List 長度
    - len(products) 會取得 List 裡面的資料數量。
    - 搭配 range()
      - 原理：
        - len(products) 取得資料數量。
        - range(5) 產生 0、1、2、3、4。
        - products[i] 根據索引取得對應資料。
- **注意事項：**
  - 混淆 break 和 continue
  - 正確觀念：
    - break：整個迴圈結束。
    - continue：只跳過目前這次。
  - 縮排
    - Python 使用縮排判斷程式區塊，continue 必須放在正確的條件區塊內。
    - continue 後面的程式碼不會執行
    - 例如：
    for i in range(1, 6):
        if i == 3:
           continue
    print(i)
  當 i 等於 3 時，print(i) 會被跳過。
  - List 索引從 0 開始
    - 不要把資料數量和最後一個索引搞混。
      例如 List 有 3 筆資料，索引是 0、1、2，而不是 1、2、3。
  - range() 不包含結束值
  - 例如：range(5) ， 產生的是： 0, 1, 2, 3, 4， 不包含 5。
### Day 08｜2026/11/07
- **今天學到：**
  - 巢狀迴圈：
   - 在一個 for 迴圈裡面，再放入另一個 for 迴圈。
    - 外層迴圈 i：控制列數。
    - 內層迴圈 j：控制每一列要執行的次數。
    - 外層每執行一次，內層就會完整執行一次。
  - print() 與 end
    - end=" "：印出內容後不換行，並加一個空格。
    - end=""：印出內容後不換行，也不額外加空格。
    - print()：換行。 
  - 動態控制迴圈次數
    - 重點是 i + 1 會隨著外層迴圈改變，讓每一列印出的數量不同。
  - range() 倒數
   - range(4, 0, -1)
    - 代表從 4 開始，每次減少 1，直到 1 為止。
    - 記得：range() 的結束值不包含在內。
- **重要事項：**
  - 巢狀迴圈的執行順序
   - 外層迴圈 i -- 決定目前第幾列
   - 內層迴圈 j -- 完成這一列的所有工作
   - print() 換行 == 準備下一列
   - 回到外層迴圈，直到結束
- **注意事項：**
  - 把內層迴圈放錯位置	注意縮排與迴圈的層級
  - print() 縮排錯誤	換行通常放在內層迴圈外
  - 混淆 i 和 j	i 控制外層，j 控制內層
  - range() 結束值理解錯誤	結束值不包含在執行範圍
  - 不知道如何控制每列數量	利用 i 動態改變 range()
### Day 09｜2026/11/08
- **今天學到：**
  - 索引（Index）
   - List 的索引從 0 開始。
   - fruits[0]：第一個元素。
   - fruits[-1]：最後一個元素。
   - 可以透過索引修改元素。
  - List 新增與刪除
    - append() 新增元素 ： 在 List 最後面新增元素。
    - insert() 指定位置插入
    - remove() 依照內容刪除
    - pop() 依照索引刪除 ： 如果沒有指定索引，預設刪除最後一個元素。
  - List 查詢與計算
    - len() 計算元素數量 ： 取得 List 裡面的元素總數。
    - count() 計算出現次數
    - index() 查詢元素位置 ： 如果元素不存在，會產生 ValueError。
    - in 和 not in 檢查元素是否存在於 List ： 結果會是 True 或 False。
  - List 排序與反轉
    - sort() 排序 ： 由小到大
      sort(reverse=True) ：由大到小
    -reverse() 反轉順序 ： 將目前的元素順序完全顛倒，不會按照數字大小重新排序。
  - List 切片（Slicing）
    - 基本語法：list名稱[開始位置:結束位置:間隔]
      重要規則：開始位置包含，結束位置不包含。
    - [1:3]	取出索引 1～2
      [:3]	從開頭取前三個
      [2:]	從索引 2 取到最後
      [-3:]	取出最後三個
      [::2]	每隔 2 格取一個
      [::-1]	從後往前取出，達到反轉效果
- **注意事項**
  - remove() 和 pop() 的差別-
    remove()	根據元素內容刪除	        fruits.remove("香蕉")
    pop()	    根據索引位置刪除	        fruits.pop(1)
    pop()	    沒指定索引時刪除最後一個	fruits.pop()
  - append() 和 insert() 的差別
    append()	永遠新增在最後面
    insert()	可以指定插入位置
  - sort() 和 reverse() 的差別
    sort()：按照大小排序
    reverse()：直接反轉原本順序
  - count() 和 index() 的差別
    count()	  計算出現幾次          fruits.count("香蕉")
    index()	  找出第一次出現的位置	 fruits.index("香蕉")
  - List 索引從 0 開始
    容易犯錯：以為第一個元素的索引是 1。
  - 切片（Slicing）的結束位置不包含
### Day 10｜2026/11/10
- **今天學到：**
  - Tuple
    - 是一種可以儲存多筆資料的資料型態。使用小括號 () 建立
  - 與 List 的差異：
    - List 使用中括號 []
    - Tuple 使用小括號 ()
  - Tuple 索引取值（Index）
    - Tuple 和 List 一樣，索引從 0 開始。
    - 負數索引：可以使用負數從後面開始取得元素
  - Tuple 不能修改元素這是 Tuple 最重要的特性。
    - Tuple 建立後，不能直接修改、新增或刪除其中的元素。
  - len() 計算元素數量
    - 使用len() 可以計算 Tuple 裡面有幾個元素。
  - 使用 for 迴圈讀取 Tuple
    - Tuple 可以搭配 for 迴圈，依序取得每個元素。
  - count() 計算元素出現次數
    - 使用 count() 可以計算指定元素出現幾次。
  - index() 查詢元素位置
    - 使用 index() 可以查詢指定元素第一次出現的位置。
- **注意事項**
  - Tuple 使用 ()，且無法直接修改、新增或刪除其中的元素。
### Day 11｜2026/11/12
- **今天學到：**
  - Dictionary（字典） ： 是一種可以儲存多筆資料的資料型態。它使用 Key（鍵）和 Value（值） 配對的方式儲存資料。-
  - Key	： 資料的名稱或索引標籤	"name"
  - Value	： Key 對應的資料內容
  - 使用 Key 取得 Value ： Dictionary 不像 List 使用數字索引，而是使用 Key 取得對應的 Value。
  - 修改 Dictionary 資料
    - 如果 Key 已經存在，可以直接指定新的 Value  (修改資料不需要重新建立整個 Dictionary。)
  - 如果指定的 Key 不存在，Python 就會新增一筆資料。
  - 使用 del 可以刪除指定的 Key 和 Value。 (如果刪除不存在的 Key，Python 會產生 KeyError。)
  - 使用 in 可以檢查 Dictionary 裡面是否存在指定的 Key。
  - 使用 for 可以逐一讀取 Dictionary 裡面的 Key。
    - 觀念拆解：
      - for key in person:：逐一取得 Dictionary 的 Key。
      - key：暫時儲存目前取得的 Key。
      - print(key)：印出目前的 Key。
  - 如果想同時取得 Key 和 Value，可以使用 items()。
    觀念拆解：  語法	           功能
              items()	    取得每一組 Key 和 Value
               key	          儲存 Key
              value	         儲存 Value
         print(key, value)	 同時印出兩者
    注意：key 和 value 都是變數名稱，可以自行命名。-
- **重要觀念：**
  - Dictionary 使用大括號 {} 建立。
  - Key 和 Value 之間使用冒號 :。
  - 每一組資料之間使用逗號 , 。
  - Key 必須唯一，Value 可以重複。
  - Dictionary 使用 in 時，預設檢查的是 Key，不是 Value。
- **注意事項：**
  - List 和 Dictionary 取得資料的方式不同 ： List 使用索引值，Dictionary 使用 Key。
  - 修改和新增使用相同語法 ： Key 存在：修改資料 ; Key 不存在：新增資料。
  - in 檢查的是 Key ， Key 的拼字必須完全一致
  - for 和 items() 的差別 ： for 只取得Key ; items() 同時取得 Key 和 Value
### Day 12｜2026/11/14
- **今天學到：**
  - Dictionary 基本概念複習
    Dictionary 使用 {} 建立，資料以 Key（鍵）和 Value（值）的形式儲存。
  - get()｜安全取得資料
    使用 Key 查詢 Value。
  - keys()｜取得所有 Key
  - values()｜取得所有 Value
  - update()｜新增或修改資料
    可以一次新增或修改多筆資料。
  - pop()｜刪除指定資料並回傳 Value
  - 與 del 的差異：               功能
    del person["city"]	   刪除資料，不回傳 Value
    person.pop("city")	   刪除資料，並回傳 Value
  - Dictionary 搭配 for 迴圈
- **重要觀念：**
  - get()：
    Key 存在：回傳對應的 Value。
    Key 不存在：預設回傳 None。
    可以設定預設值，例如 get("grade", 0)。
  - update()：
    Key 已存在：修改 Value。
    Key 不存在：新增 Key 和 Value。
    可以一次處理多筆資料。
  - pop()：
    刪除指定的 Key 和 Value。
    回傳被刪除的 Value。
    可以將回傳值存入變數。
  - clear()：
    刪除 Dictionary 裡所有資料。
    Dictionary 本身仍然存在。
    清空後會變成空字典 {}。
### Day 13｜2026/11/18
- **今天學到：**
  - 巢狀 Dictionary： Dictionary 裡面還可以放另一個 Dictionary，這種結構就叫做巢狀 Dictionary。
  - 讀取巢狀 Dictionary： 使用多層 []，依照資料所在的位置逐層讀取。
  - 修改巢狀 Dictionary： 修改方式與一般 Dictionary 相同，只要指定完整的 Key 路徑即可
  - 新增巢狀 Dictionary ： 資料新增資料的方式與修改相同。
  - 使用 for 迴圈遍歷巢狀 Dictionary： 使用 items() 可以同時取得 Key 和 Value。
  - 三層 Dictionary： 當資料需要更細的分類時，可以繼續往內建立 Dictionary
  - 三層 Dictionary 搭配 for 迴圈
- **重要觀念：**
  - 使用多層 []，依照資料所在的位置逐層讀取。
    - 第一層 []：取得外層 Dictionary 的資料。
    - 第二層 []：取得內層 Dictionary 的資料。
    - 如果有更多層，就繼續往內存取。
  - 修改巢狀 Dictionary
    - Key 已經存在時，指定新 Value 就會修改原本的資料。
    - Key 已存在：修改 Value。
    - Key 不存在：新增 Key 和 Value。
  - for 迴圈遍歷巢狀 Dictionary
    - key：外層的 Key，例如 "student1"。
    - value：外層 Key 對應的內層 Dictionary。
    - value["name"]：取得內層的姓名。
    - value["age"]：取得內層的年齡。
  - 三層 Dictionary
    - 依照資料結構，一層一層往內找到目標 Key。
### Day 14｜2026/11/25
- **今天學到：**
  - 定義函式： 使用 def 建立函式。
  - 呼叫函式： 只有定義函式並不會執行，必須呼叫函式才會執行。同一個函式可以呼叫多次
  - 函式參數（Parameters）： 函式可以接收外部傳入的資料，讓同一個函式能處理不同內容。
  - 多個參數：函式可以同時接收多個參數。
  - 依照位置傳入時，參數與引數必須按照順序對應。
  - return 回傳值： return 是函式非常重要的功能。 它可以把函式計算出的結果交還給呼叫者，讓其他程式碼繼續使用。
  - return 的另一個特性： 執行 return 後，函式就會結束，不會繼續執行後面的程式碼。
  - 預設參數（Default Parameters）: 可以在定義函式時，先設定參數的預設值。
    - 執行方式： 沒有傳入引數：使用預設值 "訪客"。
    - 有傳入引數：使用傳入的資料。
  - 多重回傳值（Multiple Return Values）： Python 的函式可以一次回傳多個結果。
    - 原理： Python 會把多個回傳值打包成 Tuple，再依照順序分配給變數。
  - 區域變數： 在函式內建立的變數，通常只能在該函式內使用。
  - 全域變數： 在函式外建立的變數，可以在函式外使用，也可以在函式內讀取。
  - 區域變數與全域變數同名： 兩者是不同的變數，不會因為名稱相同就互相改變。
- **重要觀念：**
  - def：定義函式的關鍵字。
  - say_hello：函式名稱。
  - ()：放置參數的位置。
  - ":"：表示函式內容開始。
  - 縮排的程式碼：函式執行的內容。
  - 呼叫函式時，傳入的資料會交給參數使用。
  - print() 和 return 的差別
    - 比較	                      print()	         return
    - 功能	                     顯示內容	        回傳資料
    - 能否存入變數取得計算結果	  不行（回傳 None）	  可以
    - 能否讓外部程式繼續使用結果	  不行	            可以
  - 因為函式只有 print()，沒有使用 return，所以函式執行完會回傳 None。
 
- **容易搞錯的地方：**
  -             常見錯誤                              正確觀念
    - 定義函式後就以為會執行	                   - 必須呼叫函式
    - 忘記呼叫時加上 ()	                       - 使用 function_name()
    - 混淆參數與引數	                           - 參數在定義時，引數在呼叫時
    - 把 print() 當成 return	                   - 顯示與回傳是不同功能
    - 忘記 return	                             - 函式沒有明確回傳值時，預設回傳 None
    - return 後還期待程式繼續執行	               - return 會結束函式
    - 忽略參數順序	                             - 依位置傳入時，順序必須對應
    - 忘記預設參數的用途	                       - 沒有提供引數時才使用預設值
    - 誤以為區域變數能在函式外使用	               - 區域變數通常只能在函式內使用
    - 忘記縮排	                                 - if、else、函式內容都要正確縮排
### Day 15｜2026/11/26
- **今天學到：**
  - Module（模組）： Module 就像一個工具箱，裡面放著別人已經寫好的程式功能，我們可以直接匯入使用，不必自己重新編寫。
    - 使用模組的好處：
      - 1. 不必重複撰寫相同功能。
      - 2. 可以直接使用 Python 內建工具。
      - 3. 讓程式更簡潔、更容易維護。
  - 匯入模組： import
    -基本語法： import 模組名稱 
  - math 模組： math 是 Python 內建的數學模組。
    1. sqrt() — 開平方根
    2. floor() — 無條件捨去
    3. ceil() — 無條件進位
    4. pow() — 次方運算
      - 注意：math.pow() 回傳的是浮點數（float）。
  - random 模組： random 是用來產生隨機結果的模組。
    1. randint() — 隨機整數
      - 每次執行都可能得到不同的整數。
      - 注意：起始值和結束值都包含在抽取範圍內。
    2. choice() — 隨機選取一個項目
      - 從 List 中隨機選擇一個項目。
      - 每次執行可能抽到不同項目。
    3. shuffle() — 隨機打亂順序
     - 將 List 裡面的項目隨機重新排列。
  - 指定匯入功能：from import
  - 除了匯入整個模組，也可以只匯入需要的功能。
    - 基本語法： from 模組名稱 import 功能名稱
- **重要觀念：**
  - 使用 import 匯入模組，才能使用裡面的功能。
  - choice 和 shuffle 的差別
    - choice()：隨機抽出一個項目。
    - shuffle()：打亂整個 List。
    - shuffle() 會直接修改原本的 List，不會回傳新的 List。
  - from math import sqrt, ceil
    - print(sqrt(81))
    - print(ceil(6.2))
    - 只匯入需要的功能，使用時不必加上 math.。
### Day 16｜2026/11/27
- **今天學到：**
  - 匯入 datetime 模組： 使用 import datetime 匯入日期與時間模組。
  - 取得目前日期與時間：datetime.datetime.now()，取得目前的日期和時間。
  - 取得今天日期：datetime.date.today()，只取得目前日期，不包含時間。
  - 取得年月日：.year、.month、.day，使用屬性取得日期中的年、月、日。
  - 取得時分秒：.hour、.minute、.second，使用 datetime.datetime.now() 取得時間，再透過屬性讀取。
  - 日期格式化：strftime()，將日期或時間物件轉換成指定格式的字串。
  - %Y	四位數年份
  - %y	兩位數年份
  - %m	月份
  - %d	日期
  - %H	24 小時制
  - %M	分鐘
  - %S	秒數
  - 確認資料型態：type()，strftime() 轉換後的結果是字串 str。
  - 字串轉換成日期：strptime()，strptime() 可以將字串轉換成日期時間物件。(如果原始字串沒有提供時間，預設會使用 00:00:00。)
  - 日期加減運算：timedelta()，timedelta() 可以計算日期的增加或減少。
  - days	天數
  - weeks	週數
  - hours	小時
  - minutes	分鐘
  - seconds	秒數
  - 計算兩個日期的差距：.days，兩個日期相減，可以取得 timedelta 物件，再使用 .days 取得整數天數。
  - 判斷星期幾：weekday()，使用 weekday() 取得星期編號。
  - 判斷星期幾：isoweekday()，另一種取得星期編號的方法。
- **注意事項：**
  - datetime.datetime 和 datetime.date 不一樣
    - datetime.datetime.now()：取得日期與時間。
    - datetime.date.today()：只取得日期。
  - strftime() 和 strptime() 不要搞混
    - strftime()	日期轉字串	日期 → 字串
    - strptime()	字串轉日期時間	字串 → 日期時間
  - %Y 和 %y 不一樣
    - %Y：四位數年份，例如 2026。
    - %y：兩位數年份，例如 26。
### Day 17｜2026/12/05
- **今天學到：**
  - try / except 基本用法
    - try：嘗試執行可能發生錯誤的程式。
    - except：當程式發生錯誤時，執行指定的處理內容。
  - ValueError
    - 用途：處理不符合預期的資料值或格式。
    - 例如使用 int() 將文字轉換成整數時，輸入無法轉換的內容就會發生 ValueError。
  - ZeroDivisionError
    - 用途：處理除數為零的錯誤。
  - else
    - 用途：當 try 區塊沒有發生錯誤時，才執行 else。
  - finally
    - 用途：不論程式有沒有發生錯誤，最後都會執行 finally。
- **注意事項：**
  - except 要放在 try 後面
  - 多個 except 可以分別處理不同錯誤
  - else 必須放在 except 後面
    - else 不能放在 try 前面，也不能放在 finally 後面。
  - finally 不代表程式一定成功： 即使發生錯誤，finally 仍會執行。它主要用於確保必要的收尾工作能夠執行，例如關閉檔案、釋放資源等。
  - 注意縮排： try、except、else、finally 必須對齊。
  - 不建議所有錯誤都使用空白 except，初學時就應該養成指定錯誤類型的習慣，這樣比較容易知道程式發生了什麼問題，也不會意外隱藏其他不預期的錯誤。
- **重要觀念：**
 - 五種結構的用途
   - try	嘗試執行程式
   - except	發生錯誤時處理
   - ValueError	處理不符合預期的值或格式
   - ZeroDivisionError	處理除數為零
   - else	沒有發生錯誤時執行
   - finally	最後一定執行
- **今天容易搞錯的地方：**
  - except 是處理錯誤，不是處理正常結果。
  - else 只有在 try 沒有發生錯誤時才會執行。
  - finally 不論是否發生錯誤都會執行。
  - 多個 except 可以依照不同錯誤類型分別處理。
  - if / elif / else 可以避免條件重疊。
### Day 18｜2026/12/06
- **今天學到：**
  - open() 開啟檔案： file = open("檔案名稱", "模式", encoding="utf-8")
    - 檔案名稱：要開啟的檔案。
    - 模式：決定要讀取、寫入或追加。
    - encoding="utf-8"：讓中文能正常讀寫。
  - 三種檔案模式：
    - "r"	Read	讀取檔案
    - "w"	Write	寫入檔案，會覆蓋原內容
    - "a"	Append	在檔案最後追加內容
  - write() 寫入內容： write() 可以將文字寫入檔案。
  - read() 讀取全部內容： read() 會一次讀取整個檔案，並回傳字串（String）。
  - readline() 讀取一行： 每次呼叫 readline()，會從目前位置讀取下一行。
  - readlines() 讀取所有行： readlines() 會將每一行存入 List。
  - 使用 with open() 自動關閉檔案
- **注意事項：**
  - \n 換行符號： \n 代表換行。
  - 檔案讀取位置： 讀取檔案時，Python 會從目前的讀取位置繼續往下讀。
    - 第一次讀取第一行，第二次讀取第二行。
    - 如果要重新從檔案開頭讀取，可以重新開啟檔案。
- **重要觀念：**
  - Python 可以保存資料： 以前學過的 List、Dictionary、變數等資料，程式結束後通常不會自動保存。透過檔案讀寫，就能將資料保存下來。
  - 不同模式會影響檔案內容
    - "r" 讀取
    - "w" 覆蓋寫入
    - "a" 追加。
  - 優先使用 with open()： 它能自動關閉檔案，減少忘記 close() 的問題。
### Day 19｜2026/12/08
- **今天學到：**
  - os 模組： os 是 Python 內建模組，可以讓 Python 與作業系統互動，管理檔案和資料夾。
    - 使用前需要先匯入： import os
  - os.getcwd() 取得目前工作目錄
    - getcwd() 是 Get Current Working Directory 的縮寫。
    - 可以取得目前 Python 程式的工作目錄。
    - 在 Google Colab 中，常見的工作目錄是 /content。
    - 沒有指定完整路徑時，Python 通常會在目前工作目錄中操作檔案。
  - os.path.exists() 檢查是否存在： exists() 可以檢查指定路徑是否存在。
  - os.mkdir() 建立資料夾： 執行後，會在目前工作目錄建立名為 Python練習 的資料夾。
  - - 如果資料夾不存在，就會建立。
    - 如果資料夾已經存在，再次建立會產生 FileExistsError。
    - 可以先檢查再建立：
    -import osif not os.path.exists("Python練習") : os.mkdir("Python練習") 這樣可以避免重複建立時發生錯誤。
  - os.listdir() 列出資料夾內容
    - istdir() 可以列出指定資料夾內的項目。
    - 回傳結果是 List。
    - 項目可能是檔案，也可能是資料夾。
    - 如果沒有指定路徑，可以使用目前工作目錄。
  - os.rename() 重新命名： os.rename() 是直接更改名稱，不是複製檔案或資料夾。原本資料夾裡的內容會保留。
  - os.remove() 刪除檔案： 執行後，my_diary.txt 就會被刪除。
    - os.remove() 用來刪除檔案。
    - 不能用來刪除資料夾。
    - 如果檔案不存在，會產生錯誤。
    - 刪除前應確認檔案名稱及路徑。
  - os.rmdir() 刪除資料夾： 執行後，會刪除名為 Python課程 的空資料夾。
    - os.rmdir() 用來刪除資料夾。
    - 只能刪除空資料夾。
    - 如果資料夾裡還有檔案或其他資料夾，就會發生錯誤。
  - os.path.isfile() 判斷是否為檔案： 如果存在，而且是檔案，就會回傳True ; 如果不是檔案，或路徑不存在，就會回傳 False。
  - os.path.isdir() 判斷是否為資料夾: 如果存在且是資料夾會回串True ; 反之則回傳False。
- **今天學到的指令總整理：**
  -     指令	                  功能	                回傳結果或用途
    - os.getcwd()         取得目前工作目錄	             路徑字串
    - os.path.exists()	    檢查是否存在	            True / False
    - os.mkdir()	          建立資料夾	                建立資料夾
    - os.listdir()	       列出資料夾內容	              List
    - os.rename()	           重新命名	                 更改名稱
    - os.remove()	           刪除檔案	                 刪除檔案
    - os.rmdir()	          刪除空資料夾	              刪除資料夾
    - os.path.isfile()	   判斷是否為檔案	           True / False
    - os.path.isdir()	     判斷是否為資料夾	         True / False
- **注意事項：**
  - remove() 和 rmdir() 不要搞混
    - os.remove()	刪除檔案
    - os.rmdir()	刪除空資料夾
  - exists() 和 isfile()、isdir() 的差異
    - exists()：確認路徑是否存在，不管是檔案還是資料夾。
    - isfile()：確認路徑是否為檔案。
    - isdir()：確認路徑是否為資料夾。
- **重要觀念：**
  - 檔案和資料夾是不同的東西： 雖然都可以使用 exists() 檢查是否存在，但刪除時必須使用不同指令。
  - Python 可以管理檔案系統： 透過 os 模組，Python 不只能讀寫文字，也能建立資料夾、查看內容、重新命名和刪除項目。
  - 操作前先檢查： 實際開發時，最好先使用 exists() 確認檔案或資料夾是否存在，再進行操作，減少錯誤。
### Day 20｜2026/12/10
- 能力評估
  - 能力項目	評估
  - 基本語法與資料結構	良好
  - 條件判斷與迴圈	良好
  - 函式與參數設計	良好
  - 模組、日期與例外處理	良好
  - 檔案讀寫與管理	基礎掌握
  - 綜合問題解決	良好
- 目前已能做到
  - 使用 List、Tuple、Dictionary 管理資料。
  - 使用函式整理程式邏輯。
  - 使用迴圈與條件判斷處理資料。
  - 使用檔案讀寫保存資料。
  - 結合多種觀念完成小型程式。
- 接下來還需要加強的地方
  - 函式內部變數與外部變數的區別。
  - return 和 print() 的差異。
  - 迴圈中累加、計數和結果儲存的位置。
  - 例外發生後的程式流程。
  - 將多個功能拆分成容易維護的函式。
