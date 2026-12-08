# Decisões técnicas

As decisões são registradas como **ADRs** (NYGARD, 2011): contexto, decisão e consequências. São **71**, em [DECISIONS](https://github.com/vit7nho/evo-fit/blob/main/docs/DECISIONS.md). Algumas das principais:

| Tema | Decisão | ADR |
|---|---|---|
| Autenticação | JWT curto + refresh rotativo; Argon2id | ADR-005 |
| Offline | `client_id` idempotente nas séries | ADR-037 |
| Autorização | Matriz de testes ligada ao OpenAPI | ADR-038 |
| Registro do treino | Tabela de séries com um toque por série | ADR-032, ADR-034 |
| Técnicas avançadas | Drop set e rest-pause como segmentos da série | ADR-033 |
| IA | Ferramentas tipadas e propostas com confirmação | ADR-050, ADR-053 |
| Provedores de IA | Groq, Gemini e modo demonstração | ADR-056 a ADR-058 |
| LGPD | Exportação e exclusão da conta | ADR-063 |
| APK | Release assinado com chave local | ADR-067 |
| CI/CD | GitHub Actions e CodeQL | ADR-070 |
| Observabilidade | Métricas do Prometheus e painel no Grafana | ADR-071 |
