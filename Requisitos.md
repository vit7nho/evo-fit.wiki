# Requisitos

## Funcionais
| ID | Requisito | Situação |
|---|---|---|
| RF01 | Cadastrar-se, entrar, renovar a sessão e sair | ✅ |
| RF02 | Onboarding: objetivo, modalidades, experiência, disponibilidade, equipamentos e limitações | ✅ |
| RF03 | Conceder e revogar consentimentos (termos, dados de saúde, uso de IA) | ✅ |
| RF04 | Criar, editar, concluir e excluir metas | ✅ |
| RF05 | Biblioteca de exercícios com busca e filtros, e exercícios próprios | ✅ |
| RF06 | Fichas de treino com ordenação e grupos (bi-set, tri-set, supersérie) | ✅ |
| RF07 | Sessão de treino com séries pré-preenchidas pela última sessão e cronômetro de descanso | ✅ |
| RF08 | Drop set, rest-pause, série até a falha e aquecimento | ✅ |
| RF09 | Histórico, recordes e comparação com a sessão anterior | ✅ |
| RF10 | Continuar a sessão depois de fechar o app ou ficar sem internet | ✅ |
| RF11 | Corrida, caminhada, ciclismo e natação, com pace e velocidade calculados | ✅ |
| RF12 | Planos progressivos de caminhada, 5 km e 10 km | ✅ |
| RF13 | Meu Corpo 2D com o estímulo por grupo muscular | ✅ |
| RF14 | Dashboard, gráficos e comparativos de períodos | ✅ |
| RF15 | Conversar com a IA sobre o próprio histórico e confirmar ou recusar propostas | ✅ |
| RF16 | Refeições, metas nutricionais, peso e medidas | ✅ (sem o catálogo da TACO) |
| RF17 | Exportar os dados e excluir a conta (LGPD) | ✅ |

## Não funcionais
| ID | Requisito |
|---|---|
| RNF01 | Senhas com Argon2id; JWT de 15 min e refresh rotativo com detecção de reutilização; limite de tentativas |
| RNF02 | Nenhum usuário acessa dados de outro, testado em todos os endpoints |
| RNF03 | LGPD: consentimento por finalidade, logs sem dados sensíveis |
| RNF04 | Registrar uma série em até 2 toques |
| RNF05 | Acessibilidade: TalkBack, foco visível, fonte grande, redução de movimento |
| RNF06 | A sessão de treino continua offline e sincroniza sem duplicar |
| RNF07 | Monólito modular, OpenAPI como contrato, decisões em ADRs |
| RNF08 | Testes automatizados e lint no backend, no app e no site, rodando no CI |

Lista completa no [README](https://github.com/vit7nho/evo-fit/blob/main/README.md#5-requisitos) e critérios de aceite de cada fase em [ROADMAP](https://github.com/vit7nho/evo-fit/blob/main/docs/ROADMAP.md).
