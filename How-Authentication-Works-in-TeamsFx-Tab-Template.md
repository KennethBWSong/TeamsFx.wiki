***This doc is for Teams Toolkit version >= 3.3.0, TeamsFx CLI version >= 0.11.0 and TeamsFx SDK version >= 0.5.0.***

***If you are facing errors with old projects or SDK, please go to the [Migrate](#migrate) or [FAQ](#faq) for solutions.***

## Overview

To access user information protected by Azure Active Directory and to access data from services like Facebook and Twitter, the app establishes a trusted connection with those providers. If the app uses Microsoft Graph APIs in the user scope, authenticate the user to retrieve the appropriate authentication tokens.

Microsoft Teams provides general [authentication flow](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/authentication/auth-flow-tab) for Teams Tab apps to login users. The sequence chart below shows how the authentication flow works in a Teams Tab app.

![sequence chart](https://docs.microsoft.com/en-us/microsoftteams/platform/assets/images/authentication/tab_auth_sequence_diagram.png)


## How Authentication Flow works in TeamsFx Tab template

In TeamsFx Tab template, we leverage the Authentication Flow for Teams Tab app and [AAD Auth Code Flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow) to provide user login exerience in Teams Tab apps. The template provides a simple Teams Tab that can get user login information.

Latest TeamsFx SDK uses [msal-browser](https://www.npmjs.com/package/@azure/msal-browser) for Auth Code Flow with PKCE authentication. 

1. Login Flow

   1. In Teams Tab app, run following command to trigger the login flow.
      ```
      await credential.login(scope);
      ```

      *Note that you need to run the following command to new a TeamsUserCredential instance.*
      ```
      const credential = new TeamsUserCredential();
      ```

      **Due to the [limition](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-initializing-client-applications#single-instance-and-configuration) of msal, multiple instance of TeamsUserCredential is not recommanded.**

   2. TeamsFx SDK will popup a window and navigate to auth-start.html under `tabs/public` in your project. 

      *TeamsFx SDK will by default read `REACT_APP_START_LOGIN_PAGE_URL` from env as the endpoint of auth-start.html. You can customize your enpoint by updating the endpoint of `initiateLoginEndpoint` under `authentication` in `loadConfiguration()` in [useTeamsFx.js](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/js/default/src/components/sample/lib/useTeamsFx.js) or [useTeamsFx.ts](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/ts/default/src/components/sample/lib/useTeamsFx.ts). For example:*
      ```
      loadConfiguration({
        authentication: {
          initiateLoginEndpoint: your-auth-start-page,
          clientId: clientId,
        },
        ...
      });
      ```
      
   3. In auth-start.html, will navigate to AAD login page using [msal](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-browser/docs/login-user.md#login-the-user).

      *You can find the template of auth-start.html [here](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/js/default/public/auth-start.html) for javascript and [here](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/ts/default/public/auth-start.html) for typescript.*

   4. After login in AAD login page, will redirect to auth-end.html. In auth-end.html, will use [msal](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-browser/docs/initialization.md#redirect-apis) to use Auth Code Flow with PKCE. Since msal use the session storage for [cache](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-browser/docs/caching.md), will return session storage to SDK. The schema of response will be:
      ```
      {
        "sessionStorage": {
          "key": "value",
          ...
        },
        ...
      }
      ```

      *You can find the template of auth-end.html [here](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/js/default/public/auth-end.html) for javascript and [here](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/ts/default/public/auth-end.html) for typescript.*

   5. TeamsFx SDK will get the response from auth-end page, and will:
      1. If response is empty or can not parse to JSON object, will return error.
      2. If "code" exists in the response, will return error. You can check [here](#how-to-solve-the-error-found-auth-code-in-response-auth-code-is-not-support-for-current-version-of-sdk) for detail.
      3. If "sessionStorage" exists in the response, will set the key value pairs to the session storage.

   After that, the login flow has been completed. You can call the following command to get the graph client.

   ```
   const graph = createMicrosoftGraphClient(credential, scope);
   ```

2. Get Token Flow

   When get token flow is triggered, Teams SDK will first try to use msal to check whether Access Token exists in session storage. Here msal will handle the scenario that the token exists and is expired. If succeeded, return Access Token. If failed to get Access Token from session storage, Teams SDK will try to use msal to launch silent SSO. If succeeded, return Access Token. If failed in silent SSO, you need to trigger the login flow to get Access Token.


## How to migrate from SDK version earlier than 0.5.0 to latest SDK

If you are working on a existing project and want to use the latest SDK, please follow the steps below to migrate your project.

*Existing projects is supported on New Teams Toolkit and TeamsFx CLI.*

1. Install latest Teams Toolkit or TeamsFx CLI.
   
2. Remove Simple Auth Plugin from Active Plugins
   
   Open `.fx/projectSettings.json`, remove `fx-resource-simple-auth` from `activeResourcePlugins` under `solutionSettings`.

3. Update SDK version.

    Open a terminal and navigate the `/tabs` and run:

      ```
      npm install @microsoft/teamsfx@latest
      ```

4. Update auth-start.html and auth-end.html.

    * Find the tempate:
      * For javascript: [auth-start.html](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/js/default/public/auth-start.html) and [auth-end.html](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/js/default/public/auth-end.html).
      * For typescript: [auth-start.html](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/ts/default/public/auth-start.html) and [auth-end.html](https://github.com/OfficeDev/TeamsFx/blob/main/templates/tab/ts/default/public/auth-end.html).

    * Open `tabs/public`, and replace current `auth-start.html` and `auth-end.html` with template.

5. For remote, you need to provision and deploy your project. For local debug, you can run local debug directly. After that, the app should work using Auth Code Flow with PKCE.

    During provision or local-debug, Teams Toolkit or TeamsFx CLI will add a new type "Single Page Application" to the Redirect URI of your Azure AD app. The Redirect URI of the type will be:
    ```
    ${frontendEndpoint}/blank-auth-end.html
    ${frontendEndpoint}/auth-end.html?clientId=${clientId}
    ```

## FAQ

### How to solve the error: "Found auth code in response. Auth code is not support for current version of SDK.".

  This error may occur when you are working with project created using Teams Toolkit 3.3.0 or later on a project that not using Auth Code Flow with PKCE. Perhaps the project is created by earlier version of Teams Toolkit. Please refer to [Migrate](#migrate) for how to update your project, or you can simply downgrade your SDK version to `^0.4.0`.

### How to solve the error: "If you see "AADSTS50011: The reply URL specified in the request does not match the reply URLs configured for the application", in the popup window, you may be using unmatched version for TeamsFx SDK (version >= 0.5.0) and Teams Toolkit (version < 3.3.0) or cli (version < 0.11.0)."

  This error may occur when you are using Teams Toolkit version earlier than 3.3.0 or TeamsFx CLI version earlier than 0.11.0 to provision a project created by Teams Toolkit 3.3.0 or later which is using SDK 0.5.0 or later. You need to upgrade your Teams Toolkit or TeamsFx CLI to latest version. Provision the project again before you run the app.

### How to solve the error: "simpleAuthEndpoint in configuration is invalid".
     
  This error may occur when you are using TeamsFx SDK version eariler than 0.5.0 on an up-to-date project created by Teams Toolkit version 3.3.0 or later. You need to upgrade the SDK version to >= 0.5.0.