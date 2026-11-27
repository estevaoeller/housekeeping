# Sincronização seletiva e organização das pastas

[Voltar ao README](../README.md)

![Três alternativas de organização](diagrams/05-estruturas-de-pastas.svg)

## 1. Contexto e problema

A necessidade original é administrar múltiplas contas OneDrive e bibliotecas SharePoint, tanto pessoais quanto organizacionais, evitando que Git, ambientes virtuais, dependências, caches e milhares de arquivos transitórios sejam sincronizados indiscriminadamente.

A decisão não é eliminar OneDrive ou SharePoint. É estabelecer o que constitui a fonte de referência de cada classe de informação e separar execução, versionamento, publicação, colaboração e recuperação.

## 2. Arquitetura de pastas proposta

Exemplo genérico para Windows; nomes, destinos, volumes e permissões são ilustrativos. O cadastro real deve permanecer privado.

```text
C:/
  Dev/
    Pessoal/
      projeto-a/
    Organizacao-A/
      projeto-b/
    Pesquisa/
      projeto-c/
    Organizacao-B/
      projeto-d/
  WorkspaceOps/
    registry-private/
    policies/
    staging/
    logs/
  GitStore/              # somente para exceções com Git externo
  Envs/                  # somente para ambientes virtuais externos

<raizes sincronizadas do OneDrive e SharePoint>/
  Projetos/
    projeto-b/
      Publicacao/        # cópia publicada, não editar diretamente
    projeto-documental/
      Documentos/        # colaboração: fonte de referência documental
```

O diretório local de um projeto de software poderá conter:

```text
projeto-b/
  .git/
  .venv/
  .env                 # local e protegido
  src/
  docs/
  skills/
  tests/
  data/                # classificação e regras próprias
  pyproject.toml
  uv.lock
  README.md
  .gitignore
  .gitattributes
```

Para projeto documental, SharePoint pode continuar sendo a fonte principal. Scripts e automações que operam sobre os documentos devem ter workspace separado. A localização efetiva da biblioteca sincronizada deve ser descoberta no inventário, não presumida.

## 3. Três modelos

| Modelo | Onde editar | Git | Dependências | Indicação |
|---|---|---|---|---|
| A. Desenvolvimento local + publicação seletiva | Fora do OneDrive | Local e remoto autorizado | Locais, reconstruíveis | Software, IA, scripts, agentes |
| B. Working tree em OneDrive com Git externo | Pasta sincronizada | Metadados fora do OneDrive | Externas | Exceção: repositórios pequenos de Markdown, skills ou documentos |
| C. Colaboração documental | SharePoint ou OneDrive autorizado | Opcional; scripts separados | Fora da biblioteca | Relatórios, planilhas, contratos, documentos de equipe |

Modelo A é o padrão proposto. B reduz a sincronização dos objetos Git, mas não evita que trocas de branches e alterações no working tree sejam replicadas. O apontador Git externo é dependente da máquina, podendo quebrar em outros dispositivos; não torna seguro editar simultaneamente em vários computadores. C mantém a coautoria documental e não deve ser tratado como espelho de um repositório de software.

## 4. Git externo e ambiente virtual externo

Para uma exceção documental, em um diretório novo ou vazio, com autorização:

```powershell
git init --separate-git-dir="C:/GitStore/exemplo.git" "C:/OneDrive-Exemplo/Projeto"
git clone --separate-git-dir="C:/GitStore/outro.git" https://github.com/OWNER/REPO.git "C:/OneDrive-Exemplo/Outro"
```

O primeiro comando é para inicializar; o segundo é uma alternativa para clonar, usando outro diretório. O Git cria um arquivo .git que aponta para o diretório real dos metadados. Não executar sobre projetos existentes sem inspecionar branches, commits, arquivos ignorados, alterações locais, configuração e backup.

Ambientes Python podem ser externos:

```powershell
python -m venv "C:/Envs/exemplo"
& "C:/Envs/exemplo/Scripts/python.exe" -m pip install -r requirements.txt
```

