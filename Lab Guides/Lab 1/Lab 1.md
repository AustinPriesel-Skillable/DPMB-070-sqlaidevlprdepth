# Lab 1: Contoso Medical College Hospital SQL-Semantic Case Retrieval Agent

In this lab, participants work with a realistic healthcare scenario at Contoso Medical College Hospital, where doctors need to quickly retrieve clinically similar patient cases using natural language queries. Instead of relying only on traditional keyword search, the hospital aims to implement a SQL-first semantic case retrieval system using SQL Server 2025 integrated with Azure OpenAI. By generating and storing vector embeddings directly inside the database, the solution enables intelligent, context-aware clinical search — transforming SQL Server into an AI-enabled healthcare data platform.

### Objectives

- Provision and configure SQL Server 2025 on Azure VM
- Create and configure an Azure OpenAI embedding model
- Enable AI and vector capabilities inside SQL Server
- Generate and store vector embeddings for patient case summaries
- Implement semantic similarity search using VECTOR_DISTANCE
- Combine vector search with relational clinical filters
- Compare traditional keyword search with semantic search


## Exercise 1: Provision SQL Server on Azure VM

1. Open the browser, enter the Azure SQL hub at +++https://portal.azure.com+++ and sign in with your Azure subscription account.

    Username: +++@lab.CloudPortalCredential(User1).Username+++

    TAP: +++@lab.CloudPortalCredential(User1).AccessToken+++

1. Enter `Azure SQL` in the search bar and select it.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image1.png)

1. From the left pane, expand **SQL Server** and select **SQL Server on Azure VMs** option.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image2.png)

1. Click on **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image3.png)

1. In the **Select an image offer** dropdown, choose a SQL Server image (such as **Free SQL Server License: SQL Server 2025 Enterprise Developer on Windows Server 2025**). Select **Create SQL virtual machine**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image4.png)

1. On the **Basics** tab, provide the following information and then click **Next: Disk**

    - Subscription: **@lab.CloudSubscription.Name**
    - Resource Group: @lab.CloudResourceGroup(ResourceGroup1).Name
    - Virtual Machine Name: `azuresqlvm@lab.LabInstance.Id`
    - Region: @lab.CloudResourceGroup(ResourceGroup1).Location
    - **Availability options** – *Availability zone*.

        1. **Zone options** – Self-selected zone

        1. **Availability zone** - Zone 1

            - **Image** - **Free SQL Server License: SQL Server 2025 Enterprise
    Developer on Windows Server 2025**

            - **Size** - Select **all sizes** and search for `E4ds_v5`

    >[!Note] This is one of the minimum recommended VM sizes for SQL Server on Azure VMs. Be sure to clean up your resources once you're done with them to prevent any unexpected charges.
    >
    > - Enter admin details as below:
    >
    > - Username: +++sqlvmuser+++
    >
    > - Password: +++AZvmsql12345!+++
    >
    > - Under **Inbound port rules**, choose **Allow selected ports**, and
    > then select **RDP (3389)** from the dropdown list.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image5.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image6.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image7.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image8.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image9.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image10.png)


1. Keep default disk type values and click **Next: Networking**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image11.png)

1. On the **Management** page, enable these three options: '**Enable system-assigned managed identity**', '**Enable Auto-shutdown**', '**Enable periodic assessment**'.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image12.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image13.png)

1. Click on **SQL Server Settings** tab

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image14.png)

1. On SQL server settings page, select below values and then click on **Review + create.**

    - **SQL connectivity**: Public(internet)
    - **SQL authentication:** Enable
    - Enter admin details as below:
    - Username: `sqlvmuser`
    - Password: `AZvmsql12345!`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image15.png)


1. Once the validation is passed, click on **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image16.png)

1. Wait for the deployment to complete.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image17.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image18.png)

1. Select **Go to Resource**, under **Networking** on the left panel, select **Network Settings**, **+ Create port rule**, **inbound port rule**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image19.png)

1. Under **Service**, select **MS SQL**. Ensure priority is **310** and name the rule `SQL-1433`. Select **Add**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image20.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image21.png)

1. On the **Overview** page, copy the **Public IP Address** to connect from SSMS in next task

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image22.png)


## Exercise 2: Setup SQL Server 2025 environment

>[!Note] You have SQL Server 2025 running and can connect with SSMS or VS Code.

