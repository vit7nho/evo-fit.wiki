# Observabilidade

A API publica métricas no formato do **Prometheus**, e o **Grafana** mostra um painel pronto, atualizado a cada 5 segundos. São as ferramentas que o Portfolio Playbook marca como preferidas. Decisão completa na ADR-071.

![Painel do EvoFit no Grafana](https://raw.githubusercontent.com/vit7nho/evo-fit/main/docs/img/observabilidade-grafana.png)

## O que é medido
| Área | Métricas |
|---|---|
| Saúde da API | se está no ar, requisições por minuto, tempo de resposta (p95), % de erros 5xx, requisições em andamento |
| Tráfego | requisições por rota e por status HTTP, tempo de resposta por rota |
| Segurança | logins recusados na última hora (muitos em pouco tempo indicam tentativa de invasão) |
| Assistente de IA | respostas ok e com erro, tempo médio da resposta, consultas por ferramenta, tokens gastos, números que o guardrail não conseguiu conferir |

Os **logs** continuam em JSON, com o `request_id` de cada requisição (devolvido no cabeçalho `X-Request-ID`) e sem dados sensíveis, para seguir uma requisição específica.

## Privacidade
As métricas são agregadas. A rota entra pelo modelo (`/api/v1/goals/{goal_id}`), nunca pelo caminho com o id; caminhos inexistentes têm um rótulo só, e um nome de ferramenta inventado pelo modelo vira `desconhecida`. Nenhum id, e-mail, senha ou texto de mensagem chega ao `/metrics`, e há testes que conferem isso. Fora da máquina local, `METRICS_TOKEN` faz a rota exigir um token.

## Como rodar
Com a API no ar (`scripts/dev-api.ps1`):

```powershell
.\scripts\observability.ps1 -Install   # uma vez: baixa dos sites oficiais e confere o SHA-256
.\scripts\observability.ps1            # inicia o Prometheus e o Grafana
.\scripts\observability.ps1 -Stop      # encerra
```

| Endereço | O que é |
|---|---|
| http://localhost:8000/metrics | métricas cruas da API |
| http://127.0.0.1:9090/targets | Prometheus: a API aparece como `up` |
| http://127.0.0.1:3001 | Grafana: painel **EvoFit — API e assistente de IA**, sem login |

Configuração versionada: [`infra/observability`](https://github.com/vit7nho/evo-fit/blob/main/infra/observability) · código das métricas: [`app/core/metrics.py`](https://github.com/vit7nho/evo-fit/blob/main/services/api/app/core/metrics.py) · testes: [`tests/test_metrics.py`](https://github.com/vit7nho/evo-fit/blob/main/services/api/tests/test_metrics.py).
