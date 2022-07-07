`from.csv`
```toml
path = [ "/xxx/xxx/test1.csv", "/xxx/xxx/test2.csv" ]
delimiter = "," # 分隔符
quote = "\"" # 包裹符号
escape = "\\" # 转义字符
comment = "#" # 忽略注视行
trim = "none" # 清楚空白字符 "all" | "fields" | "headers" | "none"，不指定默认 "none"。
terminator = "|" # 换行符，不指定默认 "\r\n" | "\r" | "\n"
flexible = true # 忽略错位
has_headers = true # 包含首行
quoting = true # 支持引号
double_quote = true # 内容引号转义
ascii = true # ascii 编码
```

`from.json`
```toml
path = [ "/xxx/xxx/test1.json", "/xxx/xxx/test2.json" ]
columns = [ "id", "name" ] # 提取指定 key，必要
parallel = 10240 # 解析 json，提取 value 行为的并行度
```

`from.mongodb`
```toml
url = "mongodb://test_username:test_password@127.0.0.1/data"
collection = "aa"
parallel = 10240 # 类型转换行为的并行度，默认 1
batch = 10240 # 单次 statement 获取的数据量，默认 10000
```

`from.mysql`
```toml
url = "mysql://test_username:test_password@127.0.0.1:3306/test_db"
table = "test"
columns = [ "id", "name" ] # 不指定默认全部字段
parallel = 10240 # 类型转换行为的并行度
```

`from.oracle`
```toml
url = "oracle://test_username:test_password@127.0.0.1:3306/test_db"
table = "test"
columns = [ "id", "name" ] # 不指定默认全部字段
batch = 10240 # 单次 statement 获取的数据量
```

`from.postgresql`
```toml
url = "postgresql://test_username:test_password@127.0.0.1:3306/test_db"
table = "test"
columns = [ "id", "name" ] # 不指定默认全部字段
parallel = 10240 # 类型转换行为的并行度
```

`to.elasticsearch`
```toml
url = "http://127.0.0.1:9200"
index = "test"
type = "test"
columns = [ "id", "name" ] # 指定数据的 key，必要
batch = 1024 # bulk 数量
parallel = 10240 # 数据组装的并行度
```

`to.mysql`
```toml
url = "mysql://test_username:test_password@127.0.0.1:3306/test_db"
table = "test"
columns = [ "id", "name" ] # 不指定默认全部字段
```

`to.oracle`
```toml
url = "oracle://test_username:test_password@127.0.0.1:3306/test_db"
table = "test"
columns = [ "id", "name" ] # 不指定默认全部字段
batch = 10240 # 单次 statement 插入的数据量
```

`to.postgresql`
```toml
url = "oracle://test_username:test_password@127.0.0.1:3306/test_db"
table = "test"
columns = [ "id", "name" ] # 不指定默认全部字段
fixnul = true # 修复 0x00
fast_binary = true # 使用 binary 传输数据速度最快，但是仅支持字符串类型
```