# Teste de Tarefas CAP

Repositório Salesforce DX para organizar, versionar e entregar as tarefas do projeto Teste de Tarefas CAP. O código-fonte de metadados Salesforce fica em `force-app/main/default` e é integrado por meio de branches e Pull Requests.

## Estrutura

- `.github/workflows/` - automações de CI/CD do GitHub.
- `config/` - definições de configuração, incluindo scratch orgs.
- `data/` - dados usados em desenvolvimento e testes.
- `docs/` - documentação do projeto.
- `force-app/main/default/` - metadados Salesforce, organizados por tipo (classes, objetos, layouts, flows, LWC, triggers e outros).
- `manifest/` - manifests de deploy e alterações destrutivas.
- `scripts/apex/` e `scripts/soql/` - scripts Apex e consultas SOQL.

## Estratégia de branches e ambientes

- `homologacao` - conectada à Org de Homologação/QA. Recebe código somente por Pull Request originado de `dev`.
- `dev` - conectada à Org de Desenvolvimento e usada para integrar as features concluídas.
- `feature/*` - branches criadas a partir de `dev`, uma para cada tarefa. Exemplo: `feature/A345-configuracao-objeto-pedido`.

Crie uma feature a partir de `dev` e, após a revisão, abra um Pull Request para integrar o trabalho de volta em `dev`. A promoção para `homologacao` deve ocorrer por Pull Request de `dev`.

## Salesforce CLI e ambientes

Faça login interativo na org desejada e configure o alias como org padrão:

```powershell
sf org login web --alias org-dev
sf config set target-org org-dev
```

Para autenticar a org de Homologação/QA e alternar o alvo:

```powershell
sf org login web --alias org-homolog
sf config set target-org org-homolog
```

Confira o alvo atual com `sf config get target-org` e as orgs autenticadas com `sf org list`.
