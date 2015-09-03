## SQLite3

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

## MySQL 5.6

### 安装

```bash
（下载并安装MySQL Yum Repository）
$ sudo rpm -Uvh mysql-community-release-<platform-version>.rpm
$ sudo yum install mysql-community-server
$ sudo yum install mysql-connector-python
$ sudo mysql_secure_installation

# 查看MySQL相关软件包
$ sudo yum --disablerepo=\* --enablerepo='mysql*-community*' list available

# 更新MySQL
$ sudo yum update mysql-server
```

### 运行

```bash
# 启动/停止/重启/查看状态MySQL
$ sudo service mysqld start|stop|restart|status

# 登录MySQL
$ mysql -h<host> -u<user> -p

# 登出MySQL
mysql> exit

# 创建用户
# host: 指定可以从哪个主机登录, %表示任意主机
# password: 可以为空，表示无需密码登录
mysql> CREATE USER '<user>'@'<host or %>' IDENTIFIED BY '<password>';

# 更新用户密码
mysql> SET PASSWORD FOR '<user>'@'<host>' = PASSWORD('<new-password>');
mysql> SET PASSWORD = PASSWORD('<new-password>');  # 当前用户

# 查看用户
mysql> SELECT * FROM USER; 

# 删除用户
mysql> DROP USER '<user>'@'<host>'; 

# 重命名用户
mysql> rename user '<user>'@'<host>' to '<user>'@'<host>';

# 授权用户
# privileges: 见权限表
# db_name: 数据库名，*表示全部
# table: 表名，*表示全部
# host: 指定可以从哪个主机修改, %表示任意主机
mysql> GRANT <privileges> ON <db_name or *>.<table or *> TO '<user>'@'<host>';

# 撤销用户权限
# privileges: 见权限表
# db_name: 数据库名，*表示全部
# table: 表名，*表示全部
# host: 指定可以从哪个主机修改, %表示任意主机
mysql> REVOKE <privileges> ON <db_name or *>.<table or *> FROM '<user>'@'<host>';

# 查看权限
mysql> show grants; #当前用户的权限
mysql> show grants for '<user>'@'<host>';

# 更新数据库权限设置
mysql> flush privileges;
```

### 权限表

```
ALL                | all

CREATE             | CREATE TABLE
DROP               | DROP TABLE
ALTER              | ALTER TABLE
CREATE USER        | CREATE USER, DROP USER, RENAME USER, and REVOKE ALL PRIVILEGES

SELECT             | SELECT
INSERT             | INSERT
UPDATE             | UPDATE
DELETE             | DELETE
INDEX              | CREATE INDEX and DROP INDEX

CREATE ROUTINE     | create stored routines
ALTER ROUTINE      | alter or drop stored routines
EXECUTE            | run stored routines
```
