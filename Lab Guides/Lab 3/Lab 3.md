# Lab 3: Building and Securing a Safe Clinical Report Search API

In this lab, participants step into a real-world healthcare scenario
where a hospital needs a secure and intelligent way to search clinical
discharge summaries using natural language. Using Microsoft SQL Server
2025, an embedding model in Microsoft Foundry, and SQL Server Management
Studio Copilot, learners build a semantic search solution inside the
database that lets staff find relevant clinical reports by meaning
rather than keywords, while protecting patient data with dynamic data
masking and role-based access control. This hands-on experience shows
how modern AI capabilities can be integrated directly into SQL Server to
build secure healthcare solutions.

## Objectives

By the end of this lab, participants will be able to:

- Enable AI and vector features in Microsoft SQL Server 2025

- Load clinical reports from Azure Blob Storage into SQL Server

- Connect SQL Server to an embedding model in Microsoft Foundry and
  generate embeddings

- Implement semantic search and compare exact and approximate (DiskANN)
  vector search

- Protect patient data using dynamic data masking and role-based access
  control

- Build a semantic search stored procedure with SQL Server Management
  Studio Copilot

## Exercise 1: Provision SQL Server on Azure VM

1.  Open browser enter +++https://portal.azure.com+++ and sign in with
    your Azure subscription account. Enter +++Azure SQL+++ in the search
    bar and select it.

    ![](./media/image1.png)

2.  Expand **SQL Server** from the left pane and select **SQL Server on
    Azure VMs** option.

    ![](./media/image2.png)

3.  Click on **Create.**

    ![](./media/image3.png)

4.  In the **Select an image offer** box, choose a SQL Server image
    (such as **Free SQL Server License: SQL Server 2025 Enterprise
    Developer on Windows Server 2025**). Select **Create SQL virtual
    machine**.

    ![](./media/image4.png)

5.  On the **Basics** tab, provide the following information and then
    click **Next: Disk**

    - **Subscription**: **@lab.CloudSubscription.Name**

    - **Resource group**: **ZAVA-Connect-RG**

    - **Virtual machine Name**: +++azuresqlvm@lab.LabInstance.Id+++

    - **Region**: **Canada Central**

    - **Availability options** – *Availability zone*.

        1.  **Zone options** – Self-selected zone

        2.  **Availability zone** - Zone 1

    - In the **Image** list, select **Free SQL Server License: SQL
      Server 2025 Enterprise Developer on Windows Server 2025** if it's
      not already selected.

    - Select **See all sizes** for the **Size** of the virtual machine
      and search for the +++E4ds_v7+++ offering.

        >[!Note] This is one of the minimum recommended VM sizes for SQL Server on Azure VMs. Be sure to clean up your resources once you're done with them to prevent any unexpected charges.

    - Enter admin details as below:

        - Username: +++sqlvmuser+++

        - Password: +++AZvmsql12345!+++

    - Under **Inbound port rules**, choose **Allow selected ports**, and
      then select **RDP (3389)** from the dropdown list.

    ![](./media/image5.png)

    ![](./media/image6.png)

    ![](./media/image7.png)

    ![](./media/image8.png)

    ![](./media/image9.png)

    ![](./media/image10.png)

6.  Keep default disk type values and click **Next: Networking**

    ![](./media/image11.png)

7.  On **Management** tab:

    - Enable **system assigned managed identity**

    - Enable **periodic assessment**

    ![](./media/image12.png)

    ![](./media/image13.png)

8.  Navigate to the **SQL Server settings** tab.

    ![](./media/image14.png)

9.  On SQL server settings page, select below values and then click on
    **Review + create.**

    - **SQL connectivity**: Public(internet)

    - **SQL authentication**: Enable

    - Username: +++sqlvmuser+++

    - Password: +++AZvmsql12345!+++

    ![](./media/image15.png)

10. Once the validation is passed, click on **Create**.

    ![](./media/image16.png)

11. Wait for the deployment to complete.

    ![](./media/image17.png)

    ![](./media/image18.png)

12. Copy the **Public IP address** to connect from SSMS in next task.

    ![](./media/image19.png)

13. Under **Networking** on the left panel, select **Network Settings**,
    then **+ Create port rule**, and then select **inbound port rule**.

    ![](./media/image20.png)

14. Under **Service**, select **MS SQL**. Ensure priority is **310** and
    name the rule +++SQL-1433+++. Select **Add**.

    ![](./media/image21.png)

    ![](./media/image22.png)

    ![](./media/image23.png)

