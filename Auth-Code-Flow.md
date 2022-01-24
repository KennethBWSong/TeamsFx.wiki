***This doc is for extension version >= 3.3.0, cli version >= 0.11.0 and SDK version >= 0.5.0.***

***If you are facing with errors with old projects or SDK, please go to the [Migrate](#migrate) or [FAQ](#faq) for solutions.***

## What is Auth Code Flow with PKCE

*You can find more detail about Auth Code Flow on Microsoft Identity Platform [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow).*

The OAuth 2.0 authorization code grant can be for authentication and authorization in most application types, including web applications, single-page applications, and natively installed applications. You can use the OAuth 2.0 authorization code flow to securely acquire access tokens and refresh tokens for your applications, which can be used to access resources that are secured by an authorization server. The refresh token allows the client to acquire new access (and refresh) tokens once the access token expires, typically after one hour.

## Technical Detail

*This part is only for projects with Tab capability.*

TeamsFx SDK uses [msal-browser](https://www.npmjs.com/package/@azure/msal-browser) for Auth Code Flow with PKCE authentication. 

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
      2. If "code" exists in the response, will return error. You can check [here](#how-to-solve-the-error-found-auth-code-in-response-auth-code-is-not-support-for-current-version-of-sdk-please-refer-to-the-help-link-for-how-to-fix-the-issue-httpsakamsteamsfx-auth-code-flow) for detail.
      3. If "sessionStorage" exists in the response, will set the key value pairs to the session storage.

   After that, the login flow has been completed. You can call the following command to get the graph client.

   ```
   const graph = createMicrosoftGraphClient(credential, scope);
   ```

2. Get Token Flow

   When get token flow is triggered, Teams SDK will first try to use msal to check whether Access Token exists in session storage. Here msal will handle the scenario that the token exists and is expired. If succeeded, return Access Token. If failed to get Access Token from session storage, Teams SDK will try to use msal to launch silent SSO. If succeeded, return Access Token. If failed in silent SSO, you need to trigger the login flow to get Access Token.


## Migrate

If you are working on a existing project and want to use the latest SDK, please follow the steps below to migrate your project.

*Existing projects is supported on New Teams Toolkit and TeamsFx Cli.*

1. Install latest Teams Toolkit or cli.
   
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

    When provision or local-debug, TeamsFx toolkit or cli will add a new type "Single Page Application" to the redirect uri of your Azure AD app. The rediect uri of the type will be:
    ```
    ${frontendEndpoint}/blank-auth-end.html
    ${frontendEndpoint}/auth-end.html?clientId=${clientId}
    ```

## FAQ

### How to solve the error: "Found auth code in response. Auth code is not support for current version of SDK. Please refer to the help link for how to fix the issue: https://aka.ms/teamsfx-auth-code-flow.".

  This error may occur when you are working with project created using Teams Toolkit 3.3.0 or later on a project that not using Auth Code Flow with PKCE. Please refer to [Migrate](#migrate) for how to update your project, or you can simply downgrade your SDK version to `^0.4.0`.

### How to solve the error: "If you see "AADSTS50011: The reply URL specified in the request does not match the reply URLs configured for the application", in the popup window, you may be using unmatched version for TeamsFx SDK (version >= 0.5.0) and Teams Toolkit (version < 3.3.0) or cli (version < 0.11.0)."

  This error may occur when you are using toolkit earlier than 3.3.0 or cli earlier than 0.11.0 to provision a project created using Teams Toolkit 3.3.0 or later. You need to upgrade your toolkit or cli to latest version and provision the project again to run this app.

### How to sole the error: "simpleAuthEndpoint in configuration is invalid".
     
  This error may occur when you are using SDK eariler than 0.5.0 on a up-to-date project created using Teams Toolkit 3.3.0 or later. You need to upgrade the SDK version to version >= 0.5.0.