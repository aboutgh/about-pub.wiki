<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/dbeaver-team-edition/) editions only.

## Overview

DBeaver comes with Microsoft Entra ID (formerly Azure AD) authentication support,
allowing secure access to your databases. This article assumes that you are already registered with Microsoft Azure.

You can find detailed information about Entra's features and capabilities in the official
[Entra documentation](https://learn.microsoft.com/en-us/entra/fundamentals/).

![](images/auth_methods/Entra_ID/entra-id-authentication-configuration.png)

## Settings

There are several credential types available for Microsoft Entra ID.

| Authentication Type        | Description                                                            | Required credentials                                                                                                                                           |
|----------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Default credentials**    | Attempt to authenticate through several methods.                       | [Read more about Default credentials](https://learn.microsoft.com/en-us/java/api/overview/azure/identity-readme?view=azure-java-stable#defaultazurecredential) |
| **Enterprise application** | Use credentials from your Azure Application.                           | - **Client ID** <br> - **Tenant ID**                                                                                                                           |
| **Client secret**          | Provide specific credentials from your Azure Application.              | - **Client ID** <br> - **Client Secret** <br> - **Tenant ID**                                                                                                  |
| **Client certificate**     | Utilize certificate-based authentication with your Azure Application.  | - **Client ID** <br> - **Tenant ID** <br> - Upload the relevant certificate                                                                                    |

> **Note**: If you belong to an Azure Entra ID Group, you must add the **AD Group** name to your Connection
> configuration. This step, possibly requiring admin assistance, involves right-clicking on your database in the **Database
> Navigator** and selecting **Edit Connection**. In the ensuing dialog, navigate to the **Connection Settings** tab and input your
> **AD Group** name in the designated field.
