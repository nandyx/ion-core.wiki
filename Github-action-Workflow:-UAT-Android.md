## Pre- requisits

**1. Configure your Firebase App distribution**

In [Distribute Android apps to testers using the Firebase CLI](https://firebase.google.com/docs/app-distribution/android/distribute-cli#step-2.-distribute-your-app-to-testers) you can find how to get FIREBASE_APP_ID and FIREBASE_TOKEN.

**2. Encrypted secrets**

In the [Encrypted secrets](https://docs.github.com/es/actions/reference/encrypted-secrets#creating-encrypted-secrets-for-a-repository) page, you can find how Create encrypted secrets for a repository.

## Pipeline

```
name: UAT android

on: 
  push:
    branches: 
      - dev
jobs:
  build:
    name: Build APK
    runs-on: macos-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v2

      - name: Setup java
        uses: actions/setup-java@v1
        with:
          java-version: 1.8

      - name: Setup Node.js
        uses: actions/setup-node@v1
        with:
          node-version: 12.x

      - name: Install Ionic
        run: npm install -g @ionic/cli

      - name: Install Firebase
        run: npm i -g firebase-tools

      - name: Install app dependencies
        run: npm i
        
      - name: Update code (staging)
        run: npm run sync
 
      - name: build android
        run: cd android && ./gradlew assembleDebug  
          
      - name: Upload artifact to App Distribution
        run: firebase appdistribution:distribute android/app/build/outputs/apk/debug/app-debug.apk --app ${{secrets.FIREBASE_APP_ID}}  --token ${{secrets.FIREBASE_TOKEN}} --groups testers --release-notes "${{github.event.head_commit.message}}"

```