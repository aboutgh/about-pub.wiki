<!-- META products: [CE, LE, EE, UE, TE] -->


### Overview

DBeaver offers the ability to construct SQL queries using natural language with **AI smart completion** and **AI Chat**. This feature works through integrations with the following AI services:

- **OpenAI** ([GPT language model](https://platform.openai.com/docs/models/))
- **Azure OpenAI** ([Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service))
- **Google Gemini** ([Gemini](https://gemini.google.com/))
- **Ollama** ([Ollama](https://ollama.com/))

DBeaver is not affiliated with OpenAI, Microsoft Azure, Google, or Ollama. Integration with AI assistance is achieved through the public APIs. To use AI assistance, register with the respective service provider and [get a secret key](AI-Assistance-settings.md#basic-setup).

### AI assistant setup

To activate the AI assistance in DBeaver, configure the API token:

1. Navigate to **Window -> Preferences -> General -> AI**.

2. Ensure the **Enable smart completion** option is activated.

    > This option is enabled by default in the PRO versions. For users of the Community edition, [install the AI extension](#install-ai-assistant-in-community-edition).
3. In the **API token** field, input your AI secret key.

4. Save the changes.

    ![](images/ai/ai_smart_assistance_5.png)

   > For more info on configuration settings, see [AI assistant settings](AI-Assistance-settings).

#### Install AI assistant in Community Edition

For users of the DBeaver Community, the GPT extension requires manual installation:

1. Navigate to **Help -> Install New Software**.

2. Within the installation dialog, locate the **Work with** dropdown. Choose **DBeaver AI integration** from the
   list.

    ![](images/ai/ai_smart_assistance_8.png)

3. Check the box next to **AI Support**. Click **Next** and proceed through the installation prompts.

4. A **Trust Artifacts** window will appear. Ensure you select all the artifacts listed and click on **Trust Selected**.

5. Once the installation is complete, restart DBeaver.

6. After restarting, launch the **SQL Editor**. On the left toolbar, you’ll now see the **GPT Chat**
   icon ![](images/ai/ai_smart_assistance_10.png).

At this point, [AI smart completion](AI-smart-completion.md) will be available in the SQL Editor.

### AI assistant features

- [**AI smart completion**](AI-smart-completion.md). Type plain-language queries, and AI converts them into SQL.

- [**AI Chat**](AI-chat.md). <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/> Chat naturally with AI to get your queries.

- [**AI command**](AI-command.md). <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/> Use AI command directly in the SQL Editor. Type commands like
  `@ai show films in which Grace Mostel starred`, and AI wll generate the SQL for you.

> **Best practices for prompt formulation**:
>
> - **Language**: While AI supports multiple languages, it's recommended to use English for best results.
> - **Database knowledge**: Familiarity with your database structure enhances the accuracy of generated queries.
> - **Iterative refinement**: Start with a general request and refine iteratively. As you provide more specific details, the AI's output will become more relevant.
> - **Explicit details**: If you know certain tables or columns that should be part of the query, include them in your request for better accuracy.

#### Data privacy

We prioritize data safety and user privacy. In this section, we outline how data is managed and the measures taken to
protect user privacy when using the AI assistance.

To enable the AI assistance capabilities, table and column names from the current database schema are transmitted
to OpenAI. This step is crucial for accurately translating user requests into SQL queries. Key considerations regarding
data privacy are as follows:

- **No Table Data**: Only metadata like table and column names are shared with OpenAI. Actual table data is not
  transmitted.
- **User Consent**: On the first use of AI completion for a specific connection, DBeaver will prompt for your
  confirmation to send metadata. This confirmation is mandatory to use the feature.

    ![](images/ai/ai_smart_assistance_9.png)

- **Log Transparency**: The entire request can be logged for your review. To enable this, navigate to **Preferences**
  and check the **Write GPT queries to debug log** option.
- **Selective Metadata Sharing**: If you prefer not to share information about certain tables, adjust the tables in
  scope using the **Scope** field.
- **Azure OpenAI privacy**: If you use Azure OpenAI, be aware that it operates under its
  own [privacy policy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy). It's recommended
  to review their terms before using. <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- **Google Gemini privacy**: When utilizing Google Gemini, it is important to understand the specific
  data [privacy measures](https://www.gemini.com/legal/privacy-policy). <img src="/newdocs/dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

### Disable AI assistance

Learn more about [disabling AI assistance](Disable-AI-assistance.md).
