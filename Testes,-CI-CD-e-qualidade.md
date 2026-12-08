# Testes, CI/CD e qualidade

## Testes
| Parte | Ferramentas | Testes |
|---|---|---|
| API | pytest com PostgreSQL de teste, Ruff | 794 · **97% de cobertura** |
| App | flutter_test (widget e fluxo), flutter analyze | 285 |
| Site | Vitest, ESLint, TypeScript | 13 |
| Integração | integration_test: o app no emulador com a API real | 2 fluxos |

Os testes exercitam as regras de negócio: cálculo de pace e 1RM, metodologia do Meu Corpo, sugestão de séries, idempotência offline, propostas da IA e a matriz de autorização entre usuários.

## CI/CD — GitHub Actions
Arquivo: [`.github/workflows/ci.yml`](https://github.com/vit7nho/evo-fit/blob/main/.github/workflows/ci.yml) · [execuções](https://github.com/vit7nho/evo-fit/actions/workflows/ci.yml)

A cada push e pull request, em paralelo e numa máquina limpa:
- **Tokens de design** conferidos;
- **API:** Ruff (lint e formatação) e pytest com um PostgreSQL 18 só para os testes, com a cobertura conferida (mínimo de 75%);
- **App:** `dart format`, `flutter analyze` e `flutter test`;
- **Site:** typecheck, ESLint e Vitest.

Na `main`, depois de tudo passar, a **entrega** gera o APK de teste (artefato da execução), a imagem Docker da API e o build de produção do site.

## Análise estática — CodeQL
Arquivo: [`.github/workflows/codeql.yml`](https://github.com/vit7nho/evo-fit/blob/main/.github/workflows/codeql.yml)

O CodeQL do GitHub analisa a API (Python), o site (TypeScript) e os workflows com as consultas de segurança e qualidade, a cada push e toda segunda-feira. Os alertas ficam na aba **Security → Code scanning**. No app, a análise estática é o `flutter analyze`, que roda no CI.

## Na máquina
```powershell
.\scripts\test-all.ps1     # as mesmas verificações do CI
.\scripts\test-e2e.ps1     # app no emulador + API real
```
