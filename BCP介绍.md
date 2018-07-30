    bcp 实用工具可以在 Microsoft SQL Server 实例和用户指定格式的数据文件间大容量复制数据。 使用 bcp 实用工具可以将大量新行导入 SQL Server 表，或将表数据导出到数据文件。 除非与 queryout 选项一起使用，否则使用该实用工具不需要了解 Transact-SQL 知识。 若要将数据导入表中，必须使用为该表创建的格式文件，或者必须了解表的结构以及对于该表中的列有效的数据类型。

(1) 导入
这个动作使用in命令完成，后面跟需要导入的文件名。
(2) 导出
这个动作使用out命令完成，后面跟需要导出的文件名。
(3) 使用SQL语句导出
这个动作使用queryout命令完成，它跟out类似，只是数据源不是表或视图名，而是SQL语句。
(4) 导出格式文件
这个动作使用format命令完成，后而跟格式文件名。
    -f format_file
    format_file表示格式文件名。这个选项依赖于上述的动作，如果使用的是in或out，format_file表示已经存在的格式文件，如果使用的是format则表示是要生成的格式文件。

    -x
    这个选项要和-f format_file配合使用，以便生成xml格式的格式文件。

    -F first_row
    指定从被导出表的哪一行导出，或从被导入文件的哪一行导入。

    -L last_row
    指定被导出表要导到哪一行结束，或从被导入文件导数据时，导到哪一行结束。

    -c
    使用char类型做为存储类型，没有前缀且以"\t"做为字段分割符，以"\n"做为行分割符。

    -w
    和-c类似，只是当使用Unicode字符集拷贝数据时使用，且以nchar做为存储类型。

    -t field_term
    指定字符分割符，默认是"\t"。

    -r row_term
    指定行分割符，默认是"\n"。

    -S server_name[ \instance_name]
    指定要连接的SQL Server服务器的实例，如果未指定此选项，BCP连接本机的SQL Server默认实例。如果要连接某台机器上的默认实例，只需要指定机器名即可。

    -U login_id
    指定连接SQL Sever的用户名。

    -P password
    指定连接SQL Server的用户名密码。

    -T
    指定BCP使用信任连接登录SQL Server。如果未指定-T，必须指定-U和-P。

    -k
    指定空列使用null值插入，而不是这列的默认值。

cmd：bcp.exe 表名 out 生成文件路径名 -n -S 127.0.0.1 -T "\t" -c
cmd: bcp "select * from 表名" queryout D:\t3.txt -n -S 127.0.0.1 -U sa -P zxcvbASDFG123 -t -c

- C# 调用exe程序。
<pre>
public static string[] RunCmd(string cmd, string args)
        {
            string[] res = new string[2];
            var p = CreateCmdProcess(cmd, args);
            res[0] = p.StandardOutput.ReadToEnd();
            res[1] = p.ExitCode();
            p.Close();
            return res;
        }
 
        public static System.Diagnostics.Process CreateCmdProcess(string cmd, string args)
        {
            var pStartInfo = new System.Diagnostics.ProcessStartInfo(cmd);
            pStartInfo.Arguments = args;
            pStartInfo.CreateNoWindow = false;
            pStartInfo.UseShellExecute = false;
            pStartInfo.RedirectStandardError = true;
            pStartInfo.RedirectStandardInput = true;
            pStartInfo.RedirectStandardOutput = true;
            return System.Diagnostics.Process.Start(pStartInfo);
        }
</pre>

如果ExitCode为零则导入/导出成功。
如果ExitCode为一则导入/导出失败。



