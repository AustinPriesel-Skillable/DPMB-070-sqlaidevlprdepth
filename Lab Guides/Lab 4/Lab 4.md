# Lab 4: Building a Secure Inventory System with SQL Server 2025, GitHub Copilot, and Data APIs

In today's retail and warehouse environments, businesses need fast,
secure, and intelligent ways to manage inventory data. In this hands-on
lab, you step into the role of a database developer working for a
growing retail company that wants to modernize its inventory system.
Using SQL Server 2025, GitHub Copilot, and Data API Builder, you build
SmartInventoryDB from scratch, use AI assistance to generate queries and
stored procedures, apply role-based security and data masking, and
expose inventory data as REST and GraphQL APIs for application
integration. This lab demonstrates how modern SQL development goes
beyond writing queries — it brings together AI assistance, security, and
API-driven architecture.

## Objectives

By completing this lab, participants will be able to:

- Connect to SQL Server 2025 from VS Code using the MSSQL extension

- Create the SmartInventoryDB database with a schema and a Products
  table

- Generate SQL queries and a stored procedure using GitHub Copilot

- Implement role-based security in SQL Server 2025

- Apply Dynamic Data Masking and test UNMASK permissions

- Expose the Products table as REST and GraphQL APIs using Data API
  Builder and test them in the browser and the Nitro playground

## Exercise 1: Connect SQL Server 2025 on VS Code

1.  Open **Visual Studio Code** and navigate to the **Extensions**
    section from the left pane.

2.  Search for +++MSSQL+++ Extension and click on **Install**. The MSSQL
    extension allows VS Code to connect and run queries against SQL
    Server.

    ![](./media/image1.png)

3.  Click on **Close** if welcome screen appears.

    ![](./media/image2.png)

4.  To create the connection, open the **connection** dialog.

    ![](./media/image3.png)

5.  On the Connection Dialog, enter the **Server Name** as the **Public
    IP address** of the VM that you have copied earlier followed by a
    comma and default port number (1433). You can see the example below:

    **Your Public IP address,1433**

    ![](./media/image4.png)

6.  Select **Authentication** type as **SQL Login** and enter the
    **username** as +++sqlvmuser+++ and **password** as +++AZvmsql12345!+++
    that you have created in the VM in Lab 1.

7.  Initially, you can enter the database name as +++master+++. Click on
    **Connect**.

    ![](./media/image5.png)

8.  Enable the **Trust Server Certificate**.

    ![](./media/image6.png)

9.  You should now see your server in the SQL Server panel.

    ![](./media/image7.png)

## Exercise 2: Copilot Experiences for Schema Design & Query Generation

### Task 1: Create a Database

1.  **Right-click** on the Server and select **New Query** option.

    ![](./media/image8.png)

2.  Create a **new database** by entering the below query in the editor
    and click on **Run** button to execute the query.

    ```
    CREATE DATABASE SmartInventoryDB;
    GO
    USE SmartInventoryDB;
    ```

    ![](./media/image9.png)

3.  You should now see "Commands completed successfully". To verify the
    database, expand the **Databases** section (You might need to
    refresh it once).

    ![](./media/image10.png)

### Task 2: Create a Schema and a Table

4.  Select the **SmartInventoryDB** and open a **new query** editor.

    ![](./media/image11.png)

5.  Enter the below query. This will create a **schema** as '**core**'
    and a **table** as '**Products**' with some columns:

    ```
    CREATE SCHEMA core;
    GO

    CREATE TABLE core.Products (
        ProductID INT PRIMARY KEY IDENTITY(1,1),
        ProductName NVARCHAR(100),
        Category NVARCHAR(50),
        Price DECIMAL(10,2),
        StockQuantity INT,
        CreatedDate DATETIME DEFAULT GETDATE()
    );
    ```

    Click on **Run** to execute the query.

    ![](./media/image12.png)

6.  Once you see the output as commands completed successfully,
    **refresh** the database from the left pane and expand the
    **Tables** section to see the new **Products** table.

    ![](./media/image13.png)

7.  Insert **Sample data** as per the columns you have created in the
    previous step. **Execute** the query and you'll see the number of
    rows affected as the output:

    ```
    INSERT INTO core.Products (ProductName, Category, Price, StockQuantity)
    VALUES
    ('Laptop', 'Electronics', 75000, 5),
    ('Mouse', 'Electronics', 500, 50),
    ('Office Chair', 'Furniture', 8000, 8);
    ```

    ![](./media/image14.png)

### Task 3: Use Copilot to generate SQL query

Generate queries using natural language and improve productivity.

8.  To access copilot features in VS Code, you need to **sign in** with
    your GitHub account. Navigate to **Settings** from the left-bottom
    pane and **sign in to sync settings**.

    ![](./media/image15.png)

