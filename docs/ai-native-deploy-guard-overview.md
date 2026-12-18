# ai-native-deploy-guard

## English

Practical, didactic summary with direct analogies and the essential commands to run it.

**ai-native-deploy-guard**

Blocks publishing when there is an error or failure.

Quick analogy: The roller-coaster safety inspector.

Repository: https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard

### What it does / Purpose

An automated pre-deployment gate. Before any code or site goes live (production), it acts as a built-in safety lock for AI-assisted workflows: it looks for leaked secrets, personal data (such as e-mail addresses and CPF numbers) and weak web-security settings (such as a missing Content Security Policy), and fails the build automatically if anything breaks the rules.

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

---

## Français

Résumé pratique et didactique, avec des analogies directes et les commandes essentielles pour le lancer.

**ai-native-deploy-guard**

Empêche la publication en cas d'erreur ou d'échec.

Analogie rapide : L'inspecteur de sécurité des montagnes russes.

Dépôt: https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard

### Ce que ça fait / Objectif

Un garde-fou automatisé avant publication (déploiement). Avant que du code ou un site ne passe en production, il joue le rôle de verrou de sécurité intégré aux flux assistés par IA : il cherche les secrets divulgués, les données personnelles (comme les adresses e-mail et les numéros CPF) et les réglages de sécurité web faibles (comme l'absence de Content Security Policy), et fait échouer la construction automatiquement si une règle n'est pas respectée.

### Analogie simple

C'est l'inspecteur de sécurité des montagnes russes. Avant que la rame ne quitte la gare, il vérifie le harnais de chaque enfant pour s'assurer qu'il est bien fermé. Si le harnais de quelqu'un ne se verrouille pas, le bouton « Démarrer » reste bloqué et la rame ne bouge pas tant que tout n'est pas sûr à 100 %.

### Comment l'exécuter / Où et commandes

- **Où :** Dans votre terminal local avant de pousser du code, ou intégré à GitHub Actions (pipeline CI/CD). Python 3.11+, sans dépendances.
- **Commandes :**

```bash
git clone https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard
cd ai-native-deploy-guard
python3 -m unittest discover -s tests -t .   # lancer les tests du projet
python3 -m guard.scanner samples             # analyser le build d'exemple (attendu : PASS)
python3 -m guard.scanner path/to/build       # analyser votre propre build
```

---

## Português (Brasil)

Resumo prático e didático, com analogias diretas e os comandos essenciais para colocar para rodar.

**ai-native-deploy-guard**

Impede publicação com erro ou falha.

Analogia didática rápida: Inspetor da segurança da montanha-russa.

Repositório: https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard

### O que faz / Propósito

Um guardião automatizado de publicação (deploy). Antes de qualquer código ou site ir para o ar (produção), atua como uma trava de segurança nativa para fluxos com IA: verifica se há chaves vazadas, dados pessoais (como e-mails e CPF) e configurações fracas de segurança web (como a falta de Content Security Policy), e barra o deploy automaticamente se algo estiver fora das regras.

### Analogia simples

É o inspetor de segurança da montanha-russa. Antes do carrinho sair da estação, ele puxa a trava de cada criança para ter certeza de que o cinto está firme. Se a trava de alguém não fechar, o botão de "Iniciar" fica bloqueado e o carrinho não sai do lugar até tudo estar 100% seguro.

### Como rodar / Onde e comandos

- **Onde:** No terminal local antes de subir código, ou integrado automaticamente no GitHub Actions (pipeline de CI/CD). Python 3.11+, sem dependências.
- **Comandos:**

```bash
git clone https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard
cd ai-native-deploy-guard
python3 -m unittest discover -s tests -t .   # roda os testes do projeto
python3 -m guard.scanner samples             # verifica o build de exemplo (esperado: PASS)
python3 -m guard.scanner path/to/build       # verifica o seu próprio build
```

---

## Lëtzebuergesch

Praktesch an didaktesch Zesummefaassung, mat direkten Analogien an de wichtegste Befehler fir et ze starten.

**ai-native-deploy-guard**

Verhënnert d'Publikatioun bei Feeler oder Ausfall.

Séier didaktesch Analogie: Den Sécherheetsinspekter vun der Achterbunn.

Repository: https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard

### Wat et mécht / Zweck

Eng automatiséiert Barrière virun der Publikatioun (Deploy). Ier Code oder e Site an d'Produktioun geet, déngt si als agebaut Sécherheetsspär fir Workflowen mat KI: si sicht no duerchgesickerte Geheimnisser, perséinlechen Donnéeën (wéi E-Mail-Adressen a CPF-Nummeren) a schwaachen Web-Sécherheetsastellungen (wéi enger feelender Content Security Policy) a léisst de Build automatesch feelschloen, wann eppes géint d'Reegele verstéisst.

### Einfach Analogie

Et ass de Sécherheetsinspekter vun der Achterbunn. Ier de Won aus der Statioun fiert, zitt hien de Büchel vun all Kand un, fir sécher ze sinn, datt de Gurt fest ass. Wann de Büchel vun engem net zougeet, bleift den „Start“-Knäppche gespaart an de Won réckelt sech net, bis alles 100 % sécher ass.

### Wéi et leeft / Wou a Befehler

- **Wou:** Am lokalen Terminal ier Dir Code eropluet, oder am GitHub Actions (CI/CD-Pipeline) integréiert. Python 3.11+, keng Ofhängegkeeten.
- **Befehler:**

```bash
git clone https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard
cd ai-native-deploy-guard
python3 -m unittest discover -s tests -t .   # d'Projet-Tester lafe loossen
python3 -m guard.scanner samples             # de Beispill-Build scannen (erwaart: PASS)
python3 -m guard.scanner path/to/build       # Äre eegene Build scannen
```
