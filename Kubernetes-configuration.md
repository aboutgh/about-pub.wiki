<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/dbeaver-team-edition/) editions only.

In some scenarios, you may need to interact with databases that are part of a Kubernetes cluster. DBeaver offers a way
to configure Kubernetes settings to facilitate this. Before proceeding, ensure that you meet the following
prerequisites:

- You must have the [kubectl](https://kubernetes.io/docs/tasks/tools/) tool installed on your local machine.
- You need a Kubernetes [configuration file](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/).
  Use the local one or consult your administrator for access.


## Setting up Kubernetes

To set up a tunnel to a Kubernetes cluster in DBeaver, you need to configure the following settings:

1) First, you need to add a Network Handler for Kubernetes. To do this, click on the **Network configurations...** button
and select **Kubernetes**.

   ![](images/ug/network/k8s/add-kubernetes.png)

2) After making your selection, a new tab will appear in the menu at the top, where you can proceed to configure the various
   settings.

   ![](images/ug/network/k8s/connection-kubernetes.png)

Here you need to fill out the following fields:

| Field         | Description                                                                                                                                                                                                                                                               |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Configuration | Specify the path to your Kubernetes configuration file.                                                                                                                                                                                                                   |
| Context       | Manually select a **kube-context** if your configuration offers multiple contexts for different clusters. The default setting is `default`.                                                                                                                               |
| Namespace     | The default value is `default`, but this may differ in managed Kubernetes environments. Obtain the correct namespace from your `kubectl` config.                                                                                                                          |
| Resource      | By clicking the **Find Resource** button <img src="images/ug/network/k8s/find-resource.png" style="width:20px; height:20px"/> next to the field, a list of available services to connect to will open. From this list, you can select the service you wish to connect to. |
| Port          | Configure Kubernetes port forwarding by using `kubectl`.                                                                                                                                                                                                                  |

**Tip**: When clicking the dropdown menus in **Context** and **Namespace**, you can select settings directly from
your `kubectl` config.

### Kubectl settings

The Kubernetes Command-Line Tool, `kubectl`, is essential for interacting with Kubernetes clusters and is integral to
the functioning of DBeaver's Kubernetes features. Learn more in the [official Kubernetes documentation](https://kubernetes.io/docs/reference/kubectl/).

To configure `kubectl` settings, you have two options:

1) Click on **Configuration** button on the Kubernetes connection settings page to access the `kubectl` settings.

2) Alternatively, navigate to **Window** -> **Preferences** -> **Connections** -> **Command Line Tools** -> **Kubernetes** to specify the
   path to your `kubectl` executable.

### Testing port forwarding

The **Test port forwarding** button utilizes the `kubectl port-forward` feature to enable secure access to
applications running inside Pods from your local machine. This provides a secure way to interact with the application
without exposing it to the outside world. Learn more in the [official Kubernetes documentation](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/).

To test port forwarding:

1) Fill out the necessary Kubernetes settings as described in the previous section.

2) Click on the **Test port forwarding** button to initiate the port forwarding process.

If the test is successful, this confirms that you can securely access the targeted Kubernetes resource from your local
machine using the configured port settings.
