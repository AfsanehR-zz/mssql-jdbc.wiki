As of 6.3.0 JDBC driver added support for sql_variant datatype. Assuming one has table with sql_variant column as:

`CREATE TABLE sampleTable (col1 sql_variant)`

A sample script to insert values using statement:

`Statement stmt = connection.createStatement(); `          
`stmt.execute("insert into sampleTable values (1)");`

Inserting value using prepared statement:

`PreparedStatement pstmt = con.prepareStatement("insert into sampleTable values (?)");`    
`pstmt.setObject(1, 1);`     
 `pstmt.execute();`

If you know the underlying type being passed, you can use the respective setter. For instance if you want to insert an integer value, you could use pstmt.setInt();

`PreparedStatement pstmt = con.prepareStatement("insert into table values (?)");  `     
`pstmt.setInt (1, 1);`       
`pstmt.execute();`

For reading values from table, you can use the respective getter, if you know the underlying or getObject() or getString methods:
`SQLServerResultSet rs = (SQLServerResultSet) stmt.executeQuery("select * from sampleTable ");`      
`rs.next();`             
`rs.getInt(1); //or rs.getString(1); or rs.getObject(1);`


Limitations of sql_variant datatype:


