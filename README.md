# Central TI — estudo de caso

Central de chamados de TI que desenvolvi para uso interno: as plataformas da empresa abrem chamados por
API e a equipe de tecnologia recebe, distribui, conversa com o solicitante e acompanha tudo em uma única
tela, em tempo real.

> O código-fonte é privado. Este repositório mostra o projeto, as decisões técnicas e os desafios.
> **Todas as telas usam dados fictícios** gerados em um ambiente local de demonstração.

![Dashboard](prints/02-dashboard.png)

---

## O problema

Pedidos para a TI (bugs, suporte, melhorias, incidentes, ideias) chegavam espalhados por vários sistemas,
sem um lugar único para registrar, priorizar e acompanhar. Faltava rastreabilidade e o solicitante não
sabia o andamento do pedido.

## A solução

- **Chamados completos:** status, prioridade, responsável, previsão de entrega, anexos e histórico imutável.
- **Integração por API:** cada sistema da empresa abre chamados, troca mensagens e recebe avisos
  (webhooks assinados) sobre o andamento.
- **Kanban com etapas configuráveis**, sem quebrar os relatórios nem os contratos com os sistemas.
- **Formulários dinâmicos:** a Central define as perguntas do formulário de abertura, e todos os sistemas
  passam a exibi-lo sem precisar de deploy.
- **Tempo real:** chat, listas e Kanban se atualizam sozinhos, com aviso de "digitando…", sons e
  notificações do sistema operacional.
- **Suporte remoto integrado:** o acesso remoto à máquina do usuário chega ao técnico cifrado de ponta a
  ponta, sem ninguém precisar digitar ou copiar senha.
- **Perfis e permissões** (administrador, gestor, técnico), dashboard, relatórios e exportação CSV.

## Arquitetura

```mermaid
flowchart LR
    subgraph Sistemas da empresa
        A[Sistema A]
        B[Sistema B]
        C[Sistema C]
    end
    subgraph Estação do usuário
        AG[Agente local<br/>de suporte remoto]
    end
    A & B & C -- "API com chave por sistema" --> API
    API -- "webhooks assinados (HMAC)" --> A & B & C
    AG -- "acesso remoto cifrado (RSA-OAEP)" --> A
    subgraph Central TI
        FE[Frontend React<br/>servido por nginx]
        API[API FastAPI]
        DB[(PostgreSQL)]
        W[Worker de webhooks]
    end
    FE -- "REST + SSE" --> API
    API <--> DB
    DB -- "LISTEN/NOTIFY" --> API
    API --> W
```

| Camada | Tecnologias |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), TanStack Query, React Hook Form + Zod, Recharts |
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, Pydantic v2, Alembic, Argon2id |
| Banco | PostgreSQL 16 |
| Infra | Docker (Compose e Swarm), nginx |
| Qualidade | pytest, Vitest, smoke test ponta a ponta, Pull Requests revisados |

## Telas

| | |
|---|---|
| ![Lista de chamados](prints/03-chamados-lista.png) | ![Kanban](prints/04-chamados-kanban.png) |
| **Lista de chamados** com filtros e busca | **Kanban** com arrastar e soltar e etapas configuráveis |
| ![Detalhe do chamado](prints/05-chamado-detalhe-chat.png) | ![Relatórios](prints/06-relatorios.png) |
| **Detalhe do chamado**: conversa com o solicitante, notas internas e "digitando…" | **Relatórios** por período, técnico e sistema |
| ![Etapas](prints/07-config-etapas.png) | ![Formulários](prints/08-config-formularios.png) |
| **Etapas do Kanban** (nome, cor, ordem) | **Biblioteca de formulários** atribuídos a cada sistema |

## Decisões técnicas e por quê

**Tempo real com SSE + `LISTEN/NOTIFY` do PostgreSQL.** Os eventos são publicados *dentro da transação*:
só saem se o commit confirmar, e funcionam com vários processos da API sem precisar de Redis ou de um
broker. O evento leva só o número do chamado; o navegador busca os dados pela API normal, que aplica as
permissões de sempre. O polling ficou apenas como rede de segurança, caso a conexão caia.

**Status separado de etapa.** As etapas do Kanban são uma camada visual que cada equipe ajusta à vontade.
O status continua sendo a referência para regras de transição, relatórios, integrações e webhooks, então
mudar o quadro nunca quebra um sistema integrado.

**Formulários versionados.** A Central é dona da definição do formulário (com lógica condicional, vários
tipos de pergunta e validação no servidor). As respostas ficam gravadas com o rótulo da época, e o
histórico não muda quando o formulário muda.

**Sessão que não se renova sozinha.** Consultas automáticas (sino, tempo real) são marcadas como "segundo
plano" e não renovam a sessão. Sem isso, uma aba esquecida aberta nunca expiraria por inatividade.

**Alertas sem barulho duplicado.** Com várias abas abertas, só uma toca o som (Web Locks + localStorage).
Quem abriu o chamado não é avisado, e as notificações vão apenas para o responsável.

## Segurança

- Senhas com **Argon2id**, sessões revogáveis no servidor, **proteção CSRF** e limite de tentativas de login.
- **Webhooks assinados** e protegidos contra **SSRF**: a URL só aceita IPs públicos e é validada ao salvar e
  de novo no envio (contra *DNS rebinding*), sem seguir redirects.
- **Acesso remoto cifrado ponta a ponta** com RSA-OAEP SHA-256: o agente na estação cifra os dados de
  acesso com a chave pública; só o backend decifra. A senha nunca aparece em logs, webhooks nem no histórico.
- Segredos mostrados uma única vez, chaves de API por sistema, idempotência na abertura de chamados e
  travas de banco (`FOR UPDATE`) contra condições de corrida.
- Uma auditoria completa após as primeiras integrações gerou dezenas de testes novos.

## Desafios

**Instalador que só falhava em máquina limpa.** O instalador do suporte remoto funcionava no meu PC de
teste, mas quebrava em estações novas. Na máquina limpa, o serviço do Windows ainda estava sendo criado
quando o script tentava configurá-lo, e o cmdlet usava um estado em cache. Reescrevi essa etapa usando
só `sc.exe`, com novas tentativas, espera até o serviço estabilizar, tratamento de instalação pela metade
e log detalhado. Isso ficou coberto por 29 verificações automatizadas, incluindo a simulação da corrida.

**"Tempo real" que parecia polling.** A primeira versão consultava a API a cada 5 s, e não dava para notar
diferença. Com o SSE conectado, o polling passou a rodar só a cada 60 s; ele só volta ao intervalo curto
se a conexão cair, e um indicador "Ao vivo / Reconectando…" mostra o estado.

## Como o trabalho foi feito

- Funcionalidades em branches `feat/*` e `fix/*`, com Pull Request revisado antes da `main`.
- Migrações de banco versionadas (Alembic), uma por mudança de esquema.
- Testes automatizados no backend e no frontend a cada mudança, além de um smoke test que percorre os
  fluxos de aceitação ponta a ponta.
- Os prints deste repositório foram gerados por um script que sobe o sistema localmente, preenche com
  dados fictícios e captura as telas automaticamente.