## Exercise 2: Create Azure OpenAI resource and deploy embedding models

1.  Switch back to Azure and search for +++Azure OpenAI+++ and select it.

    ![](./media/image24.png)

2.  Click on **Create** and then select **Azure OpenAI** from the
    dropdown.

    ![](./media/image25.png)

3.  Enter the values below and click **Next**.

    - Subscription: **@lab.CloudSubscription.Name**

    - Resource Group: **ZAVA-Connect-RG**

    - Region: **East US**

    - Name: +++azsqlaoai@lab.LabInstance.Id+++

    - Pricing tier: Select **Standard S0**

    ![](./media/image26.png)

4.  Keep the default value and click **Next**.

    ![](./media/image27.png)

5.  Keep default tag and click **Next**.

    ![](./media/image28.png)

6.  Review the details and click **Create**.

    ![](./media/image29.png)

7.  Wait for the deployment successful and click on **Go to resource.**

    ![](./media/image30.png)

8.  Click on **Overview** and select **Go to Foundry portal**

    ![](./media/image32.png)

9.  Navigate to **Models** section from the left menu.

    ![](./media/image33.png)

10. Expand the **Deploy** dropdown and choose **Deploy a base model**.

    ![](./media/image34.png)

11. Search for +++text-embedding+++, select **text-embedding-ada-002**
    model.

    ![](./media/image35.png)

12. **Deploy** the model with the **Custom settings**.

    ![](./media/image36.png)

13. Set **Token per Minute Rate Limit** to **max** and click **Deploy**.

    ![](./media/image37.png)

14. Observe that the model deployment is **succeeded**.

    >[!Note] Copy the **Endpoint** and **Key** from the deployment **Details** page to Notepad. You will use them in Exercise 5.

    ![](./media/image38.png)

## Exercise 3: Create Storage Account and Store the file

1.  In the Azure portal, search for and select +++Storage Accounts+++, and
    create a new **Storage Account** by entering the following:

    - **Name**: +++sa@lab.LabInstance.Id+++

    - **Subscription**: **@lab.CloudSubscription.Name**

    - **Resource Group**: **ZAVA-Connect-RG**

    - **Region**: **Canada Central**

    - **Primary Service**: **Azure Blob Storage or Azure Data Lake Storage**

    ![](./media/image39.png)

2.  Click on **Review + Create**, then select **Create** once more.

    ![](./media/image40.png)

3.  Wait for the deployment successful and select **Go to resource**.

    ![](./media/image41.png)

4.  Expand **Data storage** from the left menu and select
    **Containers**.

    ![](./media/image42.png)

5.  Select **Add Container**.

    ![](./media/image43.png)

6.  Enter container name as +++public+++ and click on **Create**.

    ![](./media/image44.png)

7.  Select your **public** container.

    ![](./media/image45.png)

8.  Click on **Upload**.

    ![](./media/image46.png)

9.  Browse for files, and navigate to **C:\\LabFiles** folder, select the
    **clinical_reports.csv** file. Click on **Upload**.

    ![](./media/image47.png)

10. Expand **Settings**, and select **Shared access tokens**.

    ![](./media/image48.png)

11. Select **Generate SAS token and URL**, and copy the **Blob SAS
    token** to a notepad to use later in the lab.

    ![](./media/image49.png)

    ![](./media/image50.png)

## Exercise 4: Connect SQL Server 2025 via SSMS

1.  Double-click on the SSMS on the taskbar, or you can search for SSMS
    to open it.

2.  Enter the details below and click **Continue**.

    - Server name: **Azure VM public IP address that you copied
      earlier**

    - Authentication: **SQL Server Authentication**

    - Username: +++sqlvmuser+++

    - Password: +++AZvmsql12345!+++

    - Select **Trust Server certificate** checkbox

    ![](./media/image51.png)

## Exercise 5: Enable SQL Server 2025 AI Capabilities

>[!Note] For each query below, please select **New Query** in the tool bar.

1.  In **SSMS** → **New Query** → run the below query:

    ```
    CREATE DATABASE ContosoClinicalReports;
    GO
    USE ContosoClinicalReports;
    GO
    ```

    ![](./media/image52.png)

2.  Run below query to enable outbound REST.

    ```
    USE master;
    GO
    sp_configure 'external rest endpoint enabled', 1;
    GO
    RECONFIGURE WITH OVERRIDE;
    GO
    ```

    ![](./media/image53.png)

