name: Gerar FERREIRA TRICK APK

on:
workflow_dispatch:
push:
branches:
- main

permissions:
contents: read

jobs:
build:
runs-on: ubuntu-latest

steps:
  - name: Baixar projeto
    uses: actions/checkout@v5

  - name: Configurar Java
    uses: actions/setup-java@v5
    with:
      distribution: temurin
      java-version: '17'

  - name: Configurar Android SDK
    uses: android-actions/setup-android@v4

  - name: Configurar Gradle
    uses: gradle/actions/setup-gradle@v4
    with:
      gradle-version: '8.11.1'

  - name: Extrair projeto
    run: |
      unzip -o Ferreira_Trick_Projeto_Com_Compilacao_Nuvem.zip -d extracted
      PROJECT_DIR=$(find extracted -name settings.gradle -printf '%h\n' | head -n 1)
      if [ -z "$PROJECT_DIR" ]; then
        echo "Projeto Android não encontrado no ZIP"
        exit 1
      fi
      echo "PROJECT_DIR=$PROJECT_DIR" >> "$GITHUB_ENV"

  - name: Compilar aplicativo
    run: gradle -p "$PROJECT_DIR" assembleDebug

  - name: Salvar APK
    uses: actions/upload-artifact@v4
    with:
      name: FERREIRA-TRICK-APK
      path: ${{ env.PROJECT_DIR }}/app/build/outputs/apk/debug/app-debug.apk
      if-no-files-found: error
