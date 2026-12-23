# Devolens Offline Licensing for .NET SDKs

[Devolens](https://devolens.com/) (formerly Cryptolens) helps you license a .NET library or SDK that other developers use in their applications. Your SDK verifies a signed certificate locally, so the finished application can run without contacting Devolens.

This approach works with .NET Framework, .NET Core, Mono, Unity and .NET Standard. Use it when you want to decide which applications may call your SDK.

## Getting started

- **I publish an SDK.** Follow the [vendor guide](Vendor.md) to configure Assembly Signer and add certificate verification to your library. The verification method is available in `Cryptolens.Licensing` 4.0.21 and later.
- **I use a licensed SDK.** Follow the [developer guide](Developer.md) to create a certificate for your application. Use the graphical tool for a single build or the command-line tool to automate signing.

## How it works

1. The SDK vendor supplies a configured copy of Assembly Signer.
2. The developer gives Assembly Signer the license key and the path to the application assembly. The tool obtains a signed certificate.
3. When an end user runs the application, the SDK verifies the certificate. It can then check the license’s expiration date and feature flags.

## Which assemblies need a certificate?

Suppose you sell a charting library. A developer uses it in a reporting application and a separate dashboard. Each application needs its own certificate. A shared wrapper needs its own certificate only if it also calls the SDK independently.

See the [C# SDK and test application](https://github.com/Cryptolens/Examples/tree/master/sdk-licensing/c%23) and the [SDK licensing guide](https://help.cryptolens.io/licensing-models/sdk-licensing).

## Questions

Contact [support@cryptolens.io](mailto:support@cryptolens.io) if you need help deciding which assemblies to sign.
