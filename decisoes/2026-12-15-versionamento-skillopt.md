# Versionamento do SkillOpt-Sleep para Claude Code e Codex

No Claude Code, `settings.json` habilita o plugin e aponta a loja.
Quem identifica a versão distribuída é `plugins/claude-code/.claude-plugin/plugin.json`.
A loja do fork usa esse manifesto. Manter a versão `0.1.0` após o guia fez
`claude plugin update` responder que já estava atualizado enquanto o cache
ainda continha o commit anterior. A versão `0.1.1` distribui o guia já mesclado.

O [padrão de PR](../AGENTS.md) vale para mudanças nos arquivos que o plugin
entrega. Para atualizar uma instalação existente, atualize a loja
`fork-microsoft-skillopt` pelo gerenciador de plugins e rode
`claude plugin update skillopt-sleep@fork-microsoft-skillopt --scope user`.
Em uma sessão nova, confira a versão e invoque `/skillopt-sleep:guide`.
A [documentação do Claude Code](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version)
explica a precedência do manifesto e a troca do cache.

No Codex, a integração é uma skill de usuário. A revisão publicada do Git
identifica a versão da skill e dos scripts que ela usa. O instalador da
integração pode atualizar a cópia local a partir da revisão conferida, e
a skill orienta consultar o Git antes de usar o executor.

Para desfazer um problema em uma versão já distribuída, restaure os arquivos
da última versão boa e publique a correção com um número de versão novo.
No Codex, confira a skill e o executor na revisão que contém a correção.

## Melhorias nos dois sentidos

Uma melhoria pode começar no Codex ou no Claude Code. Antes da mescla,
confira o efeito no outro cliente e leve as mudanças aplicáveis ao mesmo PR.
Depois da mescla, o sincronizador usa a revisão publicada como fonte. Para
voltar atrás no fluxo de autoria, reverta este PR.
