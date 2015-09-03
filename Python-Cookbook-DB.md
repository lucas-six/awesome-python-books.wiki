## SQLite3 Cookbook

Python连接SQLite3示例

```python
#!/usr/bin/env python3

import sys
import sqlite3

try:
    with sqlite3.connect('test_db.sqlite3') as conn:
        # 创建表
        conn.execute('CREATE TABLE tb_name(v1 varchar(1), v2 varchar(1))')

        # 新增数据
        conn.execute('INSERT INTO tb_name VALUES(?, ?)', ('a', 'b'))

        # 查询数据
        cursor = conn.cursor()
        cursor.execute('SELECT * FROM tb_name')
        results = cursor.fetchall()
        assert isinstance(results, list)
        for r in results:
            assert isinstance(r, tuple)
            assert r == ('a', 'b')
            
        # 删除数据
        conn.execute('DELETE FROM tb_name WHERE v1=?', ('a',))

        # 删除表
        conn.execute('DROP TABLE tb_name')
except sqlite3.OperationalError as err:
        print(err, file=sys.stderr)
```
