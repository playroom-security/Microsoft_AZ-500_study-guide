

```c
In this demo you are going to create a configure a system-assigned managed identity for a virtual machine. To see how this can be used, we'll also run some Azure CLI commands from the VM itself.

To help simplify the setup of this demo, you may use the click-to-deploy button below.

Notes about following along:

- We will use the registered app you created in a previous demo
- Follow the instructions below to use the click-to-deploy resources
- The VM will be deployed with everything you need for the demo
- You should delete all resources once you have completed this demo
    - Delete the resource group and all included resources
    - Delete the secret you created for the application (don't delete the app itself)
- You may use whatever RDP client you would like, supported on you OS
- We will quickly step through Azure RBAC, but that is not the focus of this demo (and is explored later in this course)

Commands:

- Login to Azure: `az login --identity`
- List resources in your Azure subscription: `az resources list`
```

