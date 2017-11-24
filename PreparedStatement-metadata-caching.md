Two changes were implemented in the driver that enhance the performance which will discuss in here.
Since version 6.1.6-preview, an improvement in performance was implemented through minimizing server round trips to Sql Server. Previously, for every prepareStatement query, a call to unprepare was also sent.
For example for a query like:
```
   SQLServerPreparedStatement pstmt = (SQLServerPreparedStatement) connection.prepareStatement("insert into table 
   values(?)");
   for (int i = 0; i < 5; i++) {
     pstmt.setString(1, "hello");
     pstmt.execute();
     pstmt.close();
   }
```

Profiler would show the following output:
```
declare @p1 int set @p1=1 exec sp_prepexec @p1 output,N'@P0 int',N'select * from pstmtTable where col1 =@P0        ',0 select @p1
exec sp_unprepare 1
declare @p1 int set @p1=2 exec sp_prepexec @p1 output,N'@P0 int',N'select * from pstmtTable where col1 =@P0        ',0 select @p1
exec sp_unprepare 2
...
```

After version 6.1.6-preview and merging pr [#166](https://github.com/Microsoft/mssql-jdbc/issues/166), driver is batching unprepare queries up to the threshold `ServerPreparedStatementDiscardThreshold` which has default value of 10.

Note: Users can change the default value by the following APIs:

One more 

As of 6.3.0-preview version, Microsoft JDBC driver for SQL Server supports prepared statement caching. 
Prior to v6.3.0-preview, if one executes a query such as:

SQLServerPreparedStatement pstmt = (SQLServerPreparedStatement) connection.prepareStatement("insert into table values(?)");
        for (int i = 0; i < 5; i++) {
            pstmt.setString(1, "hello");
            pstmt.execute();
}