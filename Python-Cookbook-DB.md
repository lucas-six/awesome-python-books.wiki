## SQLite3 Cookbook

Python连接SQLite3示例

```python
#!/usr/bin/env python3

import sys
import sqlite3

try:
    with sqlite3.connect('sqlite3_file.sqlite3') as conn:
        # 创建表
        conn.execute('CREATE TABLE user(user_id varchar(128), user_name varchar(128))')

        # 新增数据
        conn.execute('INSERT INTO user VALUES(?, ?)', (uid, user_name))

        # 查询数据
        cursor = conn.cursor()
        cursor.execute('SELECT * FROM user')
        result = cursor.fetchall()
        print(result)
            
        # 删除数据
        conn.execute('DELETE FROM user WHERE user_id=?', (uid,))
except sqlite3.OperationalError as err:
        print(err, file=sys.stderr)
```