9.  Enter the **GitHub account** credentials and click on **Sign in**.

    ![](./media/image16.png)

10. You can now switch back to the **VS Code** and check you're signed
    in.

    ![](./media/image17.png)

11. Now, generate a query using copilot. Enter the **comment** given
    below and press **Enter**. Wait for the copilot suggestions.

    ```
    -- Using table core.Products with columns ProductName and StockQuantity
    -- Find products where StockQuantity is less than 50
    ```

    ![](./media/image18.png)

12. Press **Tab** to accept the copilot **suggestions**. Copilot reads
    your comment and generates SQL query automatically.

    Once the query is accepted, you can proceed with executing the
    command.

    ![](./media/image19.png)

13. Based on the comment and the query generated by copilot, you can see
    the output of two products that are having the StockQuantity less
    than 50.

    ![](./media/image20.png)

### Task 4: Use Copilot Chat to create a Stored Procedure

14. From the top of the VS Code, open a **new copilot chat**.

    ![](./media/image21.png)

15. **Important:** Make sure **Agent** mode is selected and you can
    select the model as per your requirements.

16. Enter the **prompt** to create a stored procedure under the
    SmartInventoryDB:

    ```
    We are using SQL Server 2025.
    Database: SmartInventoryDB
    Table: core.Products
    Columns: ProductID (INT, Primary Key), ProductName (NVARCHAR), Price (DECIMAL), StockQuantity (INT)
    Write a stored procedure named core.RestockProduct that:
    - Accepts @ProductID INT
    - Accepts @QuantityToAdd INT
    - Increases StockQuantity by @QuantityToAdd
    - Returns a message if product does not exist
    - Prevents negative quantity input
    ```

    ![](./media/image22.png)

17. You will see a query is generated to create a stored procedure.
    Click on **Apply in Editor.**

    ![](./media/image23.png)

18. VS Code will ask you that you want to open the query in the new
    editor or the existing one. You can select **New untitled editor**.

    ![](./media/image24.png)

19. Once added in the Editor, Execute the query and make sure you see
    the commands completed successfully as the output.

    ![](./media/image25.png)

### Task 5: Verify the Stored Procedure

**Verify Existing Product Data:**

20. Open a **new query** editor for the **SmartInventoryDB**.

    ![](./media/image26.png)

21. **Execute** the below query. This will check the current stock and
    note down the current **StockQuantity**.

    ```
    SELECT ProductID, ProductName, StockQuantity
    FROM core.Products
    WHERE ProductID = 1;
    ```

    ![](./media/image27.png)

22. The output shows the current StockQuantity as 5.

    ![](./media/image28.png)

    **Execute the Stored Procedure:** Now, we will restock the product.

23. Execute the stored procedure with the below given query.

    ```
    EXEC core.RestockProduct
    @ProductID = 1,
    @QuantityToAdd = 10;
    ```

    - **@ProductID** = 1 — Which product we are restocking

    - **@QuantityToAdd** = 10 — How many units we are adding

    **Check the output where you'll see the QuantityAdded = 10 and
    NewStockQuantity = 15.**

    ![](./media/image29.png)

24. You can verify the updated stock again.

    ```
    SELECT ProductID, ProductName, StockQuantity
    FROM core.Products
    WHERE ProductID = 1;
    ```

    After running the command, you will see that StockQuantity is now
    increased by 10 as earlier it was 5. This confirms that stored
    procedure works correctly.

    ![](./media/image30.png)

## Exercise 3: Security & Governance with SQL Server 2025

Goal - Apply role-based access and masking

### Task 1: Assign a Role and add a user in the database

1.  **Right-click** on the SmartInventoryDB and select **New Query**
    option.

    ![](./media/image31.png)

2.  Run the query to assign a role. This command creates a database role
    named **InventoryViewer** and grants it permission to read (SELECT)
    data from the **core.Products** table.

    ```
    CREATE ROLE InventoryViewer;
    GRANT SELECT ON core.Products TO InventoryViewer;
    ```

    **Execute** the command.

    ![](./media/image32.png)

3.  We cannot verify this role because a role cannot execute the
    queries. Only a user can. **Create a login for a InventoryUser** and
    **Execute** the query:

    ```
    CREATE LOGIN InventoryUser WITH PASSWORD = 'StrongPassword@123';
    ```

    ![](./media/image33.png)

4.  Now, create the **Database User**. A login allows access to SQL
    Server. A user allows access to a specific database. Roles work at
    the database level, so the user must exist inside the database
    first.

    ```
    CREATE USER InventoryUser
    FOR LOGIN InventoryUser;
    ```

    **Execute** the query:

    ![](./media/image34.png)

