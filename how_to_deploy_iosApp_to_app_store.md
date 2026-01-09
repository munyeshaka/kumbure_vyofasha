# Full Tutorial: iOS Deployment with GitHub Actions & Fastlane 
## Without your own Mac but github actions (that has Mac)
### Capacitor + Nuxt.js + Fastlane + GitHub Actions (can work also for vue.js + react.js + angular.js, ...)


This guide provides the complete, copy-pasteable configuration for your automated iOS deployment pipeline.

---

## ⚡ Quick Definitions

- **GitHub Actions**: The **Engine**. Runs on GitHub's cloud. It orchestrates the process: checking out code, installing dependencies, and triggering Fastlane.
- **Fastlane**: The **Pilot**. Handles mobile-specific heavy lifting: code signing (`match`), versioning, building (`gym`), and uploading (`deliver`).

---

## 📂 File #1: `.github/workflows/deploy_ios.yml` (in root of your project)
This file defines the GitHub Action. It sets up the environment and runs the build sequence.

```yaml
# File: .github/workflows/ios-deploy.yml
name: iOS Deploy (Nuxt + Capacitor)

# Manual trigger workflow
on:
  workflow_dispatch:
    inputs:
      bundle_id:
        description: 'Bundle ID of the app'
        required: true
        default: 'com.company.youApp'

jobs:
  build-and-deploy:
    runs-on: macos-latest
    defaults:
      run:
        shell: bash

    steps:
      # Step 1: Checkout repository
      - name: Checkout Repository
        uses: actions/checkout@v3

      # Step 2: Setup Node.js for Nuxt + Capacitor
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 22
          cache: 'npm'

      # Step 3: Install npm dependencies
      - name: Install npm dependencies
        run: npm install

      # Step 4: Build Nuxt app
      - name: Build Nuxt app
        run: npm run generate

      # Step 5: Sync Capacitor to iOS
      - name: Sync Capacitor iOS
        run: npx cap sync ios

      # Step 6: Set up Ruby for Fastlane
      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.2
          bundler-cache: true
          working-directory: ios_deploy

      # Step 7: Install Fastlane dependencies
      - name: Install Fastlane
        run: |
          cd ios_deploy
          bundle install

      # Step 8: Cache CocoaPods
      - name: Cache CocoaPods
        uses: actions/cache@v3
        with:
          path: ios/App/Pods
          key: ${{ runner.os }}-pods-${{ hashFiles('ios/App/Podfile.lock') }}
          restore-keys: |
            ${{ runner.os }}-pods-

      # Step 9: Cache Swift Package Manager
      - name: Cache Swift Packages
        uses: actions/cache@v3
        with:
          path: |
            ~/Library/Developer/Xcode/DerivedData/**/SourcePackages
            .build
          key: ${{ runner.os }}-spm-${{ hashFiles('ios/App/App.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved') }}
          restore-keys: |
            ${{ runner.os }}-spm-

      # Step 10: Install CocoaPods if needed
      - name: Install CocoaPods
        run: |
          if [ -f ios/App/Podfile ]; then
            cd ios/App
            pod install
          else
            echo "! No Podfile found — skipping CocoaPods"
          fi

      # Step 11: Configure Git Credentials for Match
      - name: Configure Git Credentials
        run: |
          git config --global credential.helper store
          echo "https://${{ secrets.GIT_HUB_TOKEN }}:x-oauth-basic@github.com" > ~/.git-credentials

      # Step 12: Pre-resolve Swift Package Manager dependencies (with timeout)
      - name: Resolve Swift Packages
        timeout-minutes: 5
        run: |
          cd ios/App
          xcodebuild -resolvePackageDependencies -scheme App -project App.xcodeproj

      # Step 13: Build & upload iOS app using Fastlane
      - name: Build & Upload iOS App
        timeout-minutes: 30
        env:
          BUNDLE_ID: ${{ github.event.inputs.bundle_id }}
          APP_STORE_CONNECT_API_KEY_ID: ${{ secrets.APP_STORE_CONNECT_API_KEY_ID }}
          APP_STORE_CONNECT_API_ISSUER_ID: ${{ secrets.APP_STORE_CONNECT_API_ISSUER_ID }}
          APP_STORE_CONNECT_API_KEY_CONTENT: ${{ secrets.APP_STORE_CONNECT_API_KEY_CONTENT }}
          DEVELOPMENT_TEAM: ${{ secrets.DEVELOPMENT_TEAM }}
          MATCH_GIT_URL: ${{ secrets.MATCH_GIT_URL }}
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
          APPLE_ID: ${{ secrets.APPLE_ID }}
          GIT_TERMINAL_PROMPT: 0
        run: |
          cd ios_deploy
          bundle exec fastlane build_and_upload

      # Step 14: Deployment complete
      - name: Deployment Complete
        run: echo "✅ iOS app build and upload complete!"
```

