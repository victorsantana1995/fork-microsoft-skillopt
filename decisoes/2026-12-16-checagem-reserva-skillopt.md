# Checagem da reserva do SkillOpt antes da otimização

Ordem do Victor em 16/12. Com a proteção contra regressão por tarefa ativa, a consolidação passa a exigir treino e validação preenchidos e disjuntos. O motor usa a separação existente por tarefa e conteúdo. Sem reserva independente, ele registra a indisponibilidade antes do replay, preserva os documentos vigentes e arquiva a tarefa para execuções futuras. Grupos por habilidade seguem o mesmo critério.

## Prova em isolamento

Duas noites reais, de 15 e 16/12, tinham uma tarefa cada. As duas pararam antes do replay. A noite de controle de 11/12, com seis tarefas de treino e cinco de reserva, chegou ao início do replay. A mesma tarefa com outro ID também foi bloqueada. Os testes usaram a fronteira do replay para impedir chamadas a modelos. A coleta que precede a separação das tarefas continua com o teto vigente.

Para voltar, restaure a revisão anterior do motor. Preserve a configuração, a reserva, o estado e as propostas. A mudança não exige reinstalar o plugin ou atualizar a origem Microsoft.