1. Connect using SSMS:

    - Server: **VM Public IP**
    - Auth: SQL Server Authentication
    - Username: `sqlvmuser`
    - Password: `AZvmsql12345!`
    - Check "Trust server certificate" (if needed)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image23.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image24.png)


## Exercise 3: Create Azure OpenAI resource and deploy Embedding Model

1. Switch back to Azure and search for `Azure OpenAI` and select it.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image25.png)

1. Click on **Create** -> **Azure OpenAI**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image26.png)

1. Enter below values and click **Next**.

    - Subscription: **@lab.CloudSubscription.Name**
    - Resource Group: @lab.CloudResourceGroup(ResourceGroup1).Name
    - Region: @lab.CloudResourceGroup(ResourceGroup1).Location
    - Name: `azsqlaoai@lab.LabInstance.Id`
    - Pricing tier: **Standard S0**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image27.png)


1. Keep the default value and click **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image28.png)

1. Keep default tag and click **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image29.png)

1. Review the details and click **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image30.png)

1. Wait for the deployment successful and click on **Go to resource.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image31.png)

1. Expand **Resource management** -> **Keys and Endpoint** from left navigation menu and copy the **endpoint and key value** in a notepad to use in next tasks.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image32.png)

1. Click on **Overview** and select **Go to Foundry portal**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image33.png)

1. Navigate to **Models** section from the left menu.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image34.png)

1. Expand the **Deploy** dropdown and choose **Deploy a base model**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image35.png)

1. Search for `text-embedding`, select **text-embedding-ada-002** model.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image36.png)

1. **Deploy** the model with the **default settings**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image37.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image38.png)


## Exercise 4: Create a database and tables

1. Switch back to **SSMS**. Right-click on the **Databases** folder and select **New database** to get patient case data into SQL Server.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image39.png)

1. Enter the database name as `ContosoHospitalDB` and click **OK**.

    >[!Note] Another way to create the DB is by running the command:

    `CREATE DATABASE ContosoHospitalDB;`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image40.png)


## Exercise 5: Import PatientNotes.csv

1. Run the query to enable required SQL Server 2025 features

    ```
    USE ContosoHospitalDB;
    GO

    -- 1. Enable external REST endpoint usage
    EXEC sp_configure 'external rest endpoint enabled', 1;
    RECONFIGURE WITH OVERRIDE;
    GO

    -- 2. Enable preview features (needed for AI/vector features in many SQL 2025 builds)
    ALTER DATABASE SCOPED CONFIGURATION
    SET PREVIEW_FEATURES = ON;
    GO
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image41.png)

1. Right-click **Database** → **Tasks** → **Import Flat File** as shown in the image below.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image42.png)

1. Click on **Next** on the Introduction page.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image43.png)

1. **Browse** the file on the Specify Input file section.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image44.png)

1. Select **PatientNotes.csv** file from **C:\\Labfiles** folder.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image45.png)

1. Click on **Next** to proceed.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image46.png)

1. Preview the data and click on **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image47.png)

1. Keep the columns as is and click on **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image48.png)

1. **Finish** the process.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image49.png)

1. Once the operation is completed, close the window.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image50.png)

1. Expand the tables section under the database and notice that the table is created.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image51.png)


## Exercise 6: Create external embedding model

1. Run below query to create master key (needed once per DB)

    ```
    USE ContosoHospitalDB;
    GO
    IF NOT EXISTS(SELECT * FROM sys.symmetric_keys WHERE name = '##MS_DatabaseMasterKey##')
    BEGIN
        CREATE MASTER KEY ENCRYPTION BY PASSWORD = N'ContosoSQLAI@2025!';
    END;
    GO
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image52.png)

1. **Collect the endpoint values from the Microsoft Foundry portal**

    In the Foundry portal (new UI), select **Models** in the left panel, then select **text-embedding-ada-002** → **Details** tab. Copy the following values into **Notepad**:

    | Placeholder | Where to find it on the Details page | Example |
    |---|---|---|
    | `<RESOURCE-NAME>` | The part of the **Endpoint** between `https://` and the first `.` | `user1-12345678-1234-resource` |
    | `<DEPLOYMENT-NAME>` | **Name** under **Deployment info** | `text-embedding-ada-002` |
    | `<API-KEY>` | **Key** (select the eye icon to show it, or the copy icon) | — |

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image53.png)

    >[!Note] Use the key from this Details page, **not** the key of the azsqlaoai… Azure OpenAI resource. The key must belong to the same resource as the endpoint, or the query fails with an HTTP 401 error.

