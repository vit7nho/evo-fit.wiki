# Assistente de IA

**O servidor calcula, a IA interpreta.**

1. A pessoa pergunta no app. O app manda só a pergunta para a API.
2. A API envia ao modelo a pergunta e a lista de **15 ferramentas** (treinos, atividades, Meu Corpo, metas, nutrição, peso…). O modelo **não acessa o banco**.
3. O modelo pede uma ferramenta; quem executa é o servidor, com o usuário do token, usando os mesmos serviços das telas.
4. O laço (`ai_coach/orchestrator.py`) vai até 6 consultas e 5 chamadas ao modelo; a última vai sem ferramentas.
5. No fim, o servidor confere se os números da resposta vieram das ferramentas, e o app mostra o que foi consultado.

## Nada muda sem confirmação
Para alterar uma ficha ou criar uma meta, a IA cria uma **proposta** (`prepare_change_proposal`). O app mostra o que muda e só aplica quando a pessoa toca em **Confirmar**. Se a ficha mudou depois da sugestão, a proposta não é aplicada.

## Provedores
Configurável no `.env` (`AI_PROVIDER`): Groq e Gemini, em ordem de preferência, com troca automática quando a cota acaba; ou o **modo demonstração**, que responde por regras com os dados reais, sem custo, e avisa isso na tela.

## Avaliação
Um conjunto de perguntas automáticas confere se a IA usa os dados certos, admite quando não há registros e nunca aplica uma alteração sem confirmação.

## Privacidade
Só com o consentimento `ai_processing`, que nomeia as empresas. Nome e e-mail não são enviados; há limites por minuto e por dia.

Mais em [AI_DESIGN](https://github.com/vit7nho/evo-fit/blob/main/docs/AI_DESIGN.md) e [AVALIACAO_IA](https://github.com/vit7nho/evo-fit/blob/main/docs/AVALIACAO_IA.md).
