name: Build APK for M_DAI App

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    name: Build APK with Buildozer
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'

    - name: Install dependencies
      run: |
        sudo apt update
        sudo apt install -y python3-pip python3-setuptools git zip unzip openjdk-17-jdk build-essential libssl-dev libffi-dev python3-dev
        pip install --upgrade pip
        pip install cython
        pip install buildozer

    - name: Build APK
      run: |
        buildozer init
        sed -i 's/^package.name = .*$/package.name = m_dai_app/' buildozer.spec
        sed -i 's/^package.domain = .*$/package.domain = org.hacker/' buildozer.spec
        sed -i 's/^title = .*$/title = M_DAI_App/' buildozer.spec
        sed -i 's/^version = .*$/version = 1.0/' buildozer.spec
        sed -i 's/^requirements = .*$/requirements = python3,kivy,gtts,Pillow,requests,openai/' buildozer.spec
        sed -i 's/^android.minapi = .*$/android.minapi = 27/' buildozer.spec

        buildozer -v android debug
      working-directory: ./  # ضع هنا مجلد المشروع إذا لم يكن الجذر

    - name: Upload APK
      uses: actions/upload-artifact@v3
      with:
        name: apk
        path: bin/*.apk
