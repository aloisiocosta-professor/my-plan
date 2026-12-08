# My Plan

Protótipo da camada de armazenamento de tarefas com SQLite e TypeScript, em desenvolvimento na branch `develop`. Não há interface pública nem serviço para implantar nesta etapa.

## Verificar uma cópia limpa

Clone o projeto, entre em `develop` e use Node.js 24.21.0, registrado em [.node-version](.node-version). Na raiz, execute:

```sh
npm ci
npm run typecheck
npm test
```

A suíte deve confirmar inicialização do banco, rejeição de títulos vazios e reabertura/migração. Para entender o contrato, consulte o [módulo de armazenamento](src/banco.mts), os [testes](src/banco.test.mts) e o [workflow](.github/workflows/ci.yml). Trate cada teste com banco temporário; não use arquivos com rotinas ou tarefas pessoais.

O CI verifica o módulo; o resultado não comprova uma API ou interface pronta. Na revisão, informe a versão do Node, a entrada de teste e a saída observada.
