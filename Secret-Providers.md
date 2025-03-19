<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/dbeaver-team-edition/) editions only.

### Overview

DBeaver supports cloud-based secret providers from [**AWS Secrets Manager**](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-net-applications-security/configure-asm.html) and [**HashiCorp Vault**](https://docs.api7.ai/apisix/how-to-guide/security/secrets-management/manage-secrets-in-hashicorp-vault).

Before configuring a secret provider in DBeaver, ensure that:

- **AWS Secrets Manager** or **HashiCorp Vault** is set up.
- You have the necessary access permissions.

### Configuring secret provider

1. Open **Window -> Preferences -> Connections -> Secret providers**.
2. Click **Add**.
3. Select a provider from the dropdown menu and click **OK**.

#### AWS secret provider settings

1. Fill in the required fields.

   | Field        | Description                                                                                                                                 |
   |--------------|---------------------------------------------------------------------------------------------------------------------------------------------|
   | **Name**     | Identifier for the secret configuration in DBeaver.                                                                                |
   | **Cloud**    | AWS configuration settings. For more details on configuring AWS Cloud in DBeaver, see [AWS Cloud Explorer](AWS-Cloud-Explorer.md). |
   | **Region**   | AWS region where secrets are stored.                                                                                                        |

2. Click **OK** and **Apply and Close** to save the configuration.

#### Vault secret provider settings

1. Fill in the required fields.

   | Field        | Description                                                                 |
   |--------------|-----------------------------------------------------------------------------|
   | **Name**     | Identifier for the secret configuration in DBeaver.                |
   | **Server**   | URL of the Vault server used to retrieve secrets.                           |
   | **Token**    | Authentication token required to access the Vault server.                   |

2. Click **OK** and **Apply and Close** to save the configuration.
3. [Import certificate](Managing-Truststore-Settings.md#import-certificates) if required.

### Creating a connection

1. Start [creating a connection](Create-Connection.md)
2. In the **Create Connection** wizard, go to the **Main** tab, choose secret provider configuration and enter the
   secret name in the **Secret parameters** field.

   > The secret name must match the name stored in **AWS Secrets Manager** or **HashiCorp Vault**:
   >
   > - For **Vault**, use the following format `secret/your_secret_name`.
   > - For **AWS**, use `your_secret_name`.

3. If the secret doesn’t include all required details (such as the `host` or `port`), enter them manually in the
   connection settings.
4. Click the **Test Connection** button to verify your settings. If configured correctly, DBeaver will
   establish a connection using the **Secret Provider**.
5. Click **Finish** to save the connection.
