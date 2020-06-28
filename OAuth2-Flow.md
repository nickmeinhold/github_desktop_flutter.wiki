



## Ideas Explored 

#### Use deep links to return the auth code to the app 

- see [Implementing Firebase GitHub Authentication in Flutter](https://medium.com/flutter-community/implementing-firebase-github-authentication-in-flutter-1c49a172c648)
  - this may not work for macOS, according to [Deep linking into macOS apps | Pedro Piñera](https://ppinera.es/2019/02/13/deep-linking-into-macos-apps/) we need to use a custom URL scheme
- Apple Doco: [Defining a Custom URL Scheme for Your App | Apple Developer Documentation](https://developer.apple.com/documentation/uikit/inter-process_communication/allowing_apps_and_websites_to_link_to_your_content/defining_a_custom_url_scheme_for_your_app)

There is a nice plugin but unfortunately doesn't support macOS at this stage
- avioli/uni_links: Flutter plugin for accepting incoming links.

#### Use a flutter webview for the sign in sequence 

- being worked on but who knows when it will arrive:
  - see flutter/flutter - [webview_flutter] Add macOS support (41725)

#### Use OAuth2Flow of the github package 

Currently partly doing this, not sure if there's any point, maybe better to just do it myself 