---

## 📂 File #2: `ios_deploy/fastlane/Fastfile`
### ios_deploy folder (in root of your project)

The heart of the automation. It handles version increments and communication with Apple.

```ruby
default_platform(:ios)

platform :ios do
  desc "Sync certificates only (useful for local setup)"
  lane :setup_certs do
    setup_ci
    match(
      type: "appstore",
      readonly: false,
      git_branch: "main" 
    )
    match(
      type: "development",
      readonly: false,
      git_branch: "main"
    )
  end

  desc "Build, sign and upload to App Store automatically"
  lane :build_and_upload do
    setup_ci

    # 1. Auth with App Store Connect
    raw_key_content = ENV['APP_STORE_CONNECT_API_KEY_CONTENT'] || ""
    fixed_key_content = raw_key_content.gsub('\\n', "\n")
    
    api_key = app_store_connect_api_key(
      key_id: ENV['APP_STORE_CONNECT_API_KEY_ID'],
      issuer_id: ENV['APP_STORE_CONNECT_API_ISSUER_ID'],
      key_content: fixed_key_content,
      is_key_content_base64: false
    )

    # 2. Code Signing
    match(
      api_key: api_key,
      type: "appstore",
      readonly: false,
      git_branch: "main"
    )

    # 3. Robust Versioning Logic
    bundle_id = ENV['BUNDLE_ID'] || "com.company.youApp"
    
    live_build = app_store_build_number(api_key: api_key, app_identifier: bundle_id, live: true)
    testflight_build = app_store_build_number(api_key: api_key, app_identifier: bundle_id, live: false)
    latest_build = [live_build, testflight_build].max
    
    live_version = lane_context[SharedValues::LATEST_VERSION]
    if live_version
      UI.message("Found live version #{live_version}. Incrementing patch...")
      v_parts = live_version.split('.').map(&:to_i)
      v_parts[-1] += 1
      app_version = v_parts.join('.')
    else
      app_version = get_version_number(xcodeproj: "../ios/App/App.xcodeproj")
    end

    new_build_number = (latest_build + 1).to_s
    
    # Apply to Xcode project
    increment_version_number(version_number: app_version, xcodeproj: "../ios/App/App.xcodeproj")
    increment_build_number(build_number: new_build_number, xcodeproj: "../ios/App/App.xcodeproj")
    
    # 4. Build the .ipa
    build_app(
      project: "../ios/App/App.xcodeproj",
      scheme: "App",
      export_method: "app-store",
      clean: true,
      export_team_id: ENV['DEVELOPMENT_TEAM'],
      xcargs: "DEVELOPMENT_TEAM='#{ENV['DEVELOPMENT_TEAM']}' CODE_SIGN_STYLE=Manual PROVISIONING_PROFILE_SPECIFIER='match AppStore #{bundle_id}' CODE_SIGN_IDENTITY='Apple Distribution'"
    )

    # 5. Upload to App Store
    upload_to_app_store(
      api_key: api_key,
      skip_metadata: true,
      skip_screenshots: true,
      skip_app_version_update: false, # Create 1.0.3 if 1.0.2 is "closed"
      precheck_include_in_app_purchases: false # Skip IAP check
    )

    UI.message("✅ iOS build and upload complete!")
  end
end
```

---

## 📂 File #3: `ios_deploy/fastlane/Appfile`
### ios_deploy folder (in root of your project)

Defines the global app details.

```ruby
app_identifier(ENV['BUNDLE_ID'] || "com.company.youApp")
apple_id(ENV['APPLE_ID'])
team_id(ENV['DEVELOPMENT_TEAM'])
```

---

## 📂 File #4: `ios_deploy/Gemfile`
### ios_deploy folder (in root of your project)

Defines the Ruby dependencies for the environment.

```ruby
source "https://rubygems.org"

gem "fastlane", "~> 2.230"
```

---

## 🚀 How to Deploy

1.  Push changes to `main`.
2.  Go to **GitHub Actions(Actions)** -> **iOS Deploy (Nuxt + Capacitor) [name of the workflow]**.
3.  Click **Run workflow**.

---

## 🔐 Configuration Highlights
- **No-Fail Versioning**: The logic automatically transforms `1.0.2 (Build 5)` into `1.0.3 (Build 6)` if the store version is locked.
- **IAP Skip**: The `precheck_include_in_app_purchases: false` ensures the API Key doesn't crash on permission errors.