1. Update and run the query to create the external model

    >[!Note] Copy the query below into a new query window. Press **Ctrl+H** (Find and Replace), and replace each placeholder with the value from Step 2, including the < > brackets. Use **Replace All** so that every occurrence is updated.

    ```
    USE ContosoHospitalDB;
    GO

    -- Drop the external model if it already exists
    IF EXISTS (SELECT 1 FROM sys.external_models WHERE name = 'ClinicalEmbeddingModel')
        DROP EXTERNAL MODEL ClinicalEmbeddingModel;
    GO

    -- Remove the old credential that points to the Azure OpenAI resource
    IF EXISTS (SELECT 1 FROM sys.database_scoped_credentials WHERE name = N'https://azsqlaoai@lab.LabInstance.Id.openai.azure.com/')
        DROP DATABASE SCOPED CREDENTIAL [https://azsqlaoai@lab.LabInstance.Id.openai.azure.com/];
    GO

    -- Remove the Foundry credential if it already exists
    IF EXISTS (SELECT 1 FROM sys.database_scoped_credentials WHERE name = N'https://<RESOURCE-NAME>.cognitiveservices.azure.com/')
        DROP DATABASE SCOPED CREDENTIAL [https://<RESOURCE-NAME>.cognitiveservices.azure.com/];
    GO

    -- Create the credential for the Foundry resource
    CREATE DATABASE SCOPED CREDENTIAL [https://<RESOURCE-NAME>.cognitiveservices.azure.com/]
    WITH
        IDENTITY = 'HTTPEndpointHeaders',
        SECRET   = '{"api-key":"<API-KEY>"}';
    GO

    -- Create the external embedding model
    CREATE EXTERNAL MODEL ClinicalEmbeddingModel
    WITH
    (
        LOCATION   = 'https://<RESOURCE-NAME>.cognitiveservices.azure.com/openai/deployments/<DEPLOYMENT-NAME>/embeddings?api-version=2023-05-15',
        API_FORMAT = 'Azure OpenAI',
        MODEL_TYPE = EMBEDDINGS,
        MODEL      = 'text-embedding-ada-002',
        CREDENTIAL = [https://<RESOURCE-NAME>.cognitiveservices.azure.com/],
        PARAMETERS = '{"sql_rest_options":{"retry_count":10}}'
    );
    GO

    -- Smoke test before the bulk insert
    SELECT AI_GENERATE_EMBEDDINGS(N'test case' USE MODEL ClinicalEmbeddingModel) AS Emb;
    GO
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image54.png)

    **Expected output:**

    The query returns one row with an **Emb** column containing a long array of decimal numbers, such as [0.0189, -0.0110, 0.0015, …]. This is the embedding: Azure OpenAI's text-embedding-ada-002 model has turned the text "test case" into a vector of 1,536 numbers that captures its meaning. Getting this result confirms that SQL Server can reach the model through the external model and credential, so you're ready to generate embeddings for the clinical notes in the next exercise.


## Exercise 7: Generate embeddings and store vectors

1. Run below command to create embeddings table (VECTOR column)

    ```
    USE ContosoHospitalDB;
    GO

    DROP TABLE IF EXISTS dbo.PatientEmbeddings;
    GO

    CREATE TABLE dbo.PatientEmbeddings
    (
        EncounterID INT NOT NULL PRIMARY KEY,
        Embedding   VECTOR(1536) NOT NULL
    );
    GO
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image55.png)

1. Run below query to populate embeddings

    ```
    USE ContosoHospitalDB;
    GO

    INSERT INTO dbo.PatientEmbeddings (EncounterID, Embedding)
    SELECT
        pn.EncounterID,
        AI_GENERATE_EMBEDDINGS(pn.Summary USE MODEL ClinicalEmbeddingModel)
    FROM dbo.PatientNotes pn
    WHERE pn.Summary IS NOT NULL;
    GO
    ```

    >[!Alert] If you are receiving a 404 error, use the following query to determine the location for the model and double check the correct location is being used in the Exercise 6, Step 3 query.

    ```
    USE ContosoHospitalDB;
    GO
    SELECT name, location, credential_id FROM sys.external_models;
    SELECT name FROM sys.database_scoped_credentials;
    GO
    ```

    If any changes need to take place, return to Exercise 6, Step 3 with the proper location and re-run the query.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image56.png)