3.  Run below query to **enable preview features in database.** This
    enables VECTOR type, VECTOR INDEX, AI_GENERATE_EMBEDDINGS and
    VECTOR_SEARCH

    ```
    USE ContosoClinicalReports;
    GO
    ALTER DATABASE SCOPED CONFIGURATION
    SET PREVIEW_FEATURES = ON;
    GO
    ```

    ![](./media/image54.png)

4.  Run below query to create ClinicalReports table

    ```
    CREATE TABLE dbo.ClinicalReports
    (
        ReportID      INT           NOT NULL PRIMARY KEY,
        AgeGroup      NVARCHAR(50)  NULL,
        Department    NVARCHAR(100) NULL,
        ReportDate    DATE          NULL,
        ReportText    NVARCHAR(MAX) NULL,   -- discharge summary / note text
        PatientMRN    NVARCHAR(20)  NULL,   -- will be masked later
        Diagnosis     NVARCHAR(500) NULL
    );
    GO
    ```

    ![](./media/image55.png)

5.  Run below query to **Create Master Key.**

    >[!Note] If you have used different password then replace the password in the query below.

    ```
    USE ContosoClinicalReports;
    GO
    IF NOT EXISTS (SELECT 1 FROM sys.symmetric_keys WHERE name = '##MS_DatabaseMasterKey##')
    BEGIN
        CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'AZvmsql12345!';
    END
    GO
    ```

    ![](./media/image56.png)

6.  Run below query to create Database Scoped Credential.

    >[!Note] Replace all three `<Endpoint>` placeholders with the **Endpoint** from the deployment Details page that you copied in Exercise 2, and add a `/` at the end (for example, `https://user1-12345678-1234-resource.services.ai.azure.com/`). Replace `<Key>` with the **Key** from the same page.

    ```
    USE ContosoClinicalReports;
    GO
    IF EXISTS (SELECT 1 FROM sys.database_scoped_credentials WHERE name = '<Endpoint>')
        DROP DATABASE SCOPED CREDENTIAL [<Endpoint>];
    GO
    CREATE DATABASE SCOPED CREDENTIAL [<Endpoint>]
    WITH
        IDENTITY = 'HTTPEndpointHeaders',
        SECRET   = '{"api-key":"<Key>"}';
    GO
    ```

    ![](./media/image57.png)

7.  Run below query to create External Model.

    >[!Note] Replace both `<Endpoint>` placeholders with the same value you used in the previous step, including the trailing `/`. The deployment name `text-embedding-ada-002` must match the name of the model you deployed in Exercise 2.

    ```
    USE ContosoClinicalReports;
    GO
    IF EXISTS (SELECT 1 FROM sys.external_models WHERE name = 'ClinicalEmbeddingModel')
        DROP EXTERNAL MODEL ClinicalEmbeddingModel;
    GO
    CREATE EXTERNAL MODEL ClinicalEmbeddingModel
    WITH (
        LOCATION   = '<Endpoint>openai/deployments/text-embedding-ada-002/embeddings?api-version=2023-05-15',
        API_FORMAT = 'Azure OpenAI',
        MODEL_TYPE = EMBEDDINGS,
        MODEL      = 'text-embedding-ada-002',
        CREDENTIAL = [<Endpoint>],
        PARAMETERS = '{"sql_rest_options":{"retry_count":10}}'
    );
    GO
    ```

    ![](./media/image58.png)

    >[!Note] If the embedding test in Exercise 6 returns a **404** error, check that the Endpoint was copied from the deployment **Details** page and that the deployment name is **text-embedding-ada-002**. A **401** error means the key is incorrect. Correct the value and run steps 6 and 7 again; both queries can be safely re-run.

8.  Run below query to create Credential for Blob Storage.

    >[!Note] Replace the SECRET value with Storage account SAS token.

    ```
    -- Create a credential for Blob storage
    CREATE DATABASE SCOPED CREDENTIAL ClinicalReportsBlobCred
    WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
        SECRET = '<Paste the SAS Token>';
    GO
    ```

    ![](./media/image59.png)

9.  Run below query to create the external data source credential.

    >[!Note] Replace the Location value with your storage account name.

    ```
    -- Now create the external data source using that credential
    CREATE EXTERNAL DATA SOURCE ClinicalReportsBlob
    WITH (
        TYPE = BLOB_STORAGE,
        LOCATION = 'https://sa@lab.labInstance.ID.blob.core.windows.net/public',
        CREDENTIAL = ClinicalReportsBlobCred
    );
    GO
    ```

    ![](./media/image60.png)

