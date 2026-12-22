# ai-native-deploy-guard: User guide

## Who it is for

Anyone who publishes a site and wants to catch secrets or personal data before it goes online.

## Get it

Download [ai-native-deploy-guard.zip](https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard/releases/latest/download/ai-native-deploy-guard.zip) and unzip it.

## 1. Try the sample

In the unzipped folder, with Python 3.11 or newer. Expected: `PASS`.

```bash
python3 -m guard.scanner samples
```

## 2. Scan your folder

Replace `samples` with your build folder. Each finding shows the rule, file and line; `BLOCKED` ends with exit code 1.

## Good to know

- It finds only what the enabled rules describe.
- A clean result is not a security certification.

## Help

Open an issue in this repository or write to contact@digitalprojects.dev <!-- guard:allow -->.
