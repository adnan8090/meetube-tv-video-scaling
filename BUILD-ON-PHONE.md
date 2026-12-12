# Build MeeTube TV APK from an Android phone

This project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`. GitHub builds the APK in the cloud, so Android SDK and Gradle do not need to be installed on the phone.

## 1. Install the phone tools

Install **Termux** from F-Droid, open it, then run:

```sh
pkg update -y && pkg install git gh unzip -y
termux-setup-storage
```

Allow Termux access to your phone storage when Android asks.

## 2. Create a private GitHub repository and upload this source

1. Download and extract `MeeTube-TV-Video-Scaling-source.zip` on your phone.
2. In Termux, change to the extracted project folder. For example, if it is in Downloads:

```sh
cd ~/storage/downloads/meetube-tv-main
```

3. Sign in to GitHub through the browser flow:

```sh
gh auth login
```

Choose GitHub.com, HTTPS, and **Login with a web browser**. Follow the code prompt.

4. Initialise Git, save the files in a commit, then create a private repository and push:

```sh
git init -b main
git add .
git commit -m "Add MeeTube TV video scaling"
gh repo create meetube-tv-video-scaling --private --source=. --remote=origin --push
```

If Git asks for your identity, set it once with `git config --global user.name "Your Name"` and `git config --global user.email "your-github-email@example.com"`, then repeat the commit.

The project root must contain `package.json`, `package-lock.json`, `build.mjs`, `android/`, `src/`, and `apps/`. The `.github/workflows/` folder must also be present.

## 3. Build the APK

The first push to `main` starts the GitHub Actions workflow automatically. To run it manually later:

1. Open the repository in your phone browser.
2. Tap **Actions** → **Build MeeTube TV APK** → **Run workflow**.
3. Wait for the run to finish successfully.
4. Open the completed run, scroll to **Artifacts**, and download `MeeTube-TV-Video-Scaling-APK`.
5. Extract the downloaded ZIP and install `app-debug.apk`. Android may ask you to allow installs from the browser or file manager.

The workflow creates a debug-signed test APK with a separate package ID (`io.yash.meetube.tv.v2`), so it can be installed alongside the official MeeTube TV app rather than replacing it. It is not a Play Store/release-signed build.

## Video scaling behaviour

- **Fit Original**: keeps the full picture visible; bars may appear. Uses the Android native player when enabled.
- **Fill Screen (Crop)**: fills the available area and crops edges when needed. Android's native player uses its crop scaling mode.
- **Stretch**: fills the available area without preserving aspect ratio. This mode uses the WebView video player because the native decoder does not expose non-uniform stretching; performance may differ on high-resolution/high-frame-rate videos. Copy-protected streams that require Android's native DRM player keep their playback compatibility and may remain in Fit Original mode.

The source changes are type-checked before the APK build. A successful GitHub Actions run is still needed to confirm the Android build on a clean runner.
