name: Gerar FERREIRA TRICK APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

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

      - name: Configurar Android
        uses: android-actions/setup-android@v3

      - name: Configurar Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.11.1'

      - name: Extrair projeto
        run: unzip Ferreira_Trick_Projeto_Com_Compilacao_Nuvem.zip

      - name: Compilar APK
        run: |
          cd FerreiraTrickAndroid
          gradle assembleDebug

      - name: Salvar APK
        uses: actions/upload-artifact@v4
        with:
          name: FERREIRA-TRICK-APK
          path: FerreiraTrickAndroid/app/build/outputs/apk/debug/app-debug.apk
