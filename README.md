# JDBC-Programs
📦 JDBC Programs in Java :
This repository contains a collection of Java programs that demonstrate how to use JDBC (Java Database Connectivity) to interact with relational databases like MySQL. Each program covers essential operations including database connection, CRUD (Create, Read, Update, Delete) operations, transactions, prepared statements, batch processing, and stored procedures.

🔧 Technologies Used
• Java

• JDBC API

• MySQL (or any other relational DB)

• IntelliJ / Eclipse (for development)

• MySQL Workbench or CLI

🔄 JDBC Process (Steps to Connect Java with Database)
JDBC follows 5 main steps to connect and interact with a database:

1️⃣ Load and Register JDBC Driver
Tells Java which database driver to use.
Required only once.

java code :
Class.forName("com.mysql.cj.jdbc.Driver");

2️⃣ Establish Connection
Connect to the database using the DriverManager.

java code :
Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/dbname", "username", "password");
    
3️⃣ Create Statement
Prepare SQL query using either:

• Statement (for static queries)

• PreparedStatement (for dynamic/parameterized queries)

• CallableStatement (for stored procedures)

java code :
Statement stmt = conn.createStatement();

4️⃣ Execute Query
Use methods like executeQuery() for SELECT or executeUpdate() for INSERT, UPDATE, DELETE.

java Code :
ResultSet rs = stmt.executeQuery("SELECT * FROM users");

5️⃣ Process Results
Read data from ResultSet.

java Code :
while (rs.next()) {
    System.out.println(rs.getInt("id") + " " + rs.getString("name"));
}

6️⃣ Close Resources
Always close ResultSet, Statement, and Connection to avoid memory leaks.

java Code:
rs.close();   
stmt.close();  
conn.close();


✅ How to Run
• Add JDBC driver (e.g., mysql-connector-java.jar) to classpath
• Update DB URL, username, and password in code
• Compile and run