1. Run below query to validate embeddings:

    ```
    SELECT COUNT(*) AS TotalEmbeddings FROM dbo.PatientEmbeddings;
    SELECT * FROM dbo.PatientEmbeddings;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image57.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image58.png)

1. Run the query to create a vector index (DiskANN)

    ```
    USE ContosoHospitalDB;
    GO

    CREATE VECTOR INDEX IX_PatientEmbeddings
    ON dbo.PatientEmbeddings (Embedding)
    WITH (METRIC = 'cosine', TYPE = 'diskann');
    GO
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image59.png)


## Exercise 8: Semantic case retrieval (doctor symptom query)

This exercise helps you search for patient cases that are **similar in meaning** to a doctor's query, using vector embeddings.

1. Run below query for exact semantic search (VECTOR_DISTANCE). No manual embedding, no REST API, no 1536‑value array — SQL Server does everything automatically.

    ```
    USE ContosoHospitalDB;
    -- (No GO here if you intend to keep @qvec in the same batch)

    -- 1. Doctor's natural-language query
    DECLARE @doctorQuery NVARCHAR(MAX) =
    N'Elderly patient with shortness of breath and cough, possible pneumonia';

    -- 2. Generate a 1536-dim embedding vector from the model
    DECLARE @qvec VECTOR(1536);
    SELECT @qvec = AI_GENERATE_EMBEDDINGS(@doctorQuery USE MODEL ClinicalEmbeddingModel);

    -- 3. (Optional) Unfiltered Top 5 semantic matches
    SELECT TOP (5)
        pn.EncounterID,
        pn.Department,
        pn.AgeGroup,
        pn.AdmissionDate,
        pn.ChiefComplaint,
        pn.Summary,
        VECTOR_DISTANCE('cosine', @qvec, pe.Embedding) AS CosineDistance
    FROM dbo.PatientEmbeddings AS pe
    JOIN dbo.PatientNotes       AS pn
    ON pn.EncounterID = pe.EncounterID
    ORDER BY CosineDistance ASC;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image60.png)

1. Run semantic search with clinical filters. This query filters Department = Pulmonology and Age group = 60–74

    ```
    -- Recreate the vector since we're in a new batch (or new window)
    DECLARE @doctorQuery NVARCHAR(MAX) =
    N'Elderly patient with shortness of breath and cough, possible pneumonia';

    DECLARE @qvec VECTOR(1536);
    SELECT @qvec = AI_GENERATE_EMBEDDINGS(@doctorQuery USE MODEL ClinicalEmbeddingModel);

    -- Clinical filters
    DECLARE @dept NVARCHAR(80) = N'Pulmonology';
    DECLARE @age  NVARCHAR(50) = N'60-74';

    -- Top 5 semantic matches WITH filters
    SELECT TOP (5)
        pn.EncounterID,
        pn.Department,
        pn.AgeGroup,
        pn.AdmissionDate,
        pn.ChiefComplaint,
        pn.Summary,
        VECTOR_DISTANCE('cosine', @qvec, pe.Embedding) AS CosineDistance
    FROM dbo.PatientEmbeddings AS pe
    JOIN dbo.PatientNotes       AS pn
    ON pn.EncounterID = pe.EncounterID
    WHERE (@dept IS NULL OR pn.Department = @dept)
    AND (@age  IS NULL OR pn.AgeGroup   = @age)
    ORDER BY CosineDistance ASC;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image61.png)

