# Arquitetura

Um **monólito modular** em FastAPI atende o app e o site. Cada módulo da API separa `router` (rotas), `service` (regras e consultas), `models` (tabelas) e `schemas` (validação). Toda consulta é filtrada pelo usuário do token, nunca por um id enviado pelo cliente. O app e o site nunca falam direto com o provedor de IA: as chaves ficam só no backend.

![Arquitetura do EvoFit](https://raw.githubusercontent.com/vit7nho/evo-fit/main/docs/img/arquitetura.png)

## Partes
| Parte | Tecnologia | Papel |
|---|---|---|
| App (`apps/mobile`) | Flutter 3.47, Riverpod, go_router, dio, flutter_secure_storage | Interface; organizado por funcionalidade, em camadas `data`, `domain`, `application` e `presentation` |
| API (`services/api`) | Python 3.14, FastAPI, Pydantic 2, SQLAlchemy 2, Alembic | Todas as regras: cálculos, segurança, IA |
| Banco | PostgreSQL 18 | Dados, com migrações versionadas |
| Site (`apps/web`) | Next.js 16, React 19, TypeScript | Página pública e política de privacidade |
| IA | Camada própria com ferramentas tipadas; Groq, Gemini ou modo demonstração | Responde com os dados reais |

A API tem **14 módulos** em `services/api/app/modules/` (autenticação, treino, sessões, atividades, planos, análise, IA, nutrição…).

## Por que as regras ficam no servidor
Um lugar só para cada cálculo, testável com o banco de verdade, e o celular não é uma fonte confiável. O app mostra; a API decide.

## Funcionamento offline
A sessão de treino guarda um rascunho com a fila de séries pendentes. Cada série leva um `client_id` gerado no celular; se o app reenviar, a API devolve a série que já existe em vez de duplicar (ADR-037).

Mais: [ARCHITECTURE](https://github.com/vit7nho/evo-fit/blob/main/docs/ARCHITECTURE.md) · [DATA_MODEL](https://github.com/vit7nho/evo-fit/blob/main/docs/DATA_MODEL.md) · [API](https://github.com/vit7nho/evo-fit/blob/main/docs/API.md)
