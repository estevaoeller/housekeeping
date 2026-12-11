# Descoberta de workspaces e registro de atividades

**Data:** 11/12/2026  
**Estado:** proposta arquitetural; piloto de organização física iniciado.

## 1. Problema

O trabalho intelectual não se limita a uma pasta. Um projeto pode envolver documentos em SharePoint, código no GitHub, arquivos em um notebook, execução em um servidor e sessões em Claude Code, Codex ou outros agentes. Essas manifestações não são necessariamente projetos distintos. Sem mecanismos de descoberta e reconciliação, perde-se a visão de onde se trabalha, o que foi produzido e quais ambientes exigem manutenção.

O Housekeeping deve administrar as condições de trabalho sem assumir a gestão substantiva do projeto. Seu primeiro módulo funcional poderá descobrir e registrar ambientes e evidências de atividade, fornecendo uma base confiável para manutenção, proteção e revisão.

## 2. Distinções fundamentais

| Componente | Responsabilidade |
|---|---|
| Discovery | Descobrir candidatos a workspaces e eventos nas fontes autorizadas. |
| Workspace Registry | Cadastrar identidades de projetos, suas localizações, fontes de referência e políticas. |
| Activity Ledger | Registrar evidências temporais com proveniência e escopo. |
| Reconciliation | Relacionar eventos e workspaces a projetos, identificar duplicidades e encaminhar ambiguidades à revisão humana. |

Projeto é uma unidade de trabalho. Workspace é um ambiente físico ou lógico no qual esse trabalho ocorre. Sessão é uma interação com uma ferramenta. Evento é uma observação registrada sobre uma atividade. Artefato é um objeto produzido ou modificado. Entrega é um resultado cuja conclusão requer evidência apropriada. Uma sessão, um arquivo modificado ou um commit não comprovam por si sós uma entrega.

## 3. Organização dos ambientes de execução

A pasta pertence ao projeto, não ao agente. Claude Code, Codex e outros agentes devem trabalhar em workspaces delimitados por projeto, em vez de criar árvores paralelas por ferramenta.

Exemplo ilustrativo de um servidor de execução:

```text
/srv/data/
├── projects/
│   ├── organization-a/
│   ├── organization-b/
│   └── personal/
├── staging/
└── lab/
```

Projects reúne trabalhos duráveis; staging recebe processamento transitório; lab reúne experimentação tecnológica. A separação de pastas não equivale a isolamento de segurança. Autorizações, identidades, permissões e políticas organizacionais devem ser verificadas separadamente.

Três níveis de instruções são propostos: políticas gerais no Housekeeping; instruções do ambiente na raiz dos workspaces; instruções específicas no projeto. AGENTS.md é um formato candidato para instruções compartilhadas, e CLAUDE.md pode referenciar instruções pertinentes quando suportado. O mecanismo de descoberta e precedência de cada agente deve ser testado; não se presume comportamento universal.

## 4. Arquitetura distribuída

```mermaid
flowchart TD
    A[Notebook: arquivos e Git] --> C[Coletores locais]
    B[Servidor de execução: sessões e artefatos] --> C
    D[GitHub e SharePoint autorizados] --> E[Coletores de fontes externas]
    C --> F[Fila local e validação de políticas]
    E --> F
    F --> G[Ingestão incremental]
    G --> H[Activity Ledger privado]
    H --> I[Reconciliação]
    I --> J[Workspace Registry privado]
    I --> K[Revisão humana]
    K --> J
    H --> L[Relatórios derivados]
    J --> L
```

Os coletores operam próximos às fontes. Uma fila local permite funcionamento desconectado e reenvio posterior, desde que o destino seja autorizado. A consolidação central mantém a visão integrada, mas não exige transportar conteúdo bruto. Domínios organizacionais podem requerer registros separados e impedir exportação.

O repositório público guarda código, esquemas, documentação e dados sintéticos. Inventário real, caminhos privados, referências de sessões, conteúdo de conversas, credenciais e registros operacionais ficam em armazenamento privado autorizado. Uma instância de laboratório pode executar testes; somente após validação se considera promover a persistência consolidada a um ambiente estável.

## 5. Fontes e evidências

| Fonte | Evidências candidatas | Limitação |
|---|---|---|
| Sistema de arquivos | Diretórios, presença de manifestos, metadados de arquivos | Modificação não prova autoria nem conclusão. |
| Git local | Repositórios, commits, branches, estado pendente | Commit não equivale a entrega. |
| GitHub | Repositórios, commits, PRs e issues | Respeitar escopo de acesso e organização. |
| Claude Code e Codex | Identificadores de sessão, workspace, horários e evidências de artefatos | Formatos locais e APIs precisam ser inspecionados e versionados. |
| SharePoint | Metadados de documentos e alterações autorizadas | Permissões, limites da API e políticas do tenant. |
| ChatGPT e outros agentes | Referências de sessões ou eventos disponibilizados | Cobertura depende de interfaces autorizadas; não presumir API de histórico. |
| Obsidian | Metadados de notas em vaults autorizados | Evitar ingestão indiscriminada de conteúdo. |

Começar por metadados mínimos, coleta somente leitura e escopos explícitos. Nunca varrer indiscriminadamente o disco, extrair credenciais ou transferir conversas completas como padrão.

## 6. Modelo conceitual de dados

O exemplo é fictício e não representa um esquema definitivo:

```yaml
event_id: evt-example-001
schema_version: 0.1
source: git
source_event_id: example-id
observed_at: "2026-12-11T12:00:00Z"
collected_at: "2026-12-11T12:05:00Z"
organization: example-org
device_id: example-device
workspace_id: ws-example
project_id: null
event_type: commit_observed
evidence_ref: example-reference
classification: restricted-metadata
status: observed
```

Cada observação deve preservar origem, momento da observação e da coleta, versão do coletor/esquema, escopo e referência verificável. O cadastro de projetos deve manter IDs estáveis, aliases, workspaces, fontes de referência, política e histórico de revisão. Eventos não devem ser sobrescritos para simular correções: registrar revisões ou relações posteriores.

A ingestão deve ser idempotente por identidade da fonte e evento; distinguir mudanças reais de reprocessamento. Associação automática é hipótese até ser validada por regras ou revisão. Relatórios devem separar observado, inferido, validado e entregue.

## 7. Implementação candidata

JSONL é candidato a formato de intercâmbio incremental; SQLite é candidato a cadastro e consultas locais. Definir retenção, concorrência, versionamento, validação, criptografia e recuperação antes de produção. Não há escolha tecnológica definitiva.

O primeiro piloto deverá usar dados sintéticos e um workspace pessoal não crítico. O registro operacional concreto da criação de uma raiz de workspaces foi feito em documentação privada em 11/12/2026. Nenhum coletor, inventário consolidado, agendamento, transferência ou backup do módulo foi implantado.

## 8. Continuidade

Consultar o [plano de implementação](plano-discovery-registry-activity.md), a [governança de agentes](governanca-e-agentes.md) e a [organização de pastas](sincronizacao-e-pastas.md). A política de backup permanece decisão independente e pendente; até sua validação, ambientes de laboratório não devem guardar a única cópia de material importante.
