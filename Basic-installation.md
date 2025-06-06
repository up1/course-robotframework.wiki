# Basic installation

## 1. Initial environment
```
$python3.12 -m venv ./demo/venv
$source ./demo/venv/bin/activate
$export PATH=.:$(pwd)/demo/venv/bin:$PATH

$pip list
```

## 2. Install libraries
```
# Robot FRamework
$pip install robotframework
$robot

# Selenium library
$pip install robotframework-seleniumlibrary

# Browser library
$pip install -U robotframework-browser
$rfbrowser init
```