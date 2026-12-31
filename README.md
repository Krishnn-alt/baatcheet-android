# Baatcheet for Android

Baatcheet is an unofficial Android client for the federated Matrix network, based on [Element X Android](https://github.com/element-hq/element-x-android) and its Matrix Rust SDK. It supports encrypted conversations, text, and emoji. No Baatcheet-operated chat server is required: users sign in with accounts on Matrix homeservers and can message people across the network.

## Build an APK

The repository's **Build Baatcheet APK** GitHub Actions workflow builds a debug APK on pushes to `main` and on manual runs. Download the `baatcheet-debug-universal` artifact from the completed workflow run.

To build locally with Android Studio or an installed Android SDK:

```sh
./gradlew :app:assembleGplayDebug
```

The debug APK is written under `app/build/outputs/apk/gplay/debug/`.

## Security and licensing

Messages in encrypted Matrix rooms use Matrix end-to-end encryption provided by the upstream Rust SDK. Verify devices with your contacts for stronger protection against account or device impersonation. This Baatcheet fork has not had an independent security audit; do not treat the rebranding as a security certification.

Analytics and Firebase push are disabled in this build. Push notifications require a separately configured provider; Matrix sync and chat do not require Baatcheet to operate a server.

This project is licensed under AGPL-3.0-only. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for attribution and terms. Baatcheet is not affiliated with or endorsed by Element.
