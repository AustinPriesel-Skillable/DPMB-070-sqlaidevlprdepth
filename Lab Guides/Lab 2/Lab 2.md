# Lab 2: Building a Medical Research Assistant RAG Chat Application with Azure SQL Database

In this lab, you take on the role of building a Medical Research Assistant that helps users explore trusted medical research more efficiently. Instead of manually browsing through multiple documents, users can ask questions in natural language and receive clear, research-backed answers. By integrating database storage, intelligent search, and AI capabilities, you create a secure solution that ensures responses are grounded only in verified medical research data.

### Objectives

By completing this lab, you will be able to:
- Create and configure an Azure SQL Database to store medical research
  data

- Import and manage structured research documents
- Generate embeddings for research content
- Configure vector and hybrid search for intelligent data retrieval
- Implement a Retrieval-Augmented Generation (RAG) architecture using a
  Foundry IQ knowledge base built on Azure AI Search

- Build and test an AI-powered chat agent in Microsoft Foundry
- Preview and publish the agent for use in applications, Teams and
  Microsoft 365 Copilot

- Ensure responses are grounded strictly in trusted enterprise data


## Exercise 1: Create SQL Database Server

1. Open a browser and go to +++https://portal.azure.com+++ and sign in with your Azure subscription account.

    Username: +++@lab.CloudPortalCredential(User1).Username+++

    TAP: +++@lab.CloudPortalCredential(User1).AccessToken+++

1. Search for `Azure SQL` and select it.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image1.png)

1. Expand **Azure SQL Database** -> **SQL logical servers** from the left menu and select **Create.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image2.png)

1. Enter the values below and click on **Next: Networking**

    - Subscription: **@lab.CloudSubscription.Name**
    - Resource Group: @lab.CloudResourceGroup(ResourceGroup1).Name
    - Server Name: `azdbsqlserver@lab.LabInstance.Id`
    - Region: @lab.CloudResourceGroup(ResourceGroup1).Location
    - Authentication method: **Use SQL authentication**
    - Server admin login: `sqladmin`
    - Password: `Pa55w0rd12345!`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image3.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image4.png)


1. Toggle **Yes** to Allow Azure services and resources to access this server, and then click on **Next: Security.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image5.png)

1. Click on the **Configure identities** link under the Identity section.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image6.png)

1. Select **Status On** and click on **Apply**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image7.png)

1. Click on **Review + create.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image8.png)

1. Review the details and click on **Create.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image9.png)

1. Wait for the deployment to be completed, and then click on **Go to resource.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image10.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image11.png)

1. Click on **Networking** from the left navigation under **Security**, click on **Add your client** and then click on **Save**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image12.png)

1. Click on **Overview** and copy the **server name** to **Notepad** to use in the next task.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image13.png)


## Exercise 2: Create an Azure SQL Database

1. Enter `Azure SQL` in the search bar and select **Azure SQL database.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image14.png)

1. Select **Create** -> **SQL database.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image15.png)

1. Select below values:

    - Name: `ContosoMedicalResearch`
    - Server: **azdbsqlserver@lab.LabInstance.Id**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image16.png)


1. Keep the default values and then click on **Next: Networking**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image17.png)

1. Enable **Add current client IP address** and then click **Review + create.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image18.png)

1. Review the details and click on **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image19.png)

1. Wait for the deployment and click on **Go to resource.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image20.png)


## Exercise 3: Create a database via SSMS and upload csv file

1. Double-click on SSMS from task bar and select **Sign in with Microsoft**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image21.png)

1. Select **Work or School account** and click **Continue**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image22.png)

1. Sign in with your assigned cloud slice account.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image23.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image24.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image25.png)

1. Enter below details and click **Continue**:

    - Server name: **The Server name you copied previously**
    - Authentication: **SQL Server Authentication**
    - Username: `sqladmin`
    - Password: `Pa55w0rd12345!`
    - Select **Trust Server certificate** checkbox

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image26.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image27.png)


1. Select the Copilot icon in the top right, Prompt Copilot to create a database:

    `@workspace, create a SQL Server database named ContosoMedicalResearch with default settings`

    >[!Note] Write any prompt and send it, it will ask you to sign in first.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image28.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image29.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image30.png)

1. Right-click **DB** → **Tasks** → **Import Flat File** as shown in the image below.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image31.png)

1. Click **Next** on Import flat file page.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image32.png)

1. Browse the file **library_books.csv** from **C:\\Labfiles** folder, enter the table name as `MedicalResearch` and click **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image33.png)

1. Preview the data and click **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image34.png)

1. Click **Next** on Modify column.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image35.png)