10. Run below query to bulk insert:

    ```
    TRUNCATE TABLE dbo.ClinicalReports;
    GO
    BULK INSERT dbo.ClinicalReports
    FROM 'clinical_reports.csv'
    WITH
    (
        DATA_SOURCE       = 'ClinicalReportsBlob',
        FORMAT            = 'CSV',
        FIRSTROW          = 2,
        FIELDTERMINATOR   = ',',
        ROWTERMINATOR     = '0x0a',
        FIELDQUOTE        = '"',
        CODEPAGE          = '65001',
        TABLOCK
    );
    GO
    ```

    ![](./media/image61.png)

11. Run below query to verify the table data:

    ```
    SELECT COUNT(*) FROM dbo.ClinicalReports;
    ```

    ![](./media/image62.png)

## Exercise 6: Azure OpenAI Integration (SQL Server 2025 Pattern)

1.  Run below query to test the embeddings

    ```
    SELECT AI_GENERATE_EMBEDDINGS
    (
    N'Patient with fever and cough'
    USE MODEL ClinicalEmbeddingModel
    ) AS Emb;
    GO
    ```

    ![](./media/image63.png)

## Exercise 7: Create Embeddings Table

1.  Run below query

    ```
    DROP TABLE IF EXISTS dbo.ReportEmbeddings;
    GO

    CREATE TABLE dbo.ReportEmbeddings
    (
        ReportID INT PRIMARY KEY,
        Embedding VECTOR(1536)
    );
    GO
    ```

    ![](./media/image64.png)

2.  Run below query

    ```
    INSERT INTO dbo.ReportEmbeddings (ReportID, Embedding)
    SELECT ReportID,
        AI_GENERATE_EMBEDDINGS (ReportText USE MODEL ClinicalEmbeddingModel)
    FROM dbo.ClinicalReports;
    GO
    ```

    ![](./media/image65.png)

    >[!Note] As the number of rows are too much, session can be interrupted sometimes. In this case, you can load the embeddings in two batches. First load 100 rows and then again 100 rows with the help of below query: (Run the below query twice to load 200 records)

    ```
    INSERT INTO dbo.ReportEmbeddings (ReportID, Embedding)
    SELECT TOP (100) ReportID,
        AI_GENERATE_EMBEDDINGS (ReportText USE MODEL ClinicalEmbeddingModel)
    FROM dbo.ClinicalReports
    WHERE ReportID NOT IN (SELECT ReportID FROM dbo.ReportEmbeddings);
    ```

    You can check how many rows are processed:

    ```
    SELECT COUNT(*) AS ProcessedReports
    FROM dbo.ReportEmbeddings;
    ```

    ![](./media/image66.png)

## Exercise 8: Create Vector Index (DiskANN) and Exact vs ANN Search

1.  Run below query to create vector index

    ```
    CREATE VECTOR INDEX IX_ReportEmbeddings
    ON dbo.ReportEmbeddings (Embedding)
    WITH (METRIC = 'cosine', TYPE = 'diskann');
    GO
    ```

    ![](./media/image67.png)

2.  Run below query for exact search

    ```
    DECLARE @query NVARCHAR(MAX) =
    N'post-operative wound infection';

    DECLARE @qvec VECTOR(1536);
    SELECT @qvec = AI_GENERATE_EMBEDDINGS(@query USE MODEL ClinicalEmbeddingModel);
    SELECT TOP 5
        r.ReportID,
        r.Department,
        VECTOR_DISTANCE('cosine', @qvec, e.Embedding) AS Distance
    FROM dbo.ReportEmbeddings e
    JOIN dbo.ClinicalReports r ON r.ReportID = e.ReportID
    ORDER BY Distance ASC;
    ```

    ![](./media/image68.png)

