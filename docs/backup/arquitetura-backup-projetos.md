# Arquitetura de backup dos projetos de desenvolvimento

**Registro:** 15/12/2026  
**Status:** arquitetura acordada para piloto; implementação e validação pendentes.

## 1. Finalidade

Proteger os projetos de desenvolvimento retirados do OneDrive devido ao custo operacional da sincronização contínua. A pasta de trabalho permanece local, sem dependência de sincronização para editar arquivos ou executar agentes.

Esta decisão complementa o [guia de sincronização e pastas](../sincronizacao-e-pastas.md) e não substitui o versionamento em Git.

## 2. Arquitetura proposta

```mermaid
flowchart TD
    A["Notebook EE-Precision<br/>_PROJECTS_"] -->|"Restic via SFTP<br/>incremental"| B["Mequi<br/>disco interno"]
    A -.->|"Git push seletivo"| D["GitHub<br/>versionamento"]
    B -->|"Copia diaria noturna<br/>a partir do Mequi"| C["Servidor Windows<br/>segunda copia independente"]
```

| Componente | Função | Local |
| --- | --- | --- |
| Notebook EE-Precision | Origem e ambiente de trabalho | `C:\Users\estev\_PROJECTS_` |
| Git/GitHub | Versionamento seletivo de código e documentação | Repositórios de cada projeto |
| Mequi | Repositório primário de backup Restic, no disco interno | `/srv/backups/restic/ee-precision/projects/` |
| Servidor Windows | Segunda cópia do repositório do Mequi | Diretório dedicado a definir |

Os discos USB do Mequi não fazem parte desta implantação. Dell ADC e Xeon não são dependências operacionais da rotina; o Dell ADC pode servir como acesso administrativo ao Mequi.

### 2.1. Organização do armazenamento no Mequi

```text
/srv/backups/
└── restic/
    └── ee-precision/
        └── projects/
```

A hierarquia identifica finalidade, tecnologia, origem e conjunto de dados. O diretório `projects/` é um repositório Restic, não uma pasta espelhada com os arquivos de trabalho diretamente navegáveis. Antes de criá-lo, confirmar que o caminho pertence ao disco interno e dispõe de espaço suficiente.

### 2.2. Fluxo operacional

- Notebook para Mequi: backup incremental via Restic/SFTP. Frequência inicial proposta de quatro horas, quando houver conectividade, sem monitoramento contínuo dos arquivos. Agendamento futuro pelo Windows.
- Mequi para servidor Windows: uma execução diária durante a madrugada, preferencialmente às 02h (horário de Brasília), utilizando a cópia do Mequi, sem reler a pasta de origem do notebook. Evitar carga no servidor durante o dia.
- Preferir uma segunda instância Restic independente, transferindo snapshots com `restic copy`, ou uma cópia consistente do repositório inteiro. Não copiar o repositório bruto enquanto houver operações de escrita ou manutenção. A técnica de transferência e o sentido da conexão ainda precisam ser validados.
- Não utilizar sincronização bidirecional. Falhas de conexão não devem impedir o trabalho local.

## 3. Acesso e segurança

Criar contas de serviço dedicadas, inicialmente denominadas `backup-projects`, no Mequi e no servidor Windows, sem privilégios administrativos. Restringir o acesso ao diretório necessário e utilizar credenciais próprias para cada conexão. No Mequi, preferir SFTP restrito e autenticação por chave SSH; no Windows, limitar permissões NTFS e o acesso remoto necessário. O processo de segunda cópia deve ter somente os direitos necessários à leitura da origem e escrita no destino.

Guardar chaves privadas e senhas dos repositórios fora do GitHub, com uma cópia de recuperação protegida. A conta de escrita de um repositório Restic via SFTP pode também excluir arquivos desse repositório: a segunda cópia deve ter credenciais e permissões independentes. Não conceder acesso da conta do notebook à segunda cópia.

Dados institucionais ou de clientes só devem integrar destinos pessoais quando expressamente autorizados.

## 4. Piloto mínimo

A prioridade é validar o fluxo real antes de ampliar documentação, inventário ou automação.

- [ ] Verificar acesso SSH ao Mequi e espaço livre no disco interno.
- [ ] Criar o diretório e a conta restrita de backup no Mequi.
- [ ] Instalar Restic no notebook e inicializar o repositório com criptografia.
- [ ] Fazer um backup manual de um projeto pequeno autorizado.
- [ ] Listar o snapshot e restaurá-lo em um diretório temporário, sem sobrescrever a origem.
- [ ] Conferir conteúdo restaurado e executar verificação de integridade.
- [ ] Após sucesso, ampliar para a pasta de projetos e configurar agendamento.
- [ ] Configurar e testar a segunda cópia noturna no servidor Windows.

Não executar exclusões, limpeza de snapshots, alteração de pastas de trabalho ou migração de arquivos como parte do primeiro teste.

## 5. Decisões registradas e pendências

| Item | Estado em 15/12/2026 |
| --- | --- |
| Trabalho local, fora do OneDrive | Acordado |
| Mequi como destino primário, no disco interno | Acordado |
| Segunda cópia diária no servidor, à noite | Acordado |
| Contas dedicadas com privilégios mínimos | Acordado |
| Restic e nomenclatura do repositório | Convenção adotada para o piloto |
| Frequência de quatro horas e horário das 02h | Propostas iniciais, ajustáveis |
| Capacidade, montagem e permissões reais no Mequi | A verificar |
| Destino exato e mecanismo de transferência no servidor Windows | A definir |
| Retenção, exclusões de caches, alertas e recuperação periódica | Após o piloto |

Na tentativa de 15/12/2026, a pasta de origem e o cliente SSH do notebook foram confirmados. Restic não foi localizado no PATH. Mequi e servidor Windows apareceram offline no Tailscale; o acesso SSH ao Mequi pelo Dell ADC falhou. Nenhum usuário, diretório ou repositório de backup foi criado nessa tentativa.

## 6. Referências operacionais

- [Sincronização seletiva e organização das pastas](../sincronizacao-e-pastas.md)
- [Housekeeping](../../README.md)
- [Documentação do Restic](https://restic.readthedocs.io/)