1. On the summary page, click **Finish**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image36.png)

1. Once the operation completed, close the window.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image37.png)

1. Run below queries to verify the data in the table.

    ```
    SELECT COUNT(*) FROM dbo.MedicalResearch;
    SELECT TOP 5 Title, Category FROM dbo.MedicalResearch;
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image38.png)


## Exercise 4: Create Azure OpenAI service and deploy chat and embedding models

>[!Note] You can use the same text-embedding-ada-002 model that you have created in Lab 1. If you haven't deployed the text-embedding model in Lab 1, you can execute the steps below. Otherwise, you can jump directly to Step 14 to deploy the gpt-5.5 model.

1. Switch back to Azure and search for `Azure OpenAI` and select it.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image39.png)

1. Click on **Create** -> **Azure OpenAI**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image40.png)

1. Enter below and click **Next**.

    - Subscription: **@lab.CloudSubscription.Name**
    - Resource Group: **@lab.CloudResourceGroup(ResourceGroup1).Name**
    - Region: @lab.CloudResourceGroup(ResourceGroup1).Location
    - Name: `azsqlaoai@lab.LabInstance.Id-lab2`
    - Pricing tier: **Standard S0**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image41.png)


1. Keep the default value and click **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image42.png)

1. Keep the default tag and click **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image43.png)

1. Review the details and click **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image44.png)

1. Wait for the deployment to be successful and click on **Go to resource.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image45.png)

1. Expand **Resource management** -> **Keys and Endpoint** from the left navigation menu and copy the endpoint and key value to a notepad to use in the next tasks.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image46.png)

1. Click on **Overview** and select **Go to Foundry portal.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image47.png)

1. Navigate to **Models** section from the left menu.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image48.png)

1. Expand the **Deploy** dropdown and choose **Deploy a base model.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image49.png)

1. Search for `text-embedding`, select **text-embedding-ada-002** model.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image50.png)

1. **Deploy** the model with the **default settings**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image51.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image52.png)

1. Go back and select **Deploy base model.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image53.png)

1. Search for `gpt-5.5` model and select the **gpt-5.5** model from the search result.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image54.png)

1. Select **Custom Deploy** option to proceed.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image55.png)

1. Change the deployment name to `gpt-5.5-lab2` and click on **Deploy.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image56.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image57.png)


## Exercise 5: Create Azure AI Search Service

1. Switch back to the Azure portal tab. Enter `AI search` in the search bar and select **Foundry IQ (Azure AI Search).**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image58.png)

1. Click on **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image59.png)

1. Enter the details below and click **Review + Create**

    - Resource Group: @lab.CloudResourceGroup(ResourceGroup1).Name
    - Name: `azsearchrag@lab.LabInstance.Id`
    - Region: Select **Central US**
    - Pricing tier: **Standard**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image60.png)


1. Review the details and click on **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image61.png)

1. Wait for the deployment to complete and click on **Go to resource**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image62.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image63.png)


## Exercise 6: Create Search Index

1. On the Overview page, select **Import data.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image64.png)

1. Select the **Azure SQL Database** tile.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image65.png)

1. Select the **RAG** scenario.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image66.png)

1. Enter below details and click **Next**.

    - Subscription: **@lab.CloudSubscription.Name**
    - Azure SQL account type: **SQL database**
    - Server: **azdbsqlserver@lab.LabInstance.Id**
    - Database: **ContosoMedicalResearch**
    - Table or View: **Table**
    - Schema: **dbo**
    - Table name: `MedicalResearch`
    - SQL server authentication password: `Pa55w0rd12345!`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image67.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image68.png)


1. In **Vectorize your text**, enter the details below and click **Next**.

    - Column to vectorize: **Summary**
    - Kind: **Foundry resource (Microsoft Foundry/Azure OpenAI)**
    - Subscription: **@lab.CloudSubscription.Name**
    - Microsoft Foundry Service/project: Select the **User1-** project
    - Azure OpenAI Service: **azsqlaoai@lab.LabInstance.Id**
    - Model deployment: **text-embedding-ada-002**
    - Authentication type: **API key**
    - Acknowledge the service

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image69.png)


1. Keep all default values and click **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image70.png)

1. Review the details and click **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image71.png)

1. Click **Go to Search Explorer**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image72.png)

1. Enter the prompts, check vectors and embeddings and verify vectors and score differences.

    `Recent advances in oncology treatment`

    `Immunotherapy in lung cancer`

    `AI diagnostics in cardiology`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image73.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image74.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image75.png)


## Exercise 7: Build RAG in Azure AI Foundry

1. Switch to the **Microsoft Foundry** tab you used in **Exercise 4.** If it's closed, go to +++https://ai.azure.com+++ and sign in with your Azure subscription account.

1. Select **Knowledge** from the left navigation menu.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image76.png)

1. Select your AI Search service and API key, then click on **Connect**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image77.png)

1. Click on **Create a Knowledge base**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image78.png)

1. Enter the below details:

    - **Name**: `knowledgebase1 is already entered.`
    - **Description**: leave it blank.
    - **Chat completions model**: select **gpt-5.5-lab2**.
    - **Retrieval reasoning effort**: change it to **Low**.
    - At **Minimal**, the knowledge base mostly skips the model when
    planning searches, which defeats the point of choosing one.

    - If you hit token limits later, set it back to **Minimal**.
    - **Retrieval instructions**: leave it blank.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image79.png)


1. Under **Knowledge sources (Foundry IQ)**, click **Add sources** → **Azure AI Search Index**. In **Select search index**, choose the **rag-…** index created in Exercise 6, enter a short description as `Medical research papers and books from the ContosoMedicalResearch database`, and click **Create**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image80.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image81.png)

1. Leave **Encryption settings** empty and click **Save knowledge base**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image82.png)

1. Click on **Save** now.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image83.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image84.png)

1. Click on **Agents** from the left navigation menu.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image85.png)

1. Click on **New agent** and then choose **Build an agent** option.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image86.png)

1. Enter the agent name `Lab2-@lab.LabInstance.Id`, keep **Interaction mode** set to **Text**, leave **Use the Microsoft Copilot harness** unchecked, and click **Create agent and open playground.**

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image87.png)

1. On the Playground, select **gpt-5.5-lab2** from the **Model** drop-down at the top.

    >[!Note] Don't select gpt-5.5 (the instant model). It can fail with a "deployment_disabled… Instant inference quota" error.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image88.png)

1. Scroll down, expand **Knowledge** -> **Add** and select **Connect to Foundry IQ**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image89.png)

1. Select your **knowledge base** (**knowledgebase1**) and click on **Connect**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image90.png)

1. Enter the text in the **Instructions** text box and click on **Save**

    ```
    POLICY:
    1) You MUST call the Azure AI Search tool for every user message.
    2) You MUST include only facts present in the tool output.
    3) If the tool returns no items, respond: 
    "I do not have enough information in the knowledge sources to answer this."
    4) Never answer from general knowledge. Never fabricate sources.

    POLICY (Grounding & Citations):
    1) You MUST invoke the Azure AI Search tool for every user message.
    2) Use ONLY facts from the tool output to craft the answer.
    3) Provide clear citations (Title or Id) inline like [1], [2], and at the end under "Sources".
    4) If the tool returns no items, respond exactly:
    "I do not have enough information in the knowledge sources to answer this."
    5) Never answer from general knowledge. Never speculate.
    Formatting:
    - Start with a concise, factual answer.
    - Then add a short bulleted rationale with specific lines from the retrieved passages.
    - End with a "Sources" list using titles or ids from the tool output.
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image91.png)

