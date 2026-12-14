
name: Build SHAILYA AI VIDEO ENHANCER

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extract project ZIP
        run: |
          ZIP=$(find . -maxdepth 1 -name '*.zip' | head -n 1)
          test -n "$ZIP"
          mkdir source
          unzip -q "$ZIP" -d source

      - name: Fix Gradle files
        run: |
          python3 - <<'PY'
          from pathlib import Path
          root = Path("source")
          for p in root.rglob("*"):
              if p.is_file() and (
                  p.name.endswith(".gradle") or
                  p.name == "gradle.properties"
              ):
                  s = p.read_text()
                  p.write_text(s.replace("\\n", "\n"))
          PY

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      
      - name: Fix Gradle properties
        run: |
          printf '%s\n' \
            'org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8' \
            'android.useAndroidX=true' \
            > source/gradle.properties


      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: SHAILYA-AI-VIDEO-ENHANCER-APK
          path: source/app/build/outputs/apk/debug/app-debug.apk
