# Instalação e execução

Pré-requisitos: Git, Python 3.14, Node.js 24, Flutter 3.47 com Android SDK e emulador, e PostgreSQL 18 (local ou Docker).

```powershell
git clone https://github.com/vit7nho/evo-fit.git
cd evo-fit
Copy-Item .env.example .env              # preencha JWT_SECRET; AI_PROVIDER=demo funciona sem chave
.\scripts\dev-api.ps1                    # migrações + API em http://localhost:8000/docs
cd apps/mobile; flutter run              # com o emulador aberto
cd apps/web; npm install; npm run dev    # http://localhost:3000
```

## Conta de demonstração
`python -m app.demo_seed --password "..."` (na pasta `services/api`) cria uma conta com 8 semanas de dados fictícios terminando no dia.

## APK
- **De teste:** cada execução do CI na `main` gera o APK como artefato (Actions → execução → Artifacts). Ele aponta para a API no emulador (`10.0.2.2:8000`).
- **De release assinado:** `scripts/make-keystore.ps1` e `scripts/build-apk.ps1 -ApiUrl ...` na máquina; a chave nunca vai para o GitHub (ADR-067).

Passo a passo completo: [SETUP](https://github.com/vit7nho/evo-fit/blob/main/docs/SETUP.md) e [COMO_INICIAR](https://github.com/vit7nho/evo-fit/blob/main/docs/COMO_INICIAR.md).
