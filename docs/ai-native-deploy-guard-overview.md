# ai-native-deploy-guard

## English

Practical, didactic summary with direct analogies and the essential commands to run it.

**ai-native-deploy-guard**

Blocks publishing when there is an error or failure.

Quick analogy: The roller-coaster safety inspector.

Repository: https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard

### What it does / Purpose

An automated pre-deployment gate. Before any code or site goes live (production), it acts as a built-in safety lock for automated workflows: it looks for leaked secrets, personal data (such as e-mail addresses and CPF numbers) and weak web-security settings (such as a missing Content Security Policy), and fails the build automatically if anything breaks the rules.

### Simple analogy

It is the roller-coaster safety inspector. Before the car leaves the station, he checks every child's restraint to be sure it is secure. If someone's restraint will not close, the "Start" button stays locked and the car does not move until everything is 100% safe.

### How to run / Where and commands

- **Where:** In your local terminal before pushing code, or built into GitHub Actions (CI/CD pipeline). Python 3.11+, no dependencies.
- **Commands:**

```bash
git clone https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard
cd ai-native-deploy-guard
python3 -m unittest discover -s tests -t .   # run the project tests
python3 -m guard.scanner samples             # scan the sample build (expected: PASS)
python3 -m guard.scanner path/to/build       # scan your own build
```