5.  You can now add this user to the Role. Run the below query:

    ```
    ALTER ROLE InventoryViewer
    ADD MEMBER InventoryUser;
    ```

    ![](./media/image35.png)

### Task 2: Verify Permission Restriction for the User

6.  **Verify as Admin (Current Login):** Run the given query

    ```
    SELECT ProductID, ProductName, StockQuantity
    FROM core.Products;
    ```

    Admin has the unrestricted access so you will be having full data
    visibility.

    ![](./media/image36.png)

7.  **Verify as InventoryUser (Role Member):**

    ```
    EXECUTE AS USER = 'InventoryUser';
    SELECT ProductID, ProductName, StockQuantity
    FROM core.Products;
    REVERT;
    ```

    **What This Proves?**

    - InventoryUser can **SELECT** because of InventoryViewer role.

    - If you did NOT grant UPDATE/DELETE — those operations should fail.

    ![](./media/image37.png)

8.  **Test Permission Restriction:**

    ```
    EXECUTE AS USER = 'InventoryUser';
    UPDATE core.Products
    SET StockQuantity = 100
    WHERE ProductID = 1;
    REVERT;
    ```

    When executed, you'll receive 'Permission denied' error. Roles
    simplify permission management. Instead of granting permissions to
    each user, we grant them to a role and add user to that role.

    **You have NOT granted UPDATE/DELETE, hence this operation failed.**

    ![](./media/image38.png)

### Task 3: Dynamic Data Masking and Verify Unmask permission

9.  Run this query:

    ```
    ALTER TABLE core.Products
    ALTER COLUMN Price
    ADD MASKED WITH (FUNCTION = 'default()');
    ```

    This command modifies the **core.Products** table to apply a dynamic
    data mask on the **Price** column, so users without proper permission
    will see a masked (hidden) value instead of the actual price.

    ![](./media/image39.png)

10. **Verify as Admin (Unmasked View):** Run the below query

    ```
    SELECT ProductName, Price
    FROM core.Products;
    ```

    **You will see real price values because SQL Server shows actual data
    to user with unmask permission.**

    ![](./media/image40.png)

11. **Verify as Restricted User:** Now, test using your database user
    (InventoryUser)

    ```
    EXECUTE AS USER = 'InventoryUser';

    SELECT ProductName, Price
    FROM core.Products;

    REVERT;
    ```

    Because you used FUNCTION = 'default()', this will hide the
    numeric values for the masked column, i.e., Price.

    ![](./media/image41.png)

12. **Grant UNMASK Permission Temporarily:**

    ```
    GRANT UNMASK TO InventoryUser;
    ```

    ![](./media/image42.png)

13. After providing the unmask permission, you can test again. Now, the
    real price will be visible. This mainly reinforces the security
    concept.

    ```
    EXECUTE AS USER = 'InventoryUser';
    SELECT ProductName, Price
    FROM core.Products;
    REVERT;
    ```

    ![](./media/image43.png)

    >[!Note] If you are not able to see the masked value as 0, run this query: +++REVOKE UNMASK FROM InventoryUser;+++ and test again with the Step 11 query.

## Exercise 4: Exposing SQL Data to AI Applications using Data API Builder

Allow external applications to access database.

1.  Open a **New terminal** in VS Code.

    ![](./media/image44.png)

2.  Install **Data API Builder** with the help of this command:

    ```
    dotnet tool install --global Microsoft.DataApiBuilder
    ```

    ![](./media/image45.png)

    ![](./media/image46.png)

3.  Navigate to **File Explorer** and create **a new folder**.

    ![](./media/image47.png)

4.  Name the folder as +++SQLDB+++

    ![](./media/image48.png)

5.  Switch back to **VS Code** and click on **Open folder** from the
    explorer.

    ![](./media/image49.png)

6.  Select the **SQLDB** folder to open in the VS Code.

    ![](./media/image50.png)

7.  Once you have opened the folder, check the connection as it might
    get disconnected. If you see a red dot, this means it is
    disconnected.

    To **connect** again, click on the Server and enter the password as
    +++AZvmsql12345!+++ that you have mentioned in the VM for the Server and
    press **Enter**.

    ![](./media/image51.png)

8.  Green represents that the server is connected.

    ![](./media/image52.png)

9.  Open a **new Terminal**.

    ![](./media/image53.png)

10. Inside a new folder, initialize the config file. This command
    **initializes a new Data API Builder project configuration** for a
    Microsoft SQL Server database.

    ```
    dab init --database-type mssql
    ```

    ![](./media/image54.png)

11. You will notice that under SQLDB folder, a new **dab-config.json**
    file is created.

    ![](./media/image55.png)