1. Run the query to add a clinical filter

    ```
    USE ContosoHospitalDB;

    -- Recreate the query vector (new batch / new window)
    DECLARE @doctorQuery NVARCHAR(MAX) =
    N'Elderly patient with shortness of breath and cough, possible pneumonia';

    DECLARE @qvec VECTOR(1536);
    SELECT @qvec = AI_GENERATE_EMBEDDINGS(@doctorQuery USE MODEL ClinicalEmbeddingModel);

    -- Filters
    DECLARE @dept NVARCHAR(80) = N'Pulmonology';
    DECLARE @age  NVARCHAR(50) = N'60-74';

    -- Top 5 semantic matches WITH filters (exact cosine distance)
    SELECT TOP (5)
        pn.EncounterID,
        pn.Department,
        pn.AgeGroup,
        pn.AdmissionDate,
        pn.ChiefComplaint,
        pn.Summary,
        VECTOR_DISTANCE('cosine', @qvec, pe.Embedding) AS CosineDistance
    FROM dbo.PatientEmbeddings AS pe
    JOIN dbo.PatientNotes       AS pn
    ON pn.EncounterID = pe.EncounterID
    WHERE (@dept IS NULL OR pn.Department = @dept)
    AND (@age  IS NULL OR pn.AgeGroup   = @age)
    ORDER BY CosineDistance ASC;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image62.png)

1. Run the query below to create a stored procedure that generates the query embedding and returns the most similar patient cases using exact cosine distance, with optional department and age group filters.

    ```
    USE ContosoHospitalDB;
    GO

    CREATE OR ALTER PROCEDURE dbo.FindSimilarPatientCases
        @doctorQuery   NVARCHAR(MAX),
        @topK          INT = 5,
        @department    NVARCHAR(80) = NULL,
        @ageGroup      NVARCHAR(50) = NULL
    AS
    BEGIN
        SET NOCOUNT ON;

        -- Create the query vector each time (proc scope)
        DECLARE @qvec VECTOR(1536);
        SELECT @qvec = AI_GENERATE_EMBEDDINGS(@doctorQuery USE MODEL ClinicalEmbeddingModel);

        SELECT TOP (@topK)
            pn.EncounterID,
            pn.Department,
            pn.AgeGroup,
            pn.AdmissionDate,
            pn.ChiefComplaint,
            pn.DiagnosisKeywords,
            pn.Summary,
            VECTOR_DISTANCE('cosine', @qvec, pe.Embedding) AS CosineDistance
        FROM dbo.PatientEmbeddings AS pe
        JOIN dbo.PatientNotes       AS pn
        ON pn.EncounterID = pe.EncounterID
        WHERE (@department IS NULL OR pn.Department = @department)
        AND (@ageGroup   IS NULL OR pn.AgeGroup   = @ageGroup)
        ORDER BY CosineDistance ASC;
    END
    GO
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image63.png)

1. Run below query to test:

    ```
    -- test 1
    EXEC dbo.FindSimilarPatientCases
    @doctorQuery = N'child with wheezing and nighttime cough, asthma flare',
    @topK = 5,
    @department = N'Pediatrics';

    -- test 2 (unfiltered)
    EXEC dbo.FindSimilarPatientCases
    @doctorQuery = N'shortness of breath and fever, rule out pneumonia',
    @topK = 5;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image64.png)


## Exercise 9: Compare keyword vs semantic search

1. Run below queries and the count should match

    ```
    SELECT COUNT(*) FROM dbo.PatientNotes;
    SELECT COUNT(*) FROM dbo.PatientEmbeddings;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image65.png)

1. Run the query below to test embedding generation:

    `SELECT AI_GENERATE_EMBEDDINGS(N'test case' USE MODEL ClinicalEmbeddingModel);`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image66.png)

1. Run below query to find similar cases for fever + painful urination and filter to Infectious Disease

    ```
    EXEC dbo.FindSimilarPatientCases
    @doctorQuery = N'fever and painful urination, possible UTI',
    @topK = 5,
    @department = N'Infectious Disease';
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image67.png)

1. Run the query below with and without the department filter. Observe: Mix of departments, Cardiology, Emergency, and Internal Medicine.

    ```
    EXEC dbo.FindSimilarPatientCases
    @doctorQuery = N'Chest pain on exertion',
    @topK = 5;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image68.png)

1. Run below query with filter (Cardiology only). Observe: Only cardiology cases, possibly fewer results, ranking slightly changes.

    ```
    EXEC dbo.FindSimilarPatientCases
    @doctorQuery = N'chest pain on exertion',
    @topK = 5,
    @department = N'Cardiology';
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image69.png)

1. Run below query with hybrid search pattern

    ```
    EXEC dbo.FindSimilarPatientCases
    @doctorQuery = N'shortness of breath',
    @topK = 5;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image70.png)

    ```
    EXEC dbo.FindSimilarPatientCases
    @doctorQuery = N'dyspnea',
    @topK = 5;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%201/media/image71.png)

1. Exit and close **SSMS** and do NOT save.


## Conclusion

This lab demonstrates how SQL Server 2025 evolves beyond a traditional relational database into an AI-powered data platform. By integrating Azure OpenAI embeddings directly within SQL, participants build a semantic case retrieval agent that allows doctors to search patient cases using natural language. Through vector indexing, cosine similarity search, and hybrid filtering, learners gain hands-on experience in implementing real-world AI-driven clinical search solutions inside the database engine.