Selecionar o interpretador externo no VS Code. Em projetos locais, preferir .venv dentro do workspace por simplicidade. Ambientes virtuais são reconstruídos a partir de manifestos; não são artefatos portáveis. Não presumir que o OneDrive lê .gitignore, nem depender de links simbólicos/junctions para excluir ou sincronizar diretórios.

## 5. Comparação de ferramentas

| Alternativa | Uso principal | Pontos fortes | Restrições |
|---|---|---|---|
| [FreeFileSync](https://freefilesync.org/manual.php) | Cópia local para pasta sincronizada | Interface visual, comparação, filtros, configuração em lote | Revisar arquivos .ffs_batch e conflitos; evitar espelhamento em pasta colaborativa |
| [Rclone](https://rclone.org/docs/) | Cópia local/local ou integração direta com nuvem | CLI, filtros em texto, dry-run, logs, adaptável a agentes | Autenticação, políticas de tenant, throttling, teste de compatibilidade e permissões |
| [Robocopy](https://learn.microsoft.com/windows-server/administration/windows-commands/robocopy) | Cópia entre diretórios Windows | Nativo, exclusões /XD e /XF, simulação /L | Não é cliente direto do SharePoint; usar pasta sincronizada; interpretar códigos de retorno |
| [Git Archive](https://git-scm.com/docs/git-archive) | Exportar snapshot de commit | Arquivos rastreados, rastreabilidade, export-ignore | Não inclui arquivos não rastreados; não garante sigilo; não sincroniza por si só |
| [Restic](https://restic.readthedocs.io/) | Backup incremental e versionado | Retenção, integridade e restauração | Não substitui publicação ou coautoria; destino deve ser autorizado |
| Microsoft Graph | Integração programática com bibliotecas | Controle de operações e metadados por API | Exige autenticação, consentimento, permissões e manutenção |
| PowerShell / Python | Orquestração e validação | Lógica específica, manifesto, aprovação, auditoria | Evitar reimplementar ferramentas maduras de cópia e backup |

Rclone é candidato prioritário para automação; FreeFileSync pode continuar como alternativa visual. Não há escolha final.

### Dois caminhos para o SharePoint

1. **Pasta sincronizada localmente:** ferramenta copia para uma pasta OneDrive/SharePoint já sincronizada; o cliente Microsoft envia os arquivos. Confirmar a conclusão da sincronização remota; sucesso da cópia local não é sucesso da publicação.
2. **Acesso direto via Rclone ou Graph:** ferramenta grava na biblioteca remota com credenciais autorizadas. Avaliar suporte ao tenant e políticas de identidade. Não operar os dois caminhos simultaneamente sobre o mesmo destino sem coordenação.

## 6. Filtros independentes

| Classe | Git | Publicação | Backup |
|---|---|---|---|
| src/, docs/, skills/ | Conforme escopo | Apenas lista autorizada | Conforme política |
| .git/ | Metadados locais, não é arquivo rastreado | Não | Avaliar proteção de commits e refs locais não enviados |
| .venv/, node_modules/, caches | Não | Não | Normalmente não, se reconstruíveis |
| .env e credenciais | Não | Não | Somente mecanismo protegido e autorizado, se necessário |
| Dados de entrada e bases locais | Conforme classificação | Somente autorização específica | Sim, se não reconstruíveis e permitido |
| Produtos finais | Conforme estratégia | Sim, se aprovados | Conforme retenção |

O .gitignore governa a inclusão de arquivos não rastreados no Git; não controla OneDrive, Rclone nem backup. Um arquivo rastreado anteriormente continua rastreado mesmo se adicionado ao .gitignore. Remover segredos do histórico exige procedimento próprio, incluindo rotação de credenciais quando aplicável.

### Exemplo Rclone

Arquivo de regras ilustrativo, aplicado à raiz do staging ou workspace; testar com inventário representativo antes de aprovar.

```text
- **/.git/**
- **/.git
- **/.venv/**
- **/node_modules/**
- **/__pycache__/**
- **/.env
- **/.env.*
- **/*.pem
- **/*.key
+ /docs/**
+ /skills/**
+ /README.md
- **
```

```powershell
rclone copy "C:/Dev/Example/Projeto" "C:/Sync/Projeto/Publicacao" --filter-from publish.rules --dry-run
```

A última regra nega o que não estiver expressamente incluído. A ordem dos filtros é relevante. Simular e conferir a lista concreta de arquivos. Mesmo com copy, arquivos de mesmo caminho podem ser sobrescritos; não autorizar substituição sem comparação e política de conflito. A ausência de exclusões no destino não garante ausência de perdas. Para versões identificadas, preferir staging gerado de commit aprovado e pastas de release imutáveis.

### FreeFileSync

Configurar par origem/destino, usar Compare, revisar inclusões/exclusões, selecionar Update como ponto de partida, habilitar versionamento se adequado e permitido, salvar configuração .ffs_batch. Não usar Mirror em bibliotecas colaborativas. Testar comportamento de conflitos e substituições; aprovação da primeira configuração não autoriza qualquer alteração futura. Agentes podem propor e revisar filtros, mas o formato deve ser validado pela ferramenta.

### Robocopy

```powershell
robocopy "C:/Dev/Example/Projeto/docs" "C:/Sync/Projeto/Publicacao/docs" /E /L /XD .git .venv node_modules __pycache__ /XF .env .env.* *.pem *.key
```

/L lista operações sem copiar. Não usar /MIR ou /PURGE como padrão. A remoção de /L exige plano validado; revisar códigos de retorno e mudanças previstas. O exemplo não constitui filtro de segurança completo.

## 7. Publicar exatamente o que foi aprovado

![Fluxo de publicação seletiva](diagrams/04-publicacao.svg)

```powershell
git archive --format=zip --output="C:/Staging/projeto.zip" HEAD
```

Antes de executar, identificar e aprovar o SHA específico; HEAD no exemplo é ilustrativo. Exportar para staging dedicado, inspecionar arquivo e conteúdo, aplicar lista de inclusão e publicar somente o conjunto aprovado. Exemplo de .gitattributes:

```gitattributes
/tests export-ignore
/.github export-ignore
```

Um commit rastreado pode conter dados confidenciais; export-ignore não é uma barreira de segurança. Dados, produtos e anexos não versionados precisam de fluxo próprio com manifesto.

### Modos de operação

| Modo | Uso | Risco |
|---|---|---|
| Copy / Update | Acrescentar e atualizar arquivos autorizados | Pode substituir versões existentes |
| Mirror / sync | Fazer destino coincidir com origem | Pode excluir arquivos do destino; exigir autorização específica |
| Bidirecional | Edição legítima em ambas as origens | Conflitos, duplicação e perda; exigir política de reconciliação |
| Release versionada | Publicar em subpasta de versão identificada | Acumulação de releases; definir retenção |

Preferir publicação unidirecional e evitar sobrescritas em conteúdo editado por terceiros. Para ingestão SharePoint → local, definir fluxo separado, finalidade, fonte de referência e tratamento de dados.

## 8. Agentes e exclusões

O agente deve detectar tecnologias, listar extensões e diretórios, identificar arquivos sensíveis e propor regras globais, organizacionais, tecnológicas e por projeto. A saída é uma política declarativa revisável, não um comando executado automaticamente. A automação converte a política em configuração da ferramenta, valida a sintaxe, simula e confere o resultado real.

Incluir testes para arquivos ocultos, aninhados, ignorados mas necessários, arquivos secretos rastreados, links, arquivos bloqueados, placeholders de nuvem, conflitos, limites de caminho e destinos trocados. Negar operações fora de raízes cadastradas e registrar aprovação vinculada ao plano.

## 9. Migração piloto

Inventariar em modo somente leitura; selecionar projeto não crítico; registrar estado Git, trabalho não commitado e ignorado; proteger arquivos não reconstruíveis em backup autorizado; copiar ou clonar para o workspace local; reconstruir dependências; validar execução; preparar publicação seletiva; simular e conferir destino; testar restauração. Somente após aceitação explícita considerar desativar ou remover a origem antiga.

Não migrar em massa nem remover a pasta anterior antes de validar dados, histórico, permissões, execução e recuperação. Documentar exceções e medir quantidade de arquivos, volume, conflitos e tempo de sincronização antes/depois.
