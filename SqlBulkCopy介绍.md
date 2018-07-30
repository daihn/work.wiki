  SqlBulkCopy 这个类用于数据库大批量的数据传递，通常用于新旧数据库之间的更新。关键的一点是，即使表结构不同，也可以通过表字段或者字段位置建立映射关系，将所需的数据导入到目标数据库。

  代码实例：
  <pre>
          static void InsertByBulk(int times)
        {
            DataTable dt = GetTableSchema();

            string StrConnMsg = "server=tcp:127.0.0.1,1433;database=TEST;Persist Security Info=false;User=sa;Password=123456;MultipleActiveResultSets=true;";
            
            try
            {
                using (SqlConnection conn = new SqlConnection(StrConnMsg))
                {
                    SqlBulkCopy bulkCopy = new SqlBulkCopy(conn);
                    bulkCopy.DestinationTableName = "要插入的表";
                    bulkCopy.BatchSize = dt.Rows.Count;
                    conn.Open();
                    sw.Start();

                    int totalRow = 1000000;
                    for (int i=0; i < totalRow; i++)
                    {
                        DataRow dr = dt.NewRow();
                        dr[0] = GenerateSerialNo(i);
                        dr[1] = string.Format("Test{0}", i + times*1000000);
                        dt.Rows.Add(dr);
                    }
                    if (dt != null && dt.Rows.Count != 0)
                    {
                        bulkCopy.WriteToServer(dt);
                        sw.Stop();
                    }
                    Console.WriteLine(string.Format("插入{0}条记录共花费{1}毫秒，{2}分钟", totalRow, sw.ElapsedMilliseconds, sw.ElapsedMilliseconds / 1000 / 60));
                }
            }
            catch(Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
            
        }
        static DataTable GetTableSchema()
        {
            DataTable dt = new DataTable();

// 要更新表的列

            dt.Columns.AddRange(new DataColumn[] {
                    new DataColumn("Number",typeof(string)),
                    new DataColumn("Content",typeof(string))});
            return dt;
        }

 
  </pre>

  调用InsertByBulk来实现插入数据的功能，目测4000条/秒