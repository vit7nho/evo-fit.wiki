# Navegação e fluxos

## Estrutura de navegação
O **Início** é o centro do app. O painel do Início é montado pela API conforme o objetivo da pessoa (a semana, o foco, as metas e o último registro), e os cartões abrem cada área. O **Perfil** abre pelo ícone no topo, e cada tela volta ao Início pela seta.

```
Login / Cadastro → Onboarding (5 passos) → Início
Início
├── Treino em andamento (retoma a sessão)
├── Fichas → Editor da ficha → Biblioteca de exercícios
├── Exercícios → Detalhe → Histórico e recordes
├── Histórico → Detalhe do treino (comparação com a vez anterior)
├── Atividades → Registrar atividade
├── Planos (caminhada, 5 km, 10 km) → Próxima sessão
├── Evolução → Comparativos
├── Meu Corpo (2D frente/costas e 3D) → Folha do músculo → Perguntar à IA
├── Metas
├── Nutrição → Registrar refeição · Metas do dia
├── Peso e medidas
├── Assistente de IA → Conversa → Proposta (Confirmar / Recusar)
└── Perfil → Seus dados (Exportar · Excluir conta)
```

## Fluxos completos
1. **Treino de musculação:** escolher a ficha, registrar cada série com um toque (com drop set), fechar e reabrir o app no meio do treino, finalizar e ver o histórico com os recordes.
2. **Corrida com plano:** iniciar o plano de 10 km, registrar a sessão com o pace calculado e ver a evolução por semana.
3. **Assistente de IA:** perguntar sobre o próprio histórico, ver o que foi consultado, receber uma proposta (nova meta ou ajuste na ficha) e confirmar.
4. **Meu Corpo:** ver o estímulo por músculo no período, tocar num músculo e perguntar à IA sobre ele.
5. **Nutrição e peso:** registrar refeições contra as metas do dia e acompanhar a tendência do peso.
6. **Direitos do titular:** exportar todos os dados e excluir a conta.

O [vídeo de demonstração](https://youtu.be/31mYNeIIk-k) mostra os fluxos 1 a 4. Os passos de cada tela, os estados (carregando, vazio, erro) e a identidade visual estão em [UX_FLOWS](https://github.com/vit7nho/evo-fit/blob/main/docs/UX_FLOWS.md).
