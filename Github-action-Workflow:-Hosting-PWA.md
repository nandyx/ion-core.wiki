## Pre- requisits

**1. Configure your Firebase Hosting**

In [Distribute Android apps to testers using the Firebase CLI](https://firebase.google.com/docs/app-distribution/android/distribute-cli#step-2.-distribute-your-app-to-testers) you can find how to get FIREBASE_TOKEN.

**2. Encrypted secrets**

In the [Encrypted secrets](https://docs.github.com/es/actions/reference/encrypted-secrets#creating-encrypted-secrets-for-a-repository) page, you can find how Create encrypted secrets for a repository.

## Pipeline

```
name: hosting pwa

on: 
  push:
    branches: 
      - dev
jobs:
  build:
    name: pwa
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v2

      - name: Setup Node.js
        uses: actions/setup-node@v1
        with:
          node-version: 12.x
      
      - name: Install Ionic
        run: npm install -g @ionic/cli

      - name: Install app dependencies
        run: npm i

      - name: App build
        run: ionic build --prod

      - name: Deploy to firebase
        uses: w9jds/firebase-action@master
        with:
          args: deploy --only hosting
        env:
          FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}

```