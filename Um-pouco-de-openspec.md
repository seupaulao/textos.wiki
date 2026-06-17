# OPENSPEC

## install

npm install -g @fission-ai/openspec@latest

## inicializando

cd your-project
openspec init

### Default - caminho rápido

Esse é usado se for tudo novo e vier do 'openspec init'

/opsx:propose ──► /opsx:apply ──► /opsx:sync ──► /opsx:archive

ou

Esse é uso se for um fluxo dentro de um projeto já existente 

/opsx:explore ──► /opsx:propose ──► /opsx:apply ──► /opsx:archive 


### Expandido

/opsx:new ──► /opsx:ff or /opsx:continue ──► /opsx:apply ──► /opsx:verify ──► /opsx:archive

O perfil global padrão é o core, que inclui as operações **proposed, explore, apply, sync e archive**. 
Você pode habilitar os comandos de fluxo de trabalho expandidos 
com `openspec config profile` e, em seguida, `openspec update`.


## O que o openspec cria

após o comando `openspec init`:

```
openspec/
├── specs/              # Source of truth (your system's behavior)
│   └── <domain>/
│       └── spec.md
├── changes/            # Proposed updates (one folder per change)
│   └── <change-name>/
│       ├── proposal.md
│       ├── design.md
│       ├── tasks.md
│       └── specs/      # Delta specs (what's changing)
│           └── <domain>/
│               └── spec.md
└── config.yaml         # Project configuration (optional)
```

Dois diretórios principais: 

