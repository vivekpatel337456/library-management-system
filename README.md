# library-management-system
## Description
The **Library Management System** is a database-driven application designed to manage library resources efficiently.  
It helps librarians and users handle book records, issue and return transactions, and member information in a streamlined way.

## Database Information
This repository includes a **SQL Server database backup** file named `LibrarySystem.bak`.  
You can restore it in **Microsoft SQL Server Management Studio (SSMS)** to explore or use the database.

###  How to Restore the Database
1. Open **SQL Server Management Studio (SSMS)**.
2. Connect to your SQL Server instance.
3. Right-click on **Databases → Restore Database**.
4. Choose **Device**, then browse and select the file `LibrarySystem.bak`.
5. Click **OK** to restore the database.

After restoration, you’ll have access to tables for:
-  Books  
-  Members  
-  Borrow/Return Transactions  
-  Fines and Reports  

##  Requirements
- Microsoft SQL Server 2019 or later  
- SQL Server Management Studio (SSMS)

##  Features
- Add, edit, and delete books and members  
- Issue and return books  
- Track book availability and due dates  
- Manage fines for late returns  
- Generate library activity reports  

##  License
This project is licensed under the [MIT License](LICENSE).

##  Author
**Vivek patel**  
 vivekpatel10323@gmail.com  
 [GitHub Profile](vivekpatel337456/library-management-system)

