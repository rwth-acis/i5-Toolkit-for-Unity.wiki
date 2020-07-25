# OpenID Connect Client

![OpenID Connect Client](figures/Logos/OpenIDConnectClient.svg)

## OpenID Connect

OpenID Connect is a single sign-on solution for user authentication.
Users can log in at a central login page that is provided by the OpenID Connect provider, e.g. Google or Learning Layers.
As a result of the successful login, the application receives an access token that can be used to request protected resources or data about the logged in user.

For users, OpenID Connect has the advantage that they only need one account at the OpenID Connect provider.
This account can be reused in all applications that support the provider's OpenID Connect sign-in.
Moreover, users do not have to trust that clients protect their login credentials and developers do not have to administer such credentials.
Critical information such as the user name and password are always entered at the central login page of the OpenID Connect provider.
This also means that the client never sees the user's credentials.
Instead, the client only receives an access token after the login.
Such an access token is only valid for a limited amount of time.
Moreover, the user has to agree to *scopes* which list the kind information that the application is allowed to access.
The user can revoke these access rights at any time.

## Usage

### Service Initialization

Register a `OpenIDConnectService` at the [service manager](Service-Core.md).
This can e.g. be done using a [bootstrapper](Service-Core.md#Bootstrappers) by following these steps:

1. In the bootstrapper script, create a field of the type `OpenIDConnectServiceConfiguration` that is accessible in the inspector.
   Add the bootstrapper and the service manager to the same GameObject in the scene.
   In the inspector, the bootstrapper component will give you options to specify a redirect page and a client data object.
2. In the `InitializeServiceManager()` method, create a new `OpenIDConnectService` object.
   You can pass the `OpenIDConnectServiceConfiguration` object in the inspector so that the service will use the given settings.
3. Before you can access the OpenID Connect workflow, you have to assign the service's `OidcProvier`.
   The `OidcProvider` is the specific implementation to access the API of a OpenID Connect provider, e.g. Learning Layers.
4. Finally, register the service instance at the service manager.

Here is an example bootstrapper:
```[C#]
public class LearningLayersBootstrapper : MonoBehaviour, IServiceManagerBootstrapper
{
    [SerializeField]
    private OpenIDConnectServiceConfiguration openIdConnectServiceConfiguration;

    public void InitializeServiceManager()
    {
        OpenIDConnectService oidc = new OpenIDConnectService(openIdConnectServiceConfiguration);
        oidc.OidcProvider = new LearningLayersOIDCProvider();
        ServiceManager.RegisterService(oidc);
    }
}
```

### Switching between OpenID Connect Providers

The `OidcProvider` is an implementation that specifies how the authentication API of a provider should be used.
Currently, the toolkit supports the following OpenID Connect providers:

- [Learning Layers](https://api.learning-layers.eu/o/oauth2/)

You can add support for further OpenID Connect providers by creating a class that implements the `IOidcProvider` interface.
The class has to define how to access the different API endpoints of the provider to retrieve information such as the access token.

In the example in the previous section, we assigned the `OidcProvider` during the initialization phase.
However, it is also possible to set this property just before calling the login function, e.g. to give the user a choice between different providers.

### Client Registration

An application can only use a provider's OpenID Connect API, if you have registered a client at the API.
This is a manual step that has to be done once at the beginning of the development.
During the registration process, the provider will generate a client ID and a client secret.
To access the API's methods, the client has to include these credentials in the requests.

**Protect your client data**. As the name suggests, your client secret (and other client data as well) should be kept confidential.
Therefore, they should be excluded if the project's source code is uploaded to public places such as GitHub.
To solve this, the OpenID Connect Service can load client credentials from a separate file in the project.
To define the client credentials, right-click somewhere in your Assets folder or any subfolder and choose *"Create > i5 Toolkit > OpenID Connect Client Data* to create the file.
If you select it, you can enter the client credentials in Unity's inspector.
If you are using Git, you can now add the created file to *.gitignore* so that it will not be uploaded.
In the setup instructions of your project, include a note that each developer has to create their own client credentials and add them to the file.

#### Registration of a Learning Layers Client

### Starting the Login Process

### Accessing User Data

### Using the Access Token

## Example Scene

