1.添加连锁更新的约束
- ALTER TABLE 从表
ADD CONSTRAINT 约束名 FOREIGN KEY(从表字段) REFERENCES 主表(主表字段) ON UPDATE CASCADE ON DELETE NO ACTION;

2.添加外键约束
- ALTER TABLE 从表
ADD CONSTRAINT 约束名 FOREIGN KEY(从表字段) REFERENCES 主表(主表字段);

3.删除约束
- Alter Table 从表 drop constraint [约束名称]

4.禁用约束
- Alter Table 从表 NOCHECK CONSTRAINT [约束名];

5.启用约束
- Alter Table 从表 CHECK CONSTRAINT [约束名];

6.根据主键的索引取值
- Select * From (Select ROW_NUMBER() OVER(ORDER BY [主表主键的字段] ASC) AS rowid,* FROM 主表 t WHERE t.rowid <= 100  and t.rowid > 0

或者

- select top 40 * from tableA  except select top 30 * from tableA 

（先去大值会加快一定的效率）

7.判断是否存在某张表
- select count(1) from sys.objects where name = '表名' 

8.根据某张表给另一张表添加数据
- insert into 从表(ID,字段1,字段2) select row_number() over (order by 主表字段) as rowNum,* from 主表

9.查看表中的字段名
- Select Name FROM SysColumns Where id=Object_Id('表名')

10.查看某张表中的约束条件
- exec sp_helpconstraint 表名



