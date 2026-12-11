# Wirex CocoaPods Specs

CocoaPods specifications for Wirex SDKs.

CocoaPods trunk stopped accepting new podspecs on 2 December 2026. New versions of `WirexMobileSDK` are published
here. The same versions are also available as a Swift package:
[wirexpay/baas-mobile-ios-sdk](https://github.com/wirexpay/baas-mobile-ios-sdk).

## Use

Add this source to your `Podfile`, above the CocoaPods CDN:

```ruby
source 'https://github.com/wirexpay/cocoapods-specs.git'
source 'https://cdn.cocoapods.org/'
```

Then depend on the SDK as before:

```ruby
pod 'WirexMobileSDK', '~> 0.4.6'
```

The React Native package `@wirexapp/mobile-sdk` and the Flutter package `wirex_mobile_sdk` depend on
`WirexMobileSDK`. An iOS app that uses either package needs the same two `source` lines.

## Contents

| Pod | Versions |
|---|---|
| `WirexMobileSDK` | 0.3.1 to 0.4.6 |

This repository holds the specifications only. Each version's framework is attached to the release of the same
version in wirexpay/baas-mobile-ios-sdk.