1. Expand **Tools** and select **Add Tools**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image92.png)

1. Select **Azure AI Search** and click on **Add** tool and select **Browse more tools** from the drop-down.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image93.png)

1. Select the **Azure search connection** and **index**, and then click on **Add**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image94.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image95.png)

1. Under **Tools**, remove **Web search** (and **Azure AI search**, if listed) by selecting **⋮** → **Remove**. Click on **Save**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image96.png)

1. Enter the prompts below and check the response.

    `Ask:`

    `What are recent advancements in cancer treatment?`

    `List books and their authors related to AI in radiology diagnostics`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image97.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image98.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image99.png)

1. The response is generated from the knowledge base. Preview the agent by clicking on **Publish** -> **Preview web app**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image100.png)

1. Enter the prompt:

    `List books and their authors related to AI in radiology diagnostics`

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image101.png)

1. Switch back to the Foundry agent tab and click on **Publish with the latest version**. Agents are exposed through the Publish option, which generates API endpoints for integration with applications, Teams, or external services. Once published, the agent becomes accessible through the provided REST endpoint and can be consumed securely in enterprise applications.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image102.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlaidevlprdepth/refs/heads/December-2026/Lab%20Guides/Lab%202/media/image103.png)


## Conclusion

By the end of this lab, you have successfully built a Medical Research Assistant that can understand questions, retrieve relevant research content, and generate meaningful responses based strictly on trusted data. You combined database storage, intelligent search, and AI-driven chat to create a complete end-to-end solution. Most importantly, you ensured that every response is grounded in verified medical research, demonstrating how AI can be used responsibly and effectively in real-world healthcare and research environments.
