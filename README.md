<div align="center">

# 🛡️ Sentinel v2.0

**Plataforma de auditoria de segurança de aplicações (ASPM) que mapeia, testa e explica vulnerabilidades com apoio de IA.**

🏆 **Prêmio Projeto Destaque UniCEUB 2026.2 — categoria Inovação Tecnológica**

<img src="assets/login.png" alt="Tela de login do Sentinel" width="640" />

</div>

> 🔒 **Repositório de vitrine.** O código-fonte do Sentinel é privado, porque a solução está sendo preparada para uso comercial. Aqui estão a ideia, a arquitetura e os resultados. Uma demonstração pode ser combinada pelo meu perfil do GitHub.

---

## O problema

Pequenas equipes técnicas e gestores raramente têm um time de segurança dedicado. Ferramentas de pentest como Nmap e Metasploit são poderosas, mas exigem conhecimento especializado, geram saídas difíceis de ler e costumam ser bloqueadas por antivírus e firewalls nos computadores dos clientes.

## A proposta

O Sentinel junta essas ferramentas em um fluxo automático e entrega um relatório que qualquer pessoa da equipe consegue entender: o que foi encontrado, como seria explorado, qual a causa e como corrigir.

---

## Como funciona

```mermaid
flowchart LR
    A[Alvo: IP, vários IPs ou rede /24] --> B[Reconhecimento<br/>Nmap + Playwright]
    B --> C[Anonimização<br/>hosts, e-mails e credenciais viram marcadores]
    C --> D[Análise por IA<br/>agente Claude]
    D --> E[Auditoria ativa<br/>Web, IDOR e Metasploit]
    E --> F[Relatório + Índice de Risco 0 a 10]
    F --> G[Histórico, gráficos de evolução<br/>e status de correção]
```

1. **Reconhecimento:** varredura de hosts, portas e serviços e navegação automática em aplicações SPA, capturando as rotas de API.
2. **Análise por IA com privacidade:** antes de qualquer envio, IPs, domínios, URLs, e-mails e credenciais são trocados por marcadores. O mapa real fica só na máquina do cliente. Se a IA estiver indisponível, regras determinísticas assumem e a varredura continua.
3. **Auditoria ativa:** testes de SQL Injection, XSS, Command Injection, NoSQL Injection e IDOR (Black Box e Grey Box autenticado), além de módulos auxiliares de varredura do Metasploit para SSH, SMB e FTP, sem exploits, payloads ou ações destrutivas.
4. **Relatório:** para cada achado, o sistema mostra *como invadiu*, *causa raiz* e *recomendação de mitigação* alinhada ao OWASP Top 10, com captura de tela como evidência.

---

## Arquitetura

```mermaid
flowchart TB
    subgraph Clientes
        W[Frontend Web<br/>HTML, CSS e JS]
        M[App Android<br/>Capacitor]
    end
    W --> API
    M --> API
    API[API REST<br/>FastAPI + JWT + RBAC] --> Q[Fila<br/>Celery + Redis]
    Q --> WK[Worker de varredura]
    WK --> NM[Nmap]
    WK --> PW[Playwright]
    WK --> MSF[Metasploit RPC<br/>em contêiner]
    WK --> IA[Agente de IA<br/>dados anonimizados]
    API --> DB[(PostgreSQL / SQLite)]
    API -.sincronização.-> FS[(Cloud Firestore)]
```

| Camada | Tecnologia |
| :--- | :--- |
| Backend e API | Python, FastAPI, SQLAlchemy, Pydantic |
| Processamento assíncrono | Celery + Redis, com logs em tempo real por Pub/Sub |
| Segurança ofensiva | Nmap, Playwright (Chromium headless), Metasploit Framework via RPC |
| Inteligência artificial | Agente Claude (Anthropic) com anonimização prévia e fallback determinístico |
| Autenticação | JWT, bcrypt, RBAC (admin, operador, auditor), login com Google via Firebase |
| Dados | PostgreSQL, SQLite no modo desktop, Cloud Firestore para sincronização |
| Entrega | Docker e Docker Compose, executável desktop com instalador, app Android |

---

## Decisões técnicas que valem destacar

- **Metasploit e agente de relatório em contêineres:** antivírus e firewalls bloqueavam o Metasploit nos PCs dos clientes. Isolar essas peças em Docker resolveu o bloqueio e deixou a instalação repetível.
- **Privacidade antes da IA:** o modelo de linguagem nunca recebe o endereço real de um alvo. Isso permite usar IA em auditorias de clientes sem expor a infraestrutura deles.
- **Dois modos de execução:** stack completa em Docker (Postgres, Redis e Celery) para servidor, e um modo desktop leve com SQLite e barramento de eventos em memória, para rodar em uma única máquina.
- **Varreduras desacopladas da API:** testes que levam minutos rodam em fila, então a interface continua respondendo e os workers podem escalar.
- **Isolamento por usuário:** toda consulta filtra pelo usuário autenticado, evitando vazamento de dados entre contas.

---

## Resultados

- 🏆 **Prêmio Projeto Destaque do UniCEUB (2026.2)** na categoria Inovação Tecnológica.
- ✅ **122 testes automatizados** cobrindo autenticação, sessão, RBAC, multitenancy, motor de risco, fuzzers, scanner de IDOR, anonimização de relatórios e configuração Docker. A suíte foi integrada ao Qase para acompanhar as execuções.
- 📱 **App Android** de acompanhamento executivo, preparado para teste fechado na Google Play.
- 🖥️ **Interface web completa:** dashboard, novo scan com progresso em tempo real, histórico com filtros, grupos de auditorias, gráficos de evolução do risco, modo técnico e modo executivo, tema claro e escuro.

---

## Meu papel

Fui responsável pelas **integrações com as ferramentas de pentest** (Nmap, Metasploit e o fluxo de auditoria ativa) e pelo **motor de análise de resultados**, que transforma a saída bruta das ferramentas em achados classificados e relatórios para equipes técnicas e para a gestão. Também fiz a **conteinerização do Metasploit e do agente de relatório**, meu primeiro projeto com Docker.

## Equipe

Projeto Integrador IV de Ciência da Computação do UniCEUB, desenvolvido por Eduardo Conti, Eduardo Eurico, Izabelle Nabarrete, Roger e Yago.

---

## Uso ético

O Sentinel foi pensado para auditar apenas sistemas próprios ou com autorização expressa do responsável. Os requisitos do projeto preveem o aceite de um termo de autorização sobre o alvo antes de cada varredura.

<div align="center">

Feito por [Eduardo Eurico](https://github.com/EduardoEurico)

</div>
