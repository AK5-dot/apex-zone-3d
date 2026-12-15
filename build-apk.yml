name: Build APEX ZONE 3D Android APK
on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Auto-unzip latest project archive
        run: |
          LATEST_ZIP=$(ls -t *.zip 2>/dev/null | head -n 1 || true)
          if [ -n "$LATEST_ZIP" ]; then
            echo "Unzipping $LATEST_ZIP..."
            unzip -o "$LATEST_ZIP" -d .
          fi
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: '8.4'
      - name: Build Debug APK
        run: |
          ANDROID_DIR=$(find . -maxdepth 3 -type d -name "android" | head -n 1)
          cd "$ANDROID_DIR"
          gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: ApexZone3D-Android-APK
          path: "**/app-debug.apk"