**specs/** A fonte da verdade. 
Essas especificações descrevem como seu sistema se comporta atualmente. 
Organizadas por domínio (ex.: specs/auth/, specs/payments/). 

**changes/** Modificações propostas. 
Cada alteração recebe sua própria pasta com todos os artefatos relacionados. 
Quando uma alteração é concluída, suas especificações são mescladas ao diretório principal specs/.

**Compreendendo os artefatos**
Cada pasta de alterações contém artefatos que orientam o trabalho:

```
Artefato	Propósito
proposal.md	O "porquê" e o "quê" — abrangem a intenção, o escopo e a abordagem.
specs/		Especificações Delta mostrando requisitos ADICIONADOS/MODIFICADOS/REMOVIDOS
design.md	O "como" - abordagem técnica e decisões de arquitetura
tasks.md	Lista de verificação de implementação com caixas de seleção
```

Os artefatos se constroem uns sobre os outros:

```
proposal ──► specs ──► design ──► tasks ──► implement
   ▲           ▲          ▲                    │
   └───────────┴──────────┴────────────────────┘
            update as you learn
```
            
Você sempre pode voltar atrás e aprimorar os artefatos anteriores à medida que aprende mais durante a implementação.


**Como funcionam as especificações da Delta**
As especificações Delta são o conceito-chave no OpenSpec. Elas mostram o que está mudando em relação às suas especificações atuais.

O formato
As especificações Delta usam seções para indicar o tipo de alteração:

```
# Delta for Auth

## ADDED Requirements

### Requirement: Two-Factor Authentication
The system MUST require a second factor during login.

#### Scenario: OTP required
- GIVEN a user with 2FA enabled
- WHEN the user submits valid credentials
- THEN an OTP challenge is presented

## MODIFIED Requirements

### Requirement: Session Timeout
The system SHALL expire sessions after 30 minutes of inactivity.
(Previously: 60 minutes)

#### Scenario: Idle timeout
- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session is invalidated

## REMOVED Requirements

### Requirement: Remember Me
(Deprecated in favor of 2FA)
```

O que acontece no Archive 

Ao arquivar uma alteração:

1. Requisitos adicionais são ANEXADOS à especificação principal.
2. Os requisitos MODIFICADOS substituem a versão existente.
3. Os requisitos REMOVIDOS são excluídos da especificação principal.


A pasta de alterações é movida `openspec/changes/archive/` para o histórico de auditoria.

## passo a passo - Modo Default

1. O que deseja fazer

/opsx:propose <what-you-want-to-build>

vai ser criado:

     ✓ proposal.md — why we're doing this, what's changing
     ✓ specs/       — requirements and scenarios
     ✓ design.md    — technical approach
     ✓ tasks.md     — implementation checklist

2. implementando

/opsx:apply

AI:  Working through tasks...
     ✓ 1.1 Created ThemeContext with light/dark state
     ✓ 1.2 Added CSS custom properties to globals.css
     ✓ 1.3 Implemented localStorage persistence
     ✓ 2.1 Created ThemeToggle component
     ...
     All tasks complete!
     
3. Sincronizando

/opsx:sync     

Merge delta specs into main specs
     
4. Arquivo

/opsx:archive

AI:  Archiving <o_q_vc_quis_construir>...
     ✓ Merged specs into openspec/specs/ui/spec.md
     ✓ Moved to openspec/changes/archive/2025-01-24-XXXX/
     ...
     Done! Ready for the next feature.

As especificações delta agora fazem parte das especificações principais, documentando o funcionamento do seu sistema.

O /opsx:archive roda o /opsx:sync automaticamente, se ele não tiver sido rodado antes desse passo
O /opsx:archive finaliza o spec criado e a implementação.
Caso deseje usar o mesmo contexto para implementar, usando só a IA para corrigir os tasks, specs e depois rodar o /opsx:apply,
NÃO DEVE RODAR O **ARCHIVE**. 

Uma vez rodado o /opsx:archive, somente um novo /opsx:explore e /opsx:propose para iniciar uma nova feature ou change.

## passo a passo - Modo Expandido

```
You: /opsx:new add-logout-button

AI:  Created openspec/changes/add-logout-button/
     Ready to create: proposal

You: /opsx:ff

AI:  Creating all planning artifacts...
     ✓ proposal.md
     ✓ specs/
     ✓ design.md
     ✓ tasks.md
     Ready for implementation!

You: /opsx:apply

AI:  Working through tasks...
     ✓ Added logout button to header
     ✓ Implemented session clearing
     ✓ Added confirmation dialog
     All tasks complete!

You: /opsx:archive

AI:  ✓ Merged specs
     ✓ Archived change
```

Ideal para: Recursos de pequeno a médio porte, correções de bugs, alterações simples.

## passo a passo - Modo Exploratório

- Quando requisitos não estão claros e vc precisa explorar mais

fluxo:

/opsx:explore ──► /opsx:new ──► /opsx:continue ──► ... ──► /opsx:apply

Exemplo:

```
You: /opsx:explore

AI:  What would you like to explore?

You: I want to improve page load performance but I'm not sure
     where the bottlenecks are.

AI:  Let me help investigate...
     [Analyzes bundle sizes, identifies slow queries, reviews
     component render patterns]

     I found three main bottlenecks:
     1. Large unoptimized images
     2. Synchronous data fetching in ProductList
     3. Re-renders from context changes

     Which would you like to address first?

You: Let's tackle the data fetching issue.

You: /opsx:new optimize-product-list-fetching

AI:  Created change. Ready to create: proposal

You: /opsx:continue

AI:  Creating proposal based on our exploration...
     [Writes proposal incorporating investigation insights]

     Ready to create: specs, design
     Which would you like next?

You: /opsx:continue

AI:  Creating specs...
```

Ideal para: Otimização de desempenho, depuração, decisões arquitetônicas, requisitos pouco claros.

### passo a passo - Mudanças paralelas

Trabalhar em várias alterações simultaneamente:

```
Change A: /opsx:new ──► /opsx:ff ──► /opsx:apply (in progress)
                                         │
                                    context switch
                                         │
Change B: /opsx:new ──► /opsx:ff ──────► /opsx:apply
```

Exemplo:
```
You: I'm working on add-dark-mode but got pulled into a bug fix

You: /opsx:new fix-login-redirect

AI:  Created openspec/changes/fix-login-redirect/

You: /opsx:ff

AI:  ✓ Created planning artifacts

You: /opsx:apply

AI:  Working on fix-login-redirect...
     [Implements the fix]
     All tasks complete!

You: /opsx:archive

AI:  ✓ Archived fix-login-redirect

You: Let's get back to dark mode

You: /opsx:apply add-dark-mode

AI:  Resuming add-dark-mode...
     Picking up at task 2.3: Update Header...
```

Ideal para: Fluxos de trabalho paralelos, interrupções urgentes, colaboração em equipe.

Quando você tiver várias alterações concluídas, use /opsx:bulk-archive:

```
You: /opsx:bulk-archive

AI:  Found 3 completed changes:
     - add-dark-mode (all tasks done)
     - fix-login-redirect (all tasks done)
     - update-footer (all tasks done)

     Checking for spec conflicts...
     ⚠ add-dark-mode and update-footer both touch specs/ui/

     Inspecting codebase to resolve...
     Both changes are implemented. Will apply in chronological order.

     Archive all 3 changes?

You: Yes

AI:  ✓ Archived add-dark-mode
     ✓ Archived fix-login-redirect
     ✓ Archived update-footer
     Specs merged in order: add-dark-mode → update-footer
```

O recurso de arquivamento em lote detecta quando várias alterações afetam as mesmas especificações e resolve conflitos verificando o que foi efetivamente implementado.



## passo a passo - Concluindo uma alteração

Fluxo de conclusão recomendado:

```
/opsx:apply ──► /opsx:verify ──► /opsx:archive
                    │                 │
              validates          prompts to sync
              implementation     if needed
```

Confira seu trabalho:

```
You: /opsx:verify

AI:  Verifying add-auth...

     COMPLETENESS
     ✓ All 12 tasks in tasks.md are checked
     ✓ All requirements in specs have corresponding code
     ⚠ Scenario "Session timeout after inactivity" not tested

     CORRECTNESS
     ✓ Implementation matches spec intent
     ✓ Edge cases from scenarios are handled
     ✓ Error states match spec definitions

     COHERENCE
     ✓ Design decisions reflected in code structure
     ✓ Naming conventions consistent with design.md
     ⚠ Design mentions "event-driven" but implementation uses polling

     SUMMARY
     ─────────────────────────────
     Critical issues: 0
     Warnings: 2
     Ready to archive: Yes (with warnings)

     Recommendations:
     1. Add test for session timeout scenario
     2. Consider refactoring to event-driven as designed, or update design.md
```

O que verifica:

Dimensão	O que isso valida
Completude	Todas as tarefas concluídas, todos os requisitos implementados, cenários cobertos.
Correção	A implementação está de acordo com a especificação, com tratamento adequado aos casos extremos.
Coerência	Decisões de design refletidas no código, padrões consistentes

A verificação não bloqueará o arquivo, mas revelará problemas que você talvez queira resolver primeiro.

Arquivo: Finalizar a alteração

/opsx:archive    Conclui a alteração e a move para o arquivo:

```
You: /opsx:archive

AI:  Archiving add-auth...

     Artifact status:
     ✓ proposal.md exists
     ✓ specs/ exists
     ✓ design.md exists
     ✓ tasks.md exists (12/12 tasks complete)

     Delta specs: Not yet synced to main
     → Would you like to sync now?

You: Yes

AI:  ✓ Synced specs to openspec/specs/auth/spec.md
     ✓ Moved to openspec/changes/archive/2025-01-24-add-auth/

     Change archived successfully.
```

O recurso de arquivamento exibirá um aviso caso as especificações não estejam sincronizadas. Ele não bloqueará o processo em tarefas incompletas, mas exibirá um alerta.

## Quando usar cada um deles

/opsx:ffvs/opsx:continue
Situação	Usar
Requisitos claros, prontos para construir	/opsx:ff
Explorando, quero revisar cada etapa.	/opsx:continue
Deseja-se aprimorar a proposta antes das especificações?	/opsx:continue
Pressão do tempo, necessidade de agir rapidamente	/opsx:ff
Mudança complexa, desejo de controle	/opsx:continue
Regra geral: Se você puder descrever o escopo completo antecipadamente, use /opsx:ff. Se você estiver descobrindo conforme avança, use /opsx:continue.

Quando atualizar versus começar do zero
Uma pergunta frequente: quando é aceitável atualizar uma alteração existente e quando se deve iniciar uma nova?

Atualize a alteração existente quando:

Mesma intenção, execução refinada.
O escopo se restringe (MVP primeiro, o resto depois)
Correções orientadas pelo aprendizado (o código-fonte não é o que você esperava)
Ajustes de design com base em descobertas de implementação.
Inicie uma nova alteração quando:

A intenção mudou fundamentalmente.
O escopo se expandiu para um trabalho completamente diferente.
A alteração original pode ser marcada como "concluída" de forma independente.
Os patches confundiriam em vez de esclarecer.

```
                     ┌─────────────────────────────────────┐
                     │     Is this the same work?          │
                     └──────────────┬──────────────────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
          Same intent?      >50% overlap?      Can original
          Same problem?     Same scope?        be "done" without
                 │                  │          these changes?
                 │                  │                  │
        ┌────────┴────────┐  ┌──────┴──────┐   ┌───────┴───────┐
        │                 │  │             │   │               │
       YES               NO YES           NO  NO              YES
        │                 │  │             │   │               │
        ▼                         ▼  ▼                   ▼    ▼                     ▼
      UPDATE            NEW  UPDATE       NEW  UPDATE          NEW
```    
    
## Melhores práticas

Mantenha o foco nas mudanças.
Uma unidade lógica de trabalho por alteração. Se você estiver fazendo "adicionar o recurso X e também refatorar Y", considere duas alterações separadas.

Por que isso é importante:

Mais fácil de revisar e compreender.
Histórico de arquivos mais limpo
Pode ser enviado separadamente.
Reversão mais simples, se necessário.
Usar `/opsx:explore` para requisitos pouco claros
Antes de se comprometer com uma mudança, explore o contexto do problema:

```
You: /opsx:explore

AI:  What would you like to explore?

You: How should we handle rate limiting for our API?

AI:  Let me investigate your current setup and options...
     [Researches codebase, considers patterns]

     I see three approaches we could take:
     1. Middleware-based (simple, per-endpoint)
     2. Redis-backed (scalable, shared state)
     3. Token bucket per user (fair, complex)

     Your current stack suggests #1 or #2. What's your scale?

```

A exploração esclarece o pensamento antes de se criarem artefatos.

Verifique antes de arquivar.

Utilizado `/opsx:verify` para verificar se a implementação corresponde aos artefatos:

```
You: /opsx:verify

AI:  Verifying add-dark-mode...

     ✓ All tasks in tasks.md are checked
     ✓ Requirements in specs have corresponding code
     ✓ Design decisions are reflected in implementation

     Ready to archive!
```

Detecta incompatibilidades antes de você finalizar a alteração.

Mudanças de nome claramente
Bons nomes são `openspec list` úteis:

Good:                          Avoid:
add-dark-mode                  feature-1
fix-login-redirect             update
optimize-product-query         changes
implement-2fa                  wip


## Guia rápido de comandos

```
Comando			Propósito					Quando usar
/opsx:propose		Criar artefatos de mudança e planejamento	Caminho padrão rápido ( coreperfil)
/opsx:explore		Analise as ideias				Requisitos pouco claros, investigação
/opsx:new		Inicie um plano de mudança			Modo expandido, controle explícito de artefatos
/opsx:continue		Criar o próximo artefato			Modo expandido, criação de artefatos passo a passo
/opsx:ff		Criar todos os artefatos de planejamento	Modo expandido, visão clara
/opsx:apply		Executar tarefas				Pronto para escrever código?
/opsx:verify		Validar implementação				Modo expandido, antes do arquivamento
/opsx:sync		Mesclar especificações delta			Modo expandido, opcional
/opsx:archive		Conclua a alteração				Todo o trabalho está concluído.
/opsx:bulk-archive	Arquivar várias alterações			Modo expandido, trabalho paralelo
```

## Exemplo de comandos setup

### Interactive initialization
openspec init

### Initialize in a specific directory
openspec init ./my-project

### Non-interactive: configure for Claude and Cursor
openspec init --tools claude,cursor

### Configure for all supported tools
openspec init --tools all

### Override profile for this run
openspec init --profile core

### Skip prompts and auto-cleanup legacy files
openspec init --force


## Use o CLI para verificar suas alterações

**List active changes**

openspec list

**View change details**

openspec show add-dark-mode

**Validate spec formatting**

openspec validate add-dark-mode

**Interactive dashboard**

openspec view          
