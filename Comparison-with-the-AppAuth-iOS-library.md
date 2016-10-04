> AppAuth for iOS is a client SDK for communicating with OAuth 2.0 and OpenID Connect providers. It strives to directly map the requests and responses of those specifications, while following the idiomatic style of the implementation language. In addition to mapping the raw protocol flows, convenience methods are available to assist with common tasks like performing an action with fresh tokens.

https://github.com/openid/AppAuth-iOS

# OpenID Connect Discovery
In addition to support for OAuth, AppAuth also supports OpenID Connect. Part of this support are methods for OpenID Connect Discovery. Providers with support for OpenID Connect Discovery (https://openid.net/specs/openid-connect-discovery-1_0.html) can be queried for their configuration, which removes the need for most hardcoded endpoints and parameters in the client app, making it more flexible at the cost of a few more network calls. 

The SSOService only has support for OAuth.

# Idiomatic style
The SSOService SDK uses delegates to interface with the implementing app. Logic handling tokens or errors therefore mostly reside in their own methods of the delegate object.  
AppAuth on the other hand uses blocks, requiring a more in-line code style when handling responses from the SDK.

Both SDKs require the app to add a custom url scheme to info.plist and pass incoming url request to the SDK in the appdelegate. 

# Fallback mechanisms
Both SDKs use SFSafariViewController on iOS 9 and higher to present the user with an authentication dialog. On iOS 8 and lower AppAuth switches to the Safari app, while SSOService presents a custom browser using UIWebView, keeping the user in the same app.

# Features
The SSOService SDK is built for a single purpose and has limited configuration options. SSOService requires only an endpoint, consumer ID, state and delegate parameters to function. Authorization with AppAuth requires a bit more code and configuration, to ensure compatability with most providers.

AppAuth provides a set of methods to keep tokens up to date and provides a simple way to automatically refresh tokens, before a request to an API is made.

In addition to iOS, AppAuth also supports macOS. 