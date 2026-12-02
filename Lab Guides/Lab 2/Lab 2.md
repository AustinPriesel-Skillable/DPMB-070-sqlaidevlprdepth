# Lab 2: Building a Medical Research Assistant RAG Chat Application with Azure SQL Database

In this lab, you take on the role of building a Medical Research
Assistant that helps users explore trusted medical research more
efficiently. Instead of manually browsing through multiple documents,
users can ask questions in natural language and receive clear,
research-backed answers. By integrating database storage, intelligent
search, and AI capabilities, you create a secure solution that ensures
responses are grounded only in verified medical research data.

## Objectives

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

1.  Open a browser and go to +++https://portal.azure.com+++ and sign in
    with your Azure subscription account.

    Username: +++@lab.CloudPortalCredential(User1).Username+++

    TAP: +++@lab.CloudPortalCredential(User1).AccessToken+++

2.  Search for +++Azure SQL+++ and select it.

    ![](./media/image1.png)

3.  Expand **Azure SQL Database** -> **SQL logical servers** from the left
    menu and select **Create.**

    ![](./media/image2.png)

4.  Enter the values below and click on **Next: Networking**

    - Subscription: **@lab.CloudSubscription.Name**

    - Resource Group: **ResourceGroup1**

    - Server Name: +++azdbsqlserver@lab.labinstance.id+++

    - Region: **Japan East**

    - Authentication method: **Use SQL authentication**

    - Server admin login: +++sqladmin+++

    - Password: +++Pa55w0rd12345!+++

    ![](./media/image3.png)

    ![](./media/image4.png)

5.  Toggle **Yes** to Allow Azure services and resources to access this
    server, and then click on **Next: Security.**

    ![](./media/image5.png)

6.  Click on the **Configure identities** link under the Identity
    section.

    ![](./media/image6.png)

7.  Select **Status On** and click on **Apply**.

    ![](./media/image7.png)

8.  Click on **Review + create.**

    ![](./media/image8.png)

9.  Review the details and click on **Create.**

    ![](./media/image9.png)

10. Wait for the deployment to be completed, and then click on **Go to
    resource.**

    ![](./media/image10.png)

    ![](./media/image11.png)

11. Click on **Networking** from the left navigation under **Security**, click
    on **Add your client** and then click on **Save**.

    ![](./media/image12.png)

12. Click on **Overview** and copy the **server name** to **Notepad** to use
    in the next task.

    ![](./media/image13.png)

## Exercise 2: Create an Azure SQL Database

1.  Enter +++Azure SQL+++ in the search bar and select **Azure SQL
    database.**

    ![](./media/image14.png)

2.  Select **Create** -> **SQL database.**

    ![](./media/image15.png)

3.  Select below values:

    - Name: +++ContosoMedicalResearch+++

    - Server: **azdbsqlserver@lab.labinstance.id**

    ![](./media/image16.png)

4.  Keep the default values and then click on **Next: Networking**.

    ![](./media/image17.png)

5.  Enable **Add current client IP address** and then click
    **Review + create.**

    ![](./media/image18.png)

6.  Review the details and click on **Create**.

    ![](./media/image19.png)

7.  Wait for the deployment and click on **Go to resource.**

    ![](./media/image20.png)

## Exercise 3: Create a database via SSMS and upload csv file

1.  Double-click on SSMS from task bar and select **Sign in with
    Microsoft**

    ![](./media/image21.png)

2.  Select **Work or School account** and click **Continue**.

    ![](./media/image22.png)

3.  Sign in with your assigned cloud slice account.

    ![](./media/image23.png)

    ![](./media/image24.png)

    ![](./media/image25.png)

4.  Enter below details and click **Continue**:

    - Server name: **The Server name you copied previously**

    - Authentication: **SQL Server Authentication**

    - Username: +++sqladmin+++

    - Password: +++Pa55w0rd12345!+++

    - Select **Trust Server certificate** checkbox

    ![](./media/image26.png)

    ![](./media/image27.png)

5.  Select the Copilot icon in the top right, Prompt Copilot to create a
    database:

    +++@workspace, create a SQL Server database named ContosoMedicalResearch with default settings+++

    >[!Note] Write any prompt and send it, it will ask you to sign in first.

    ![](./media/image28.png)

    ![](./media/image29.png)

    ![](./media/image30.png)

6.  Right-click **DB** → **Tasks** → **Import Flat File** as shown in the image
    below.

    ![](./media/image31.png)

7.  Click **Next** on Import flat file page.

    ![](./media/image32.png)

8.  Browse the file **library_books.csv** from **C:\\Labfiles** folder, enter the
    table name as +++MedicalResearch+++ and click **Next**.

    ![](./media/image33.png)

9.  Preview the data and click **Next**.

    ![](./media/image34.png)

10. Click **Next** on Modify column.

    ![](./media/image35.png)

11. On the summary page, click **Finish**.

    ![](./media/image36.png)

12. Once the operation completed, close the window.

    ![](./media/image37.png)

13. Run below queries to verify the data in the table.

    ```
    SELECT COUNT(*) FROM dbo.MedicalResearch;
    SELECT TOP 5 Title, Category FROM dbo.MedicalResearch;
    ```

    ![](./media/image38.png)

## Exercise 4: Create Azure OpenAI service and deploy chat and embedding models

>[!Note] You can use the same text-embedding-ada-002 model that you have created in Lab 1. If you haven't deployed the text-embedding model in Lab 1, you can execute the steps below. Otherwise, you can jump directly to Step 14 to deploy the gpt-5.5 model.

1.  Switch back to Azure and search for +++Azure OpenAI+++ and select it.

    ![](./media/image39.png)

2.  Click on **Create** -> **Azure OpenAI**.

    ![](./media/image40.png)

3.  Enter below and click **Next**.

    - Subscription: **@lab.CloudSubscription.Name**

    - Resource Group: **@lab.CloudResourceGroup(ResourceGroup1).Name**

    - Region: **East US**

    - Name: +++azsqlaoai@lab.labinstance.id-lab2+++

    - Pricing tier: **Standard S0**

    ![](./media/image41.png)

4.  Keep the default value and click **Next**.

    ![](./media/image42.png)

5.  Keep the default tag and click **Next**.

    ![](./media/image43.png)

6.  Review the details and click **Create**.

    ![](./media/image44.png)

7.  Wait for the deployment to be successful and click on **Go to
    resource.**

    ![](./media/image45.png)

8.  Expand **Resource management** -> **Keys and Endpoint** from the left
    navigation menu and copy the endpoint and key value to a notepad to
    use in the next tasks.

    ![](./media/image46.png)

9.  Click on **Overview** and select **Go to Foundry portal.**

    ![](./media/image47.png)

10. Navigate to **Models** section from the left menu.

    ![](./media/image48.png)

11. Expand the **Deploy** dropdown and choose **Deploy a base model.**

    ![](./media/image49.png)

12. Search for +++text-embedding+++, select **text-embedding-ada-002**
    model.

    ![](./media/image50.png)

13. **Deploy** the model with the **default settings**.

    ![](./media/image51.png)

    ![](./media/image52.png)

14. Go back and select **Deploy base model.**

    ![](./media/image53.png)

15. Search for +++gpt-5.5+++ model and select the **gpt-5.5** model from
    the search result.

    ![](./media/image54.png)

16. Select **Custom Deploy** option to proceed.

    ![](./media/image55.png)

17. Change the deployment name to +++gpt-5.5-lab2+++ and click on
    **Deploy.**

    ![](./media/image56.png)

    ![](./media/image57.png)

## Exercise 5: Create Azure AI Search Service

1.  Switch back to the Azure portal tab. Enter +++AI search+++ in the
    search bar and select **Foundry IQ (Azure AI Search).**

    ![](./media/image58.png)

2.  Click on **Create**.

    ![](./media/image59.png)

3.  Enter the details below and click **Review + Create**

    - Resource Group: **ResourceGroup1**

    - Name: +++azsearchrag@lab.labinstance.id+++

    - Region: Select **Central US**

    - Pricing tier: **Standard**

    ![](./media/image60.png)

4.  Review the details and click on **Create**.

    ![](./media/image61.png)

5.  Wait for the deployment to complete and click on **Go to resource**.

    ![](./media/image62.png)

    ![](./media/image63.png)

## Exercise 6: Create Search Index

1.  On the Overview page, select **Import data.**

    ![](./media/image64.png)

2.  Select the **Azure SQL Database** tile.

    ![](./media/image65.png)

3.  Select the **RAG** scenario.

    ![](./media/image66.png)

4.  Enter below details and click **Next**.

    - Subscription: **@lab.CloudSubscription.Name**

    - Azure SQL account type: **SQL database**

    - Server: **azdbsqlserver@lab.labinstance.id**

    - Database: **ContosoMedicalResearch**

    - Table or View: **Table**

    - Schema: **dbo**

    - Table name: **MedicalResearch**

    - SQL server authentication password: +++Pa55w0rd12345!+++

    ![](./media/image67.png)

    ![](./media/image68.png)

5.  In **Vectorize your text**, enter the details below and click
    **Next**.

    - Column to vectorize: **Summary**

    - Kind: **Foundry resource (Microsoft Foundry/Azure OpenAI)**

    - Subscription: **@lab.CloudSubscription.Name**

    - Microsoft Foundry Service/project: Select the **User1-** project

    - Azure OpenAI Service: **azsqlaoai@lab.labinstance.id**

    - Model deployment: **text-embedding-ada-002**

    - Authentication type: **API key**

    - Acknowledge the service

    ![](./media/image69.png)

6.  Keep all default values and click **Next**.

    ![](./media/image70.png)

7.  Review the details and click **Create**.

    ![](./media/image71.png)

8.  Click **Go to Search Explorer**.

    ![](./media/image72.png)

9.  Enter the prompts, check vectors and embeddings and verify vectors
    and score differences.

    +++Recent advances in oncology treatment+++

    +++Immunotherapy in lung cancer+++

    +++AI diagnostics in cardiology+++

    ![](./media/image73.png)

    ![](./media/image74.png)

    ![](./media/image75.png)

## Exercise 7: Build RAG in Azure AI Foundry

1.  Switch to the **Microsoft Foundry** tab you used in **Exercise 4.**
    If it's closed, go to +++https://ai.azure.com+++ and sign in with your
    Azure subscription account.

2.  Select **Knowledge** from the left navigation menu.

    ![](./media/image76.png)

3.  Select your AI Search service and API key, then click on **Connect**.

    ![](./media/image77.png)

4.  Click on **Create a Knowledge base**.

    ![](./media/image78.png)

5.  Enter the below details:

    - **Name**: knowledgebase1 is already entered.

    - **Description**: leave it blank.

    - **Chat completions model**: select **gpt-5.5-lab2**.

    - **Retrieval reasoning effort**: change it to **Low**.

        - At **Minimal**, the knowledge base mostly skips the model when
          planning searches, which defeats the point of choosing one.

        - If you hit token limits later, set it back to **Minimal**.

    - **Retrieval instructions**: leave it blank.

    ![](./media/image79.png)

6.  Under **Knowledge sources (Foundry IQ)**, click **Add sources** →
    **Azure AI Search Index**. In **Select search index**, choose the
    **rag-…** index created in Exercise 6, enter a short description as
    +++Medical research papers and books from the ContosoMedicalResearch database+++, and click **Create**.

    ![](./media/image80.png)

    ![](./media/image81.png)

7.  Leave **Encryption settings** empty and click **Save knowledge
    base**.

    ![](./media/image82.png)

8.  Click on **Save** now.

    ![](./media/image83.png)

    ![](./media/image84.png)

9.  Click on **Agents** from the left navigation menu.

    ![](./media/image85.png)

10. Click on **New agent** and then choose **Build an agent** option.

    ![](./media/image86.png)

11. Enter the agent name +++Lab2-@lab.labinstance.id+++, keep
    **Interaction mode** set to **Text**, leave **Use the Microsoft
    Copilot harness** unchecked, and click **Create agent and open
    playground.**

    ![](./media/image87.png)

12. On the Playground, select **gpt-5.5-lab2** from the **Model**
    drop-down at the top.

    >[!Note] Don't select gpt-5.5 (the instant model). It can fail with a "deployment_disabled… Instant inference quota" error.

    ![](./media/image88.png)

13. Scroll down, expand **Knowledge** -> **Add** and select **Connect to
    Foundry IQ**.

    ![](./media/image89.png)

14. Select your **knowledge base** (**knowledgebase1**) and click on
    **Connect**.

    ![](./media/image90.png)

15. Enter the text in the **Instructions** text box and click on
    **Save**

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

    ![](./media/image91.png)

16. Expand **Tools** and select **Add Tools**.

    ![](./media/image92.png)

17. Select **Azure AI Search** and click on **Add** tool and select
    **Browse more tools** from the drop-down.

    ![](./media/image93.png)

18. Select the **Azure search connection** and **index**, and then click
    on **Add**.

    ![](./media/image94.png)

    ![](./media/image95.png)

19. Under **Tools**, remove **Web search** (and **Azure AI search**, if
    listed) by selecting **⋮** → **Remove**. Click on **Save**.

    ![](./media/image96.png)

20. Enter the prompts below and check the response.

    Ask:

    +++What are recent advancements in cancer treatment?+++

    +++List books and their authors related to AI in radiology diagnostics+++

    ![](./media/image97.png)

    ![](./media/image98.png)

    ![](./media/image99.png)

21. The response is generated from the knowledge base. Preview the agent
    by clicking on **Publish** -> **Preview web app**.

    ![](./media/image100.png)

22. Enter the prompt:

    +++List books and their authors related to AI in radiology diagnostics+++

    ![](./media/image101.png)

23. Switch back to the Foundry agent tab and click on **Publish with the
    latest version**. Agents are exposed through the Publish option,
    which generates API endpoints for integration with applications,
    Teams, or external services. Once published, the agent becomes
    accessible through the provided REST endpoint and can be consumed
    securely in enterprise applications.

    ![](./media/image102.png)

    ![](./media/image103.png)

## Conclusion

By the end of this lab, you have successfully built a Medical Research
Assistant that can understand questions, retrieve relevant research
content, and generate meaningful responses based strictly on trusted
data. You combined database storage, intelligent search, and AI-driven
chat to create a complete end-to-end solution. Most importantly, you
ensured that every response is grounded in verified medical research,
demonstrating how AI can be used responsibly and effectively in
real-world healthcare and research environments.