3.  Run the query to ANN Search (DiskANN)

    ```
    USE ContosoClinicalReports;   -- use your exact DB name
    GO

    -- 1) Doctor query
    DECLARE @prompt NVARCHAR(MAX) =
    N'post-operative wound infection with fever and pain';

    -- 2) Create the query embedding
    DECLARE @qvec VECTOR(1536);
    SELECT @qvec = AI_GENERATE_EMBEDDINGS(@prompt USE MODEL ClinicalEmbeddingModel);

    -- 3) ANN search using VECTOR_SEARCH (DiskANN index recommended)
    SELECT TOP (5)
        r.ReportID,
        r.Department,
        r.ReportDate,
        LEFT(r.ReportText, 250) AS ReportPreview,
        s.distance AS CosineDistance,
        CAST(1.0 - s.distance AS DECIMAL(19,6)) AS Similarity
    FROM VECTOR_SEARCH(
            TABLE      = dbo.ReportEmbeddings AS t,
            COLUMN     = Embedding,
            SIMILAR_TO = @qvec,
            METRIC     = 'cosine',
            TOP_N      = 5
        ) AS s
    JOIN dbo.ReportEmbeddings e
    ON t.ReportID = e.ReportID
    JOIN dbo.ClinicalReports r
    ON r.ReportID = e.ReportID
    ORDER BY s.distance ASC;
    GO
    ```

    ![](./media/image69.png)

4.  Run below query to measure recall (Exact vs ANN)

    ```
    CREATE OR ALTER PROCEDURE dbo.MeasureRecall
    @query NVARCHAR(MAX),
    @top INT = 5
    AS
    BEGIN
        DECLARE @qvec VECTOR(1536);
        SELECT @qvec = AI_GENERATE_EMBEDDINGS(@query USE MODEL ClinicalEmbeddingModel);
        WITH exact AS (
            SELECT TOP (@top) ReportID
            FROM dbo.ReportEmbeddings
            ORDER BY VECTOR_DISTANCE('cosine', @qvec, Embedding)
        ),
        ann AS (
            SELECT TOP (@top) t.ReportID
            FROM VECTOR_SEARCH(
                TABLE = dbo.ReportEmbeddings AS t,
                COLUMN = Embedding,
                SIMILAR_TO = @qvec,
                METRIC = 'cosine',
                TOP_N = @top
            ) AS s
        )
        SELECT COUNT(*) * 1.0 / @top AS Recall
        FROM exact
        WHERE ReportID IN (SELECT ReportID FROM ann);
    END
    GO
    ```

    ![](./media/image70.png)

## Exercise 9: Apply Masking + RBAC

1.  Run the query

    ```
    ALTER TABLE dbo.ClinicalReports
    ALTER COLUMN PatientMRN NVARCHAR(20)
    MASKED WITH (FUNCTION = 'partial(2,"XXX",0)');
    GO
    CREATE ROLE HospitalStaffRole;
    GRANT SELECT ON dbo.ClinicalReports TO HospitalStaffRole;
    GO
    ```

    ![](./media/image71.png)

## Exercise 10: Build the Core Search Stored Procedure with SSMS Copilot

**Goal**: Create the semantic search logic — use free SSMS Copilot to
speed up coding.

1.  In SSMS → **Tools** → **Options** → **Copilot** → Sign in with your GitHub
    account.

    ![](./media/image72.png)

2.  New query window → open Copilot chat pane or type /copilot

3.  Change the chat model to **Claude Haiku 4.5** (or any other available
    model) and ask Copilot:

    +++Create a stored procedure dbo.SearchClinicalReports with a parameter @SearchText NVARCHAR(MAX). Store AI_GENERATE_EMBEDDINGS(@SearchText USE MODEL ClinicalEmbeddingModel) in a VECTOR(1536) variable. Then join dbo.ReportEmbeddings to dbo.ClinicalReports on ReportID and return the TOP 5 rows with ReportID, Department, Diagnosis, PatientMRN, LEFT(ReportText, 250) AS ReportPreview and VECTOR_DISTANCE('cosine', the query vector, Embedding) AS CosineDistance, ordered by CosineDistance ascending. Use VECTOR_DISTANCE only, not VECTOR_SEARCH.+++

    ![](./media/image73.png)

4.  Open a new query and click **Apply** on the Copilot response, and
    then run the query

    ![](./media/image74.png)

    ![](./media/image75.png)

## Conclusion

By completing this lab, participants provisioned SQL Server 2025 on an
Azure VM, loaded clinical reports from Azure Blob Storage, and connected
the database to an embedding model in Microsoft Foundry to generate
vector embeddings. They implemented semantic search with exact and
DiskANN-based approximate search, protected patient identifiers with
dynamic data masking and role-based access control, and used SSMS
Copilot to build a reusable semantic search stored procedure. Together,
these steps show how SQL Server 2025 brings AI-powered, privacy-aware
search directly into the database.
