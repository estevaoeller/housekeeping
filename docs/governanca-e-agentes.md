# Governança, arquitetura e agentes

[Voltar ao README](../README.md) · [Sincronização e pastas](sincronizacao-e-pastas.md)

![Arquitetura](diagrams/01-arquitetura.svg)

## Escopo

Housekeeping administra os ambientes nos quais os projetos existem, não os objetivos, entregáveis substantivos ou conhecimento dos projetos. O cadastro, políticas e adaptadores são independentes das ferramentas. Operações determinísticas devem ser reproduzíveis e auditáveis.

![Papéis dos agentes](diagrams/02-condominio-agentes.svg)

A metáfora do condomínio orienta a divisão: o Manager coordena; Registrar inventaria; Provisioner prepara; Caretaker identifica manutenção; Policy Steward propõe políticas; Synchronizer planeja movimentações; Git Steward inspeciona versionamento; Guardian controla segregação; Archivist planeja proteção; Auditor confere evidências. A implementação inicial pode usar um orquestrador, skills e scripts, sem agentes independentes.

## Políticas e precedência

![Políticas](diagrams/03-politicas.svg)

Regras globais dão defaults; regras organizacionais delimitam o que é autorizado; regras tecnológicas identificam arquivos reconstruíveis e padrões; regras por projeto especificam entregas e destinos. Um conflito deve bloquear a operação. Não misturar inventário real de várias organizações em repositório público. Tokens, caminhos privados e configurações autenticadas permanecem fora do Git público.

Cada ação deve declarar origem, destino, organização, tipo, arquivos, efeitos permitidos, modo, aprovação, versão da política e evidência de verificação. A identidade de execução deve ter o menor privilégio necessário.

## Ciclo de operação

![Ciclo operacional](diagrams/06-ciclo-operacional.svg)

A aprovação deve corresponder à lista de mudanças simuladas. Se conteúdo, política ou destino mudarem, invalidar o plano e recalcular. A simulação não garante que a execução futura ocorrerá sem falhas; verificar disponibilidade, mudanças concorrentes, integridade dos arquivos e conclusão remota.

## Estrutura lógica candidata

```text
housekeeping/
  README.md
  docs/
    diagrams/
    sincronizacao-e-pastas.md
    governanca-e-agentes.md
  registry/           # exemplos públicos, não inventário real
  policies/           # global / organization / technology / project
  schemas/
  templates/
  skills/
  scripts/
  adapters/           # Git, Rclone, FreeFileSync, Restic
  tests/
```

Somente docs e diagramas estão sendo registrados nesta etapa. Os demais diretórios são candidatos, não implementação.

## Critérios de sucesso do piloto

- Inventário cobre os workspaces autorizados sem mover arquivos.
- Fontes de referência e destinos permitidos são explícitos.
- A configuração exclui arquivos reconstruíveis e conteúdo não autorizado.
- A publicação identifica o commit ou manifesto, sem sobrescrita conflitante.
- Há evidência de recuperação de dados locais não reconstruíveis.
- A operação é explicável por registros, com falhas e exceções visíveis.
