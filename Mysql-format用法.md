# format用法
``` mysql
SELECT FORMAT(100000,2);
```
> 输出结果：

> 100,000.00

## 可以格式化数据为整数或者浮点数
``` mysql
select format(100.31111,2);
select format(100.31111,0);
```
> 输出结果：

> 100.31

> 100

## 具有四舍五入的功能
``` mysql
SELECT FORMAT(423423234.65534453,2);
```

> 输出结果：

> 423,423,234.66


## 时间规范 date_format用法
``` mysql
DATE_FORMAT(NOW(),'%b %d %Y %h:%i %p')

DATE_FORMAT(NOW(),'%m-%d-%Y')

DATE_FORMAT(NOW(),'%d %b %y')

DATE_FORMAT(NOW(),'%d %b %Y %T:%f')

SELECT CURDATE(),CURRENT_TIME(),CURRENT_USER(),SYSDATE(),SYSTEM_USER()
```

## 其他

``` mysql
INSERT INTO db1_name(field1,field2) SELECT field1,field2 FROM db2_name

update A inner join(select id,name from B) c on A.id = c.id set A.name = c.name;

-- update select 语句(注意:必须使用inner join)
```

[参考链接](https://blog.csdn.net/Evankaka/article/details/47911749)