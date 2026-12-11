# Housekeeping

**Digital Workspace Governance & Automation**

> Administrar os ambientes de trabalho sem administrar o trabalho propriamente dito.

## Documentação complementar

- [Descoberta de workspaces e registro de atividades](docs/discovery-workspaces-atividades.md): arquitetura de coleta distribuída, cadastro, eventos e reconciliação.
- [Plano de continuidade: Discovery, Registry e Activity Ledger](docs/plano-discovery-registry-activity.md): fases, critérios de aceite e decisões pendentes.

- [Sincronização seletiva e organização das pastas](docs/sincronizacao-e-pastas.md): três modelos, Git externo, venv, ferramentas alternativas, filtros, modos de cópia e migração.
- [Governança e agentes](docs/governanca-e-agentes.md): papéis, precedência de políticas, arquitetura, ciclo de controle e critérios do piloto.

![Arquitetura operacional](docs/diagrams/01-arquitetura.svg)

## 1. Concepção

Housekeeping é uma proposta de sistema de governança e automação operacional de ambientes digitais de trabalho, com apoio de agentes especializados. O objetivo é organizar, manter, proteger e auditar projetos distribuídos entre computadores, repositórios Git, serviços de armazenamento e ambientes de execução.

A metáfora é a administração de um condomínio: cada projeto é uma unidade autônoma, enquanto a administração cuida das condições operacionais, da infraestrutura compartilhada e das regras comuns. Os agentes não assumem a gestão do conteúdo nem das decisões substantivas dos projetos.

**Estado:** concepção inicial, registrada em 27/11/2026. Não há implementação ou arquitetura tecnológica definitiva estabelecida.

## 2. Problema de origem

Projetos de software, IA, pesquisa e documentação técnica frequentemente coexistem com documentos administrativos em pastas sincronizadas por OneDrive e SharePoint, inclusive em contas e organizações distintas.

Ambientes de desenvolvimento geram metadados Git, dependências, ambientes virtuais, caches, bancos locais, arquivos temporários e alterações frequentes. Sincronizar indiscriminadamente esses elementos aumenta a complexidade, o volume de arquivos, o risco de conflitos e a possibilidade de exposição indevida de informações.

Não se trata apenas de copiar arquivos, mas de estabelecer responsabilidades, fontes de referência, regras de movimentação e mecanismos de recuperação.

## 3. Princípios de arquitetura

- Desenvolvimento local, fora de pastas sincronizadas, como padrão para projetos de software.
- Git para versionamento do código e da documentação técnica selecionada; repositório remoto autorizado para colaboração e preservação de commits.
- SharePoint e OneDrive para gestão documental, colaboração e publicação seletiva.
- Ambientes virtuais, dependências e caches reconstruíveis permanecem locais; dependências são declaradas em manifestos e lockfiles quando aplicável.
- Projetos predominantemente documentais podem permanecer em armazenamento sincronizado. Git com diretório de metadados externo é uma alternativa excepcional a avaliar.
- Cada categoria de arquivo deve ter uma fonte de referência definida. Evitar múltiplas cópias editáveis sem regras de autoridade e resolução de conflitos.
- Backup é uma função distinta de sincronização e versionamento; proteger dados não reconstruíveis, inclusive trabalho local não enviado ao remoto.
- Segregar organizações, contas, credenciais, permissões e destinos. Respeitar políticas institucionais e não presumir autorização de transferência entre ambientes.

```mermaid
flowchart TD
    A[Housekeeping: coordenação de agentes] --> B[Cadastro e políticas]
    B --> C[Automação determinística]
    C --> D[Workspaces locais]
    C --> E[Git e repositórios remotos]
    C --> F[OneDrive e SharePoint]
    C --> G[Backup autorizado]
    D --> H[Auditoria e logs]
    E --> H
    F --> H
    G --> H
```

## 4. Capacidades previstas

| Capacidade | Finalidade |
|---|---|
| Discovery | Inventariar projetos, tecnologias, repositórios e pastas sincronizadas |
| Registry | Registrar localização, tipo, organização, fonte de referência e políticas de cada workspace |
| Provisioning | Preparar ambientes, estruturas de pastas, Git e dependências |
| Maintenance | Identificar arquivos temporários, caches e inconsistências, propondo ações de manutenção |
| Policy Management | Administrar regras de inclusão, exclusão, publicação, backup e segregação |
| Selective Synchronization | Copiar ou sincronizar somente os arquivos autorizados |
| Publication | Disponibilizar snapshots ou produtos aprovados nos destinos autorizados |
| Backup & Recovery | Proteger e recuperar arquivos não reconstruíveis |
| Audit | Inspecionar saúde dos repositórios, pendências, operações e conformidade |

## 5. Grupo de agentes (proposta)

A divisão representa responsabilidades lógicas, não uma decisão de implementar agentes independentes desde o início.

| Papel | Responsabilidade |
|---|---|
| Manager (síndico) | Orquestrar atividades, políticas e aprovações |
| Registrar | Inventário e cadastro de workspaces |
| Provisioner | Criação e configuração de ambientes |
| Caretaker | Zeladoria, organização e manutenção |
| Policy Steward | Propor e validar regras de movimentação e exclusão |
| Synchronizer | Planejar publicação e sincronização seletiva |
| Git Steward | Inspecionar repositórios e identificar trabalho pendente |
| Guardian | Verificar segregação, credenciais e destinos permitidos |
| Archivist | Backup e recuperação |
| Auditor | Verificar conformidade, evidências e resultados |

O agente interpreta, inspeciona, propõe e supervisiona. A execução deve ser feita por ferramentas determinísticas, sob políticas explícitas e verificáveis.

![Administração do condomínio](docs/diagrams/02-condominio-agentes.svg)

## 6. Políticas e automação

As regras devem combinar quatro níveis: global, organizacional, tecnológico e específico do projeto. Restrições de segurança e confidencialidade não podem ser relaxadas por regras de níveis inferiores sem autorização explícita.

Separar:

- `.gitignore`: exclusões do versionamento de arquivos não rastreados.
- `.gitattributes`: tratamento de arquivos versionados, inclusive exportação seletiva.
- Regras de publicação: arquivos autorizados a sair do workspace para determinado destino.
- Regras de backup: dados que precisam ser protegidos e destinos permitidos.
- Cadastro do workspace: referência declarativa das políticas aplicáveis.

Preferir listas explícitas de inclusão para publicação, exclusões de segurança, simulação prévia, verificação de alterações e registros de execução. Nenhum filtro isolado garante ausência de credenciais ou informações confidenciais.

![Governança em quatro níveis](docs/diagrams/03-politicas.svg)

### Fluxo operacional proposto

1. Inventariar e classificar.
2. Propor regras ou alterações.
3. Validar origem, destino, permissões e políticas.
4. Simular a operação e apresentar o plano de mudanças.
5. Obter aprovação quando exigida.
6. Executar deterministicamente.
7. Verificar o resultado e registrar evidências.

Por padrão, não excluir arquivos no destino, não sobrescrever alterações conflitantes, não mover projetos, não executar limpezas destrutivas e não transferir dados entre organizações sem autorização. Sincronização bidirecional ou espelhamento exigem política específica, análise de conflitos e recuperação testada.

![Ciclo operacional](docs/diagrams/06-ciclo-operacional.svg)

## 7. Workspace Registry

Cadastro central declarativo, independente da ferramenta de sincronização. Exemplo fictício e não executável:

```yaml
id: example-project
organization: example-org
type: software
workspace:
  path: C:/Dev/Example/example-project
git:
  enabled: true
  remote: authorized-remote
publication:
  enabled: true
  destination: authorized-document-library
  direction: outbound
  source: approved-commit
  include:
    - docs/**
    - README.md
  allow_delete: false
  require_approval: true
backup:
  profile: authorized-backup
  exclude_rebuildable: true
governance:
  policies:
    - global
    - organization-example
    - python
```

O inventário real, caminhos privados, credenciais, logs sensíveis e configurações autenticadas devem ficar fora deste repositório público.

## 8. Alternativas tecnológicas a avaliar

| Ferramenta | Possível papel |
|---|---|
| [Rclone](https://rclone.org/) | Cópia seletiva via CLI, filtros declarativos, simulação e integração com nuvem |
| [FreeFileSync](https://freefilesync.org/) | Sincronização visual e execução em lote |
| [Robocopy](https://learn.microsoft.com/windows-server/administration/windows-commands/robocopy) | Cópia entre diretórios no Windows |
| [Git](https://git-scm.com/) | Versionamento e exportação de commits com git archive |
| [Restic](https://restic.net/) | Backup versionado e recuperação |
| Python / PowerShell | Validação, orquestração e integração |

Rclone é um candidato prioritário, não uma escolha definitiva. Pode operar entre diretórios locais ou diretamente com serviços de nuvem, sujeitos à autenticação e às políticas de acesso. Uma cópia direta e o cliente de sincronização do OneDrive não devem atuar sobre o mesmo destino sem coordenação.

### Alternativas de organização física

![Estruturas de pastas](docs/diagrams/05-estruturas-de-pastas.svg)

O modelo preferencial para software é um workspace local, Git local e remoto autorizado, com publicação seletiva para uma biblioteca própria. A alternativa com Git externo à árvore de trabalho sincronizada fica reservada a casos documentais; projetos colaborativos podem manter SharePoint como fonte principal e scripts auxiliares separados.

![Publicação seletiva](docs/diagrams/04-publicacao.svg)

Consultar o [guia de sincronização e pastas](docs/sincronizacao-e-pastas.md) para a discussão completa e exemplos de configuração. Os comandos são ilustrativos, não rotinas autorizadas para execução.

## 9. Escopo e fronteiras

Housekeeping é uma iniciativa de WorkspaceOps: administra o ecossistema operacional em que os projetos existem.

Não é um sistema de gestão de projetos, gestão do conhecimento, memória de agentes ou infraestrutura computacional completa. Pode complementar essas iniciativas sem assumir suas responsabilidades.

## 10. Plano inicial

- [ ] Inventariar os workspaces existentes em modo somente leitura.
- [ ] Classificar projetos de software, conhecimento/documentação versionada e colaboração documental.
- [ ] Definir fontes de referência, fronteiras organizacionais e arquitetura de armazenamento.
- [ ] Elaborar políticas globais e modelos de políticas específicas.
- [ ] Definir o esquema do Workspace Registry.
- [ ] Selecionar um projeto piloto não crítico.
- [ ] Validar migração, reconstrução do ambiente e recuperação antes de remover a origem.
- [ ] Comparar ferramentas de publicação seletiva e backup.
- [ ] Implementar validação, dry-run, aprovação e logs.
- [ ] Automatizar auditorias e avaliar a divisão de responsabilidades entre agentes.

## 11. Decisões em aberto

- Estrutura física definitiva dos workspaces.
- Ferramenta de sincronização e integração com serviços de nuvem.
- Formato, localização e controle de acesso do cadastro operacional.
- Estratégias por tipo de projeto e por organização.
- Política de backup, retenção e recuperação.
- Granularidade dos agentes, skills e scripts.
- Cadência de auditorias e nível de autonomia permitido.

A primeira etapa deve produzir diagnóstico e propostas, não alterações automáticas nos ambientes existentes.