12. Open the file and find the **Connection String**. Within the double
    quotes, enter this connection string and replace Public IP address
    in the Server and make sure UserID and password are correct.

    ```
    Server=<Public IP Address>,1433;Database=SmartInventoryDB;User ID=sqlvmuser;Password=AZvmsql12345!;TrustServerCertificate=True;
    ```

    ![](./media/image56.png)

    ![](./media/image57.png)

13. Edit the dab-config.json file. Replace the last empty **entities**
    with the below json. It should be like this:

    ```
    "entities": {
      "Products": {
        "source": "core.Products",
        "permissions": [
          {
            "role": "anonymous",
            "actions": [ "read" ]
          }
        ]
      }
    }
    ```

    ![](./media/image58.png)

    ![](./media/image59.png)

14. Make sure to change the **authentication provider** as
    "**StaticWebApps**"

    ![](./media/image60.png)

15. Make sure your dab-config.json file looks like this:

    ```
    {
      "$schema": "https://github.com/Azure/data-api-builder/releases/download/v1.7.93/dab.draft.schema.json",
      "data-source": {
        "database-type": "mssql",
        "connection-string": "Server=20.63.91.33,1433;Database=SmartInventoryDB;User ID=sqlvmuser;Password=AZvmsql12345!;TrustServerCertificate=True;",
        "options": {
          "set-session-context": false
        }
      },
      "runtime": {
        "rest": {
          "enabled": true,
          "path": "/api",
          "request-body-strict": true
        },
        "graphql": {
          "enabled": true,
          "path": "/graphql",
          "allow-introspection": true
        },
        "mcp": {
          "enabled": true,
          "path": "/mcp"
        },
        "host": {
          "cors": {
            "origins": [],
            "allow-credentials": false
          },
          "authentication": {
            "provider": "StaticWebApps"
          },
          "mode": "development"
        }
      },
      "entities": {
        "Products": {
          "source": "core.Products",
          "permissions": [
            {
              "role": "anonymous",
              "actions": [ "read" ]
            }
          ]
        }
      }
    }
    ```

16. **Start Data API Builder.** Run the command below in the terminal.
    `dab start` reads your configuration file (dab-config.json), connects
    to SmartInventoryDB, and starts a local web server that exposes the
    Products table as REST and GraphQL endpoints.

    ```
    dab start
    ```

    >[!Note] Make sure you don't close this terminal. You can expand or collapse if needed.

    ![](./media/image61.png)

    ![](./media/image62.png)

17. Open your browser and navigate to this URL. You should see JSON
    output. This means that now SQL is exposed as REST API.

    +++http://localhost:5000/api/Products+++

    ![](./media/image63.png)

18. Now, it's time to test GraphQL. Navigate to VS Code. Find the
    graphql mode as **production**. You need to update it as
    **development**. When DAB runs in **production mode**, it disables
    the GraphQL UI (Playground).

    ![](./media/image64.png)

    ![](./media/image65.png)

19. Expand the terminal if it is collapsed and press **Ctrl + C** to
    shut down the dab that you have started using dab start command.

    Once you press Ctrl+C, you will see that application is shutting down.

    ![](./media/image66.png)

20. Again, start the Data API Builder:

    ```
    dab start
    ```

    ![](./media/image67.png)

    ![](./media/image68.png)

21. Navigate to your browser and enter the GraphQL URL:

    +++http://localhost:5000/graphql+++

    The **Nitro page** you are seeing is actually the **GraphQL Playground
    interface** provided by Data API Builder. You can think of it like
    SSMS for SQL or Postman for APIs.

    Click on **Browse Schema** on the Homepage and Navigate to
    **Operation** tab.

    ![](./media/image69.png)

22. Inside the **Nitro** interface, in the left panel – write the below
    query and click on **Run**.

    ```
    query {
      products {
        items {
          ProductID
          ProductName
          Category
          Price
          StockQuantity
          CreatedDate
        }
      }
    }
    ```

    >[!Note] If you remember, we have specified the table name as 'Products' — with capital P — and here, in the query, we are writing it as 'products'. The reason is that DAB automatically generates GraphQL entities in lowercase (unless explicitly configured).

    So even though your table is: **Products**

    Your GraphQL entity is: **products**

    ![](./media/image70.png)

23. You should see results on the right side. If your table has data, it
    will return the rows. When you run that query, GraphQL translates
    your query into a SQL query automatically.

    You will see the Products table data from the database including all
    the products – Laptop, Office Chair, Mouse…

    ![](./media/image71.png)

## Conclusion

In this lab, you created the SmartInventoryDB inventory database, used
GitHub Copilot to speed up query and stored procedure development, and
secured the data with role-based access and Dynamic Data Masking. You
then exposed the Products table as REST and GraphQL endpoints with Data
API Builder. Together, these steps show how modern SQL development
brings database design, AI assistance, governance, and API integration
into one workflow.
