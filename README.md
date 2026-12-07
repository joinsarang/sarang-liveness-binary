# sarang-liveness-binary

Prebuilt `SarangLiveness.xcframework` for the Sarang iOS app: selfie liveness capture through
Amazon Rekognition Face Liveness, with AWS Amplify and the AWS SDK linked inside.

This repo holds no code. Each build is a release:

- **Download:** see [Releases](../../releases). Each release, tagged `liveness-<stamp>`, has
  `SarangLiveness.xcframework.zip` and `THIRD_PARTY_LICENSES.txt`.
- **Source:** `Packages/SarangLiveness` in the ios-app repo, where all changes are made and reviewed.
- **Publishing:** `scripts/ios liveness --publish` in ios-app builds the framework, uploads a release
  and writes its URL and SHA-256 checksum into `Packages/SarangLivenessBinary/Package.swift`.
  Swift Package Manager downloads the release and checks that checksum.

Don't upload or edit releases by hand: the app pins each one by its checksum.

## Licences

The framework contains open-source libraries, mostly Apache 2.0 (AWS Amplify, AWS SDK for Swift,
SwiftNIO and others) and SQLite.swift under MIT. Each release's `THIRD_PARTY_LICENSES.txt` holds
their licence texts and notices. Not affiliated with or endorsed by Amazon Web Services.
