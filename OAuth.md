## OAuth 2

### Example
Have you ever clicked "Log In" on a website and it gave you an option to sign-in using your account credentials from a _different_ website? That's OAuth, an open-standard authorization protocol. Another example might be less obvious because of the work being done behind the scenes. When you attach a cloud-stored file to someone as an email attachment, OAuth could be used behind the scenes between the email system and storage host (maybe iCloud, Google Drive, or OneDrive) to authenticate and attach the files without the user needing a second log-in.

### Roles
There are a few key players in an OAuth exchange.
* **The Third-Party Application: "Client"** - This is the application asking you for access to some other account. "This app would like access to your Facebook credentials to log in"
* **The API: "Resource Server"** - This is the server being used to access your account info.
* **The Authorization Server** - This is the server that actually presents the authorization interface (the "allow"/"don't allow" page) to the user where they approve or deny the request for access.
* **The User: "Resource Owner"** - You! The person that actually gives authorization, says "yes"/"no".

## Resources
### Read
* [OAuth2 simplified][1]
* [Build a Node API with OAuth][2]
### Skim
* [OAuth wiki][3]
### Bookmark
* [google OAuth2 docs][4]
* [google openid docs][5]
* [google OAuth server side][6]
### Other
* [What is OAuth? How the open authorization framework works][7]

[1]: https://aaronparecki.com/oauth-2-simplified/
[2]: https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node
[3]: https://en.wikipedia.org/wiki/OAuth
[4]: https://developers.google.com/identity/protocols/OAuth2
[5]: https://developers.google.com/identity/protocols/OpenIDConnect
[6]: https://developers.google.com/identity/protocols/OAuth2WebServer
[7]: https://www.csoonline.com/article/3216404/what-is-oauth-how-the-open-authorization-framework-works.html