# Segurança e LGPD

| Tema | Como foi feito |
|---|---|
| Senhas | Hash Argon2id (RFC 9106), nunca em texto |
| Sessão | Access token JWT de 15 min; refresh de 30 dias, opaco, rotativo, guardado só como SHA-256, com detecção de reutilização |
| No celular | Refresh token no Android Keystore (`flutter_secure_storage`); access token só em memória; backup do Android desligado |
| Autorização | O id do usuário vem só do token (`get_current_user`). Uma matriz de testes ligada ao OpenAPI tenta acessar dados de outra pessoa em todas as rotas e espera 404; rota nova sem classificação quebra a suíte (ADR-038) |
| Login | Limite de tentativas erradas |
| Segredos | Só em variáveis de ambiente; `.env` e a chave do APK fora do Git; o CI não usa segredo nenhum |
| Logs | JSON com id da requisição e remoção de campos sensíveis |
| Métricas | Só contagens e tempos agregados, pelo modelo da rota; nenhum id, e-mail ou conteúdo (ver [[Observabilidade]]) |
| Dados de saúde | Só com o consentimento `health_data`; revogar apaga limitações e metas de peso |
| Direitos do titular | Exportação completa em JSON e exclusão física da conta, com a senha |
| Transparência | Termos e política de privacidade no cadastro e no site (`/privacidade`) |

Referências: LGPD (Lei 13.709/2018), OWASP API Security Top 10 (2023), RFC 7519 (JWT).

Mais em [SECURITY_PRIVACY](https://github.com/vit7nho/evo-fit/blob/main/docs/SECURITY_PRIVACY.md).
