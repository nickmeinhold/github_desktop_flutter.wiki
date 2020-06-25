# Next Steps 

- find a way to test either end (web app / mac app) 
  - helpful resources: 
    - [deep linking - iOS - Bug With Universal Links - Stack Overflow](https://stackoverflow.com/questions/37369596/ios-bug-with-universal-links)
    - [App Search API Validation Tool - Apple Developer](https://search.developer.apple.com/appsearch-validation-tool/)
    - [AASA Validator | Branch](https://branch.io/resources/aasa-validator/)

# Questions 

Does it need to be a clicked link?  
- still not sure, see [deep linking - iOS - Bug With Universal Links - Stack Overflow](https://stackoverflow.com/questions/37369596/ios-bug-with-universal-links)

# Latest Notes, to be organised 

The Apple App Site Association file needs to be accessible at: 
https://flutter-github-desktop.firebaseapp.com/.well-known/apple-app-site-association

The Identifier is at: [Certificates, Identifiers & Profiles - Apple Developer](https://developer.apple.com/account/resources/identifiers/bundleId/edit/7D4B9FF6K3)

# Strategies 

- put the Apple App Site Association file in `web/.well-known` (other locations are deprecated) 
- target 10.15 (may not be necessary but if supporting iOS13 / macOS10.5 or later we can use simpler syntax for the `Apple App Site Association file`)  

# Docs 

## Intro 
 
[Universal Links - Apple Developer](https://developer.apple.com/ios/universal-links/)

## Setting Up Universal Links 

WWDC 
- [What's New in Universal Links - WWDC 2019 - Videos - Apple Developer](https://developer.apple.com/videos/play/wwdc2019/717/) 

Articles 
- [Enabling Universal Links | Apple Developer Documentation](https://developer.apple.com/documentation/uikit/inter-process_communication/allowing_apps_and_websites_to_link_to_your_content/enabling_universal_links)
- [Supporting Associated Domains in Your App | Apple Developer Documentation](https://developer.apple.com/documentation/safariservices/supporting_associated_domains_in_your_app)
- [App Search Programming Guide: Support Universal Links](https://developer.apple.com/library/archive/documentation/General/Conceptual/AppSearch/UniversalLinks.html#//apple_ref/doc/uid/TP40016308-CH12-SW1)

## Using Universal Links 
- [Allowing Apps and Websites to Link to Your Content | Apple Developer Documentation](https://developer.apple.com/documentation/uikit/inter-process_communication/allowing_apps_and_websites_to_link_to_your_content)

# Other References 

## Helpful Tips 
- [Universal Links – A Few Things to be Prepared for – Shine Solutions Group](https://shinesolutions.com/2017/06/15/universal-linking-a-few-things-to-be-prepared-for/) 
- [Setting up iOS Universal Links](https://gist.github.com/anhar/6d50c023f442fb2437e1) 

## Potentially Helpful 
- [avioli/uni_links: Flutter plugin for accepting incoming links.](https://github.com/avioli/uni_links) 
- [Deep linking into macOS apps | Pedro Piñera Feb 2019](https://ppinera.es/2019/02/13/deep-linking-into-macos-apps/)

## Alternatives 

### Deep Links 

- [Deep Links and Flutter applications. How to handle them properly.](https://medium.com/flutter-community/deep-links-and-flutter-applications-how-to-handle-them-properly-8c9865af9283)

### URL Schemes 

- [Defining a Custom URL Scheme for Your App | Apple Developer Documentation](https://developer.apple.com/documentation/uikit/inter-process_communication/allowing_apps_and_websites_to_link_to_your_content/defining_a_custom_url_scheme_for_your_app)