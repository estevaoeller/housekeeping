# Plano de continuidade: Discovery, Registry e Activity Ledger

**Data:** 11/12/2026  
**Status:** plano proposto para aprovação por etapas.

## Objetivo

Produzir um inventário verificável de ambientes de trabalho e um histórico de atividades com proveniência, sem confundir observações técnicas com entregas nem transferir dados entre organizações sem autorização.

## Estado inicial

- [x] Definir e documentar, em ambiente privado, a separação física entre projetos, staging e laboratório.
- [x] Criar e verificar uma raiz de projetos no servidor piloto, sem migrar os trabalhos anteriores.
- [ ] Definir instruções comuns e específicas para agentes.
- [ ] Definir cadastro e esquemas de eventos.
- [ ] Implementar coletores, reconciliação e rotina de operação.
- [ ] Definir e validar backup e recuperação (decisão adiada).

## Fases e critérios de passagem

| Fase | Trabalho | Produto e critério de aceite |
|---|---|---|
| 0. Escopo e governança | Identificar dispositivos, domínios, fontes permitidas, campos mínimos e destinos; aprovar política de leitura e transferência. | Matriz fonte × organização × dados × destino × autorização; nenhuma fonte sem escopo. |
| 1. Contratos e instruções | Definir Registry, Activity Ledger, IDs, proveniência, revisão e precedência de instruções; testar AGENTS.md e CLAUDE.md em agentes escolhidos. | Esquemas versionados, exemplos sintéticos válidos e teste de descoberta de instruções. |
| 2. Discovery local | Desenvolver coletores de filesystem e Git para raízes explicitamente permitidas, inicialmente em modo somente leitura. | Inventário de candidatos, relatório de erros e teste de exclusão de pastas sensíveis. |
| 3. Sessões de agentes | Investigar formatos e interfaces de Claude Code e Codex; criar adaptadores com fixtures sintéticas. | Matriz de versões suportadas, eventos mínimos e ausência de conteúdo bruto ou segredos nos registros. |
| 4. Ingestão e persistência | Validar JSONL e SQLite como candidatos; implementar fila offline, deduplicação, checkpoints e auditoria de falhas. | Reexecutar a mesma coleta sem duplicar eventos; simular interrupção e retomada sem perda. |
| 5. Reconciliação | Relacionar workspaces e projetos por IDs, remotos e aliases; encaminhar conflitos para revisão. | Casos de múltiplos workspaces de um projeto, projetos homônimos e correções humanas testados. |
| 6. Fontes externas | Avaliar GitHub, SharePoint, ChatGPT, Obsidian e outros agentes, uma integração por vez. | Permissões e limites demonstrados; ausência de coleta onde não houver acesso autorizado. |
| 7. Rotina piloto | Executar manualmente e comparar resultados com inventário de referência; propor cadência, retenção e destino. | Relatório de cobertura, falsos positivos, falhas e atividades não classificadas; aprovação antes de agendar. |
| 8. Proteção e operação | Definir backup, retenção, recuperação e monitoramento; validar segregação antes de usar dados importantes. | Recuperação testada, responsabilidade e política aprovadas; somente então avaliar promoção do piloto. |

## Estrutura candidata do repositório

```text
housekeeping/
├── docs/
├── policies/
├── schemas/
├── collectors/
│   ├── filesystem/
│   ├── git/
│   ├── claude-code/
│   ├── codex/
│   ├── github/
│   └── sharepoint/
├── registry/
├── activity/
├── reconciliation/
└── tests/
```

Não criar diretórios vazios ou componentes de produção apenas para antecipar esta estrutura. Acrescentar cada componente quando sua fase for iniciada. Dados reais e configuração autenticada não pertencem ao repositório público.

## Rotina operacional proposta

1. O coletor consulta apenas fontes autorizadas e registra checkpoint, versão e erros.
2. Normaliza os eventos e valida o esquema e a política de saída.
3. Mantém fila local se estiver desconectado; transmite apenas ao destino autorizado.
4. A ingestão deduplica por chave estável e preserva proveniência.
5. A reconciliação sugere relações com projetos existentes ou candidatos novos.
6. O operador revisa conflitos e aceita ou corrige propostas.
7. Os relatórios distinguem evidências, inferências e resultados validados.

A cadência permanece em aberto. Uma coleta manual incremental é preferível para o primeiro piloto. Nenhum serviço, timer, credencial ou transferência automática deve ser implantado sem aprovação.

## Registro de decisões em aberto

- D1: fontes e raízes efetivamente autorizadas por organização.
- D2: localização privada do registro operacional, segregação física/lógica e governança de acesso.
- D3: identidade estável de projeto e workspace, regras de alias e reconciliação.
- D4: formatos de armazenamento e intercâmbio, política de minimização e retenção.
- D5: interface suportada e precedência de instruções de cada agente.
- D6: cadência, mecanismo de fila e execução, operação desconectada.
- D7: backup e recuperação, ainda não definidos.
- D8: política para migração de projetos antigos; nenhuma exclusão ou movimentação automática.

## Próxima sessão de trabalho

Executar somente a fase 0 e preparar a fase 1: elaborar a matriz de fontes, fronteiras de organização, campos autorizados e o modelo de instruções. Escolher um workspace pessoal não crítico e dados sintéticos para testes. Depois apresentar os contratos de dados para aprovação antes de implementar coletores.

## Continuidade e evidências

O artigo [Descoberta de workspaces e registro de atividades](discovery-workspaces-atividades.md) estabelece a concepção. Atualizar este plano a cada fase, anotando decisões, testes, pendências e referência aos commits. Não declarar uma fase concluída sem evidência. Manter registros concretos de infraestrutura na documentação operacional privada correspondente.
