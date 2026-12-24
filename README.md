<div align="center">

# 🛡️ Sentinel v2.0

### Plataforma de auditoria de segurança de aplicações (ASPM) com análise assistida por IA

**Encontrar uma porta aberta é fácil. Provar que ela é explorável é o que importa.**

🏆 **Prêmio Projeto Destaque UniCEUB 2026.2 — categoria Inovação Tecnológica**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?logo=celery&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-RPC-black)
![Claude](https://img.shields.io/badge/IA-Claude-D97757?logo=anthropic&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/01-landing.jpg" alt="Página inicial do Sentinel" width="900" />

</div>

> 🔒 **Repositório de vitrine.** O código-fonte do Sentinel é privado, porque a solução está sendo preparada para uso comercial. Aqui estão a ideia, a arquitetura, as telas e os resultados. Uma demonstração ao vivo pode ser combinada pelo meu perfil do GitHub.

---

## Sumário

- [O problema](#o-problema)
- [A proposta](#a-proposta)
- [Telas](#telas)
- [Como uma auditoria funciona](#como-uma-auditoria-funciona)
- [Arquitetura](#arquitetura)
- [Segurança e privacidade do próprio sistema](#segurança-e-privacidade-do-próprio-sistema)
- [Decisões técnicas](#decisões-técnicas)
- [Qualidade e testes](#qualidade-e-testes)
- [Resultados](#resultados)
- [Meu papel](#meu-papel)
- [Equipe](#equipe)
- [Uso ético](#uso-ético)

---

## O problema

Pequenas e médias empresas raramente têm um time de segurança dedicado. As ferramentas que existem para isso têm três problemas:

1. **Exigem especialista.** Nmap, Metasploit e fuzzers são poderosos, mas cada um tem sua sintaxe e sua saída, e juntar tudo é trabalho manual.
2. **Geram ruído.** Um scanner comum lista portas abertas e versões, mas não diz se aquilo é realmente explorável. O resultado é um relatório inflado de falsos positivos.
3. **São bloqueadas no cliente.** Antivírus e firewalls costumam barrar ferramentas de pentest nas máquinas de quem precisa da auditoria.

## A proposta

O Sentinel junta reconhecimento, análise por IA e testes ativos em um único fluxo automático, e classifica cada achado pela **evidência obtida**: exploração confirmada, apenas enumeração ou falso positivo. O resultado é um relatório que tanto a equipe técnica quanto a gestão conseguem usar:

- **Para quem corrige:** como a falha foi explorada, a causa raiz, o payload usado e a recomendação de correção alinhada ao OWASP Top 10.
- **Para quem gerencia:** índice de risco de 0 a 10, evolução da postura de segurança ao longo do tempo e status de correção de cada falha.

---

## Telas

### Visão geral (modo técnico e modo executivo)

O mesmo painel muda o tom conforme quem está olhando: o modo técnico fala em vulnerabilidades e CVSS, o executivo fala em risco para o negócio.

| Modo técnico | Modo executivo |
| :---: | :---: |
| <img src="assets/03-dashboard-tecnico.jpg" alt="Dashboard em modo técnico" /> | <img src="assets/04-dashboard-executivo.jpg" alt="Dashboard em modo executivo" /> |

### Nova varredura e acompanhamento em tempo real

O operador escolhe entre IP único ou rede inteira e pode informar credenciais para um teste autenticado (Grey Box). Depois acompanha cada fase da varredura com logs ao vivo.

| Configurar o alvo | Varredura em andamento |
| :---: | :---: |
| <img src="assets/05-novo-scan.jpg" alt="Tela de novo scan" /> | <img src="assets/06-varredura-ao-vivo.jpg" alt="Progresso da varredura em tempo real" /> |

### Relatório e detalhe da vulnerabilidade

Cada auditoria gera um relatório com índice de risco, resumo por severidade e a lista de achados. O detalhe mostra a descrição, a evidência real da ferramenta e a recomendação de mitigação, com edição do status de correção.

| Relatório final | Detalhe da vulnerabilidade |
| :---: | :---: |
| <img src="assets/07-relatorio-final.jpg" alt="Relatório final da auditoria" /> | <img src="assets/08-detalhe-vulnerabilidade.jpg" alt="Detalhe de uma vulnerabilidade" /> |

### Insights e evolução do risco

| Insights e tendência | Evolução de um alvo |
| :---: | :---: |
| <img src="assets/09-insights.jpg" alt="Tela de insights com gráficos" /> | <img src="assets/10-evolucao.jpg" alt="Evolução do risco de um alvo" /> |

### Acesso

<div align="center">
<img src="assets/02-login.jpg" alt="Tela de login do Sentinel" width="700" />
</div>

Login por e-mail e senha ou com Google, sessão com expiração por inatividade e tema claro e escuro.

---

## Como uma auditoria funciona

```mermaid
flowchart LR
    A[Alvo<br/>IP, vários IPs ou rede /24] --> B[1. Reconhecimento<br/>hosts, portas, serviços e versões]
    B --> C[2. Análise por IA<br/>dados anonimizados]
    C --> D[3. Checkpoint<br/>escopo autorizado]
    D --> E[4. Auditoria ativa<br/>Web, API, IDOR e infraestrutura]
    E --> F[Classificação por evidência]
    F --> G[Relatório + Índice de Risco]
```

### 1. Reconhecimento e descoberta de superfície

O Sentinel aceita um IP, vários IPs ou uma rede inteira. Em rede, primeiro descobre quais hosts estão ativos e depois varre cada um. Para aplicações web modernas (SPAs em React ou Vue), um navegador automatizado navega pelas páginas e intercepta as chamadas de API, mapeando rotas que um scanner tradicional não enxergaria.

<div align="center">
<img src="assets/11-reconhecimento.jpg" alt="Diagrama do reconhecimento e mapeamento de superfície" width="700" />
</div>

### 2. Motor cognitivo com IA

Para cada host, um agente de IA recebe os serviços e versões encontrados e devolve uma análise estruturada: gravidade, ameaça, vetor de ataque recomendado para a fase seguinte e o impacto no negócio caso aquele host seja comprometido.

- **Privacidade primeiro:** IPs, domínios, URLs, e-mails e credenciais são trocados por marcadores antes do envio. O mapa real fica só na máquina de quem roda a auditoria.
- **Regras que a IA não pode quebrar:** serviços sabidamente perigosos, como SMB e RPC em ambiente Windows, nunca são classificados como risco baixo.
- **Resiliência:** se a IA estiver fora do ar, demorar demais ou responder algo inválido, regras determinísticas assumem e a auditoria continua.

### 3. Checkpoint de escopo

Antes da fase ativa, o operador confirma o que será testado: web, infraestrutura, os dois, ou uma varredura autenticada. A interface web dispara a fase ativa automaticamente para quem já declarou ter autorização, e isso pode ser desligado por configuração.

### 4. Auditoria ativa

<div align="center">
<img src="assets/12-auditoria-ativa.jpg" alt="Diagrama da auditoria ativa com injeção de payloads" width="700" />
</div>

| Módulo | O que faz |
| :--- | :--- |
| **Spider web** | Rastreia a aplicação dentro do domínio autorizado, sem sair do escopo. |
| **Fuzzer de formulários** | Testa campos contra SQL Injection, XSS e Command Injection e guarda uma captura de tela como prova quando encontra falha. |
| **Fuzzer de API (NoSQL)** | Intercepta requisições JSON reais da aplicação e testa operadores maliciosos de MongoDB, detectando bypass de autenticação e vazamento de dados. |
| **Sessão Grey Box** | Faz login automático na aplicação com uma conta comum e reaproveita a sessão nos testes seguintes. |
| **Scanner de IDOR** | Com a sessão de usuário comum, tenta acessar rotas administrativas e sensíveis. Se conseguir, a falha é confirmada com captura de tela. |
| **Infraestrutura (Metasploit)** | Mapeia cada porta aberta para módulos auxiliares de verificação (FTP, SSH, SMB, bancos de dados, RDP e outros). Os testes de credenciais fracas ficam desligados no modo seguro, que é o padrão. |

<div align="center">
<img src="assets/13-metasploit.jpg" alt="Fluxo da auditoria de infraestrutura com Metasploit" width="700" />
</div>

<details>
<summary><b>Exemplo de saída do fuzzer</b></summary>
<br/>
<img src="assets/14-fuzzer.jpg" alt="Saída do fuzzer testando payloads" width="700" />
</details>

### Índice de risco

Cada auditoria recebe uma nota de 0 a 10, calculada pela quantidade de achados de cada severidade, com peso maior para os críticos. A interface usa a nota para mostrar risco baixo (verde), moderado (amarelo) ou elevado (vermelho), e guarda o histórico para mostrar se a empresa está melhorando.

---

## Arquitetura

```mermaid
flowchart TB
    subgraph Clientes
        W[Frontend Web<br/>HTML, CSS e JS]
        M[App Android<br/>Capacitor]
        D[Executável Desktop<br/>com instalador]
    end
    W --> API
    M --> API
    D --> API
    API[API REST<br/>FastAPI + JWT + RBAC] --> Q[Fila de tarefas<br/>Celery + Redis]
    Q --> WK[Worker de varredura]
    WK --> NM[Nmap]
    WK --> PW[Playwright<br/>Chromium headless]
    WK --> MSF[Metasploit RPC<br/>em contêiner]
    WK --> IA[Agente de IA<br/>dados anonimizados]
    WK -. logs ao vivo .-> PS[Redis Pub/Sub]
    PS -.-> W
    API --> DB[(PostgreSQL)]
    API -. sincronização .-> FS[(Cloud Firestore)]
```

| Camada | Tecnologia |
| :--- | :--- |
| Backend e API | Python, FastAPI, SQLAlchemy, Pydantic |
| Processamento assíncrono | Celery + Redis, com streaming de logs por Pub/Sub |
| Reconhecimento e testes | Nmap, Playwright (Chromium headless), Metasploit Framework via RPC |
| Inteligência artificial | Agente Claude (Anthropic), com anonimização prévia e fallback determinístico |
| Autenticação | JWT, bcrypt, RBAC (admin, operador e auditor), login com Google via Firebase |
| Dados | PostgreSQL 15, SQLite no modo desktop e Cloud Firestore para sincronização |
| Entrega | Docker Compose para servidor, executável desktop com instalador e app Android |

### Três formas de rodar

| Modo | Para quê | Como |
| :--- | :--- | :--- |
| **Servidor (Docker)** | Uso em equipe ou SaaS | API, worker, PostgreSQL, Redis e Metasploit em contêineres, com um único comando |
| **Desktop** | Auditoria em uma máquina só | Executável com SQLite e barramento de eventos em memória no lugar de Redis e Celery |
| **Mobile** | Acompanhamento executivo | App Android com login, painel e histórico, sem disparar varreduras |

---

## Segurança e privacidade do próprio sistema

Uma ferramenta de segurança precisa ser segura. Algumas das regras aplicadas:

- **Isolamento entre contas:** toda consulta filtra pelo usuário autenticado. Tentar abrir a auditoria de outra pessoa retorna "não encontrado", sem revelar que o registro existe.
- **Controle de acesso por papel:** novos usuários entram com o menor privilégio. Só administradores veem todas as auditorias e mudam papéis.
- **Sessão:** tokens JWT com validade curta, expiração após inatividade e limite de tentativas de login.
- **Senhas:** guardadas com bcrypt.
- **Exclusão consistente:** apagar uma auditoria remove em cascata todas as vulnerabilidades e métricas ligadas a ela.
- **IA sem dados reais:** nenhum endereço, domínio ou credencial do cliente sai da máquina.

---

## Decisões técnicas

| Decisão | Alternativa considerada | Por que escolhemos |
| :--- | :--- | :--- |
| **Navegador headless (Playwright)** | Scraping estático | Só um navegador real enxerga as rotas de uma SPA e as chamadas de API feitas em tempo de execução. |
| **Fila assíncrona (Celery + Redis)** | Rodar a varredura dentro da requisição | Varreduras levam minutos. Com fila, a interface continua respondendo e os workers escalam. |
| **FastAPI** | Framework síncrono tradicional | Alto desempenho com async, validação automática com Pydantic e integração fácil com bibliotecas de segurança. |
| **Metasploit e agente de relatório em Docker** | Instalar direto no sistema do cliente | Antivírus e firewalls bloqueavam o Metasploit. Em contêiner a instalação é isolada e repetível. |
| **Anonimização antes da IA** | Enviar os dados brutos | Permite usar IA em auditorias reais sem expor a infraestrutura do cliente. |
| **Classificação por evidência** | Listar tudo o que o scanner encontrou | Reduz falsos positivos e deixa o relatório confiável. |

---

## Qualidade e testes

- **122 testes automatizados** cobrindo autenticação, segurança de sessão, RBAC, isolamento entre contas, exclusão em cascata, motor de risco, classificação de achados, fuzzers, scanner de IDOR, anonimização de relatórios, análise por IA e configuração Docker.
- Execuções integradas ao **Qase**, com relatório de cada rodada da suíte.
- Roteiro de testes e escopo de cenários documentados.

---

## Resultados

- 🏆 **Prêmio Projeto Destaque do UniCEUB (2026.2)** na categoria Inovação Tecnológica.
- ✅ Plataforma completa: reconhecimento, IA, auditoria ativa, relatórios, histórico, grupos de auditorias, gráficos de evolução e status de correção.
- 🖥️ Três formas de entrega: servidor em Docker, executável desktop e app Android preparado para teste fechado na Google Play.
- 🧪 Suíte de 122 testes automatizados.

---

## Meu papel

Fui responsável pelas **integrações com as ferramentas de pentest** (Nmap, Metasploit e o fluxo de auditoria ativa) e pelo **motor de análise de resultados**, que transforma a saída bruta das ferramentas em achados classificados e relatórios para equipes técnicas e para a gestão. Também fiz a **conteinerização do Metasploit e do agente que monta o relatório**, para contornar o bloqueio de antivírus e firewalls nas máquinas dos clientes.

## Equipe

Projeto Integrador IV de Ciência da Computação do UniCEUB, desenvolvido por Eduardo Conti, Eduardo Eurico, Izabelle Nabarrete, Roger e Yago.

---

## Uso ético

O Sentinel foi feito para auditar apenas sistemas próprios ou com autorização expressa do responsável. O modo seguro, ativo por padrão, desliga os testes de força bruta e os fuzzers que enviam dados.

<div align="center">

Feito por [Eduardo Eurico](https://github.com/EduardoEurico)

</div>
