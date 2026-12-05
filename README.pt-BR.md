# SOC CORE

> **O SOC CORE se adapta ao ecossistema de segurança da empresa, e não o contrário.**

O **SOC CORE** é uma plataforma de segurança da informação e de engenharia, focada em reunir **telemetria de segurança, correlação de eventos, enriquecimento com inteligência de ameaças, automação, análise assistida por IA e resposta a incidentes** por meio de uma arquitetura adaptável de integração.

Este repositório é a **documentação técnica pública e portfólio de engenharia** do SOC CORE. Ele intencionalmente não contém código-fonte de produção, credenciais, segredos operacionais, dados de clientes, detalhes internos de rede ou configurações sensíveis.

[English](README.md)

**Site oficial:** [https://soc-core.com/](https://soc-core.com/)

Conheça a plataforma SOC CORE e suas funcionalidades em nosso site oficial.

---

**SOC CORE — Plataforma Integrada de Operações de Cibersegurança.** Plataforma orientada à integração para operações de segurança, priorização de riscos, inteligência de ameaças, análise assistida por IA local e resposta controlada a incidentes. Microsoft Defender é hoje a integração de resposta mais documentada; a neutralidade de fabricante é uma diretriz arquitetural, não uma afirmação de homologação universal. Módulos complementares ampliam as ferramentas existentes, sem alegar equivalência integral a produtos especializados.

[Matriz de funcionalidades e validação](docs/CAPABILITIES.md) · [Arquitetura SOC CORE IA](docs/SOC-CORE-AI.md) · [Termos da documentação pública](TERMS.md)

## Arquitetura conceitual

```mermaid
flowchart LR
    A[Fontes de segurança autorizadas] --> I[Integração]
    I --> N[Normalização]
    N --> C[Correlação e enriquecimento]
    C --> R[Priorização de risco]
    R --> AI[IA consultiva]
    AI --> H[Revisão humana]
    R --> P[Políticas determinísticas e autorização]
    P --> S[Automação controlada]
    R --> D[Visibilidade operacional]
```

Diagrama conceitual, sem topologia real, credenciais ou detalhes de implantação. A IA não possui autoridade independente para executar respostas de impacto.

---

## Por que SOC CORE

Ambientes de segurança raramente dependem de um único fabricante.

### Arquitetura agnóstica de infraestrutura

O SOC CORE foi desenhado com uma abordagem **agnóstica de cloud, fabricante e tecnologia**, permitindo integrações por meio de:

- APIs REST
- Webhooks
- Syslog
- Agentes
- Encaminhamento de logs
- Bancos de dados
- Filas de mensagens
- Arquivos e telemetria
- Outros mecanismos compatíveis de integração

Sempre que uma tecnologia fornecer um mecanismo acessível para consulta, coleta ou encaminhamento de telemetria de segurança, o SOC CORE pode receber uma camada dedicada de integração para **ingerir, normalizar, correlacionar, enriquecer e processar** essas informações.

A viabilidade de integração depende naturalmente dos recursos expostos pela tecnologia de origem, incluindo APIs, autenticação, permissões, licenciamento, qualidade dos dados, conectividade, limites de consumo e demais restrições técnicas.

### Gestão de Vulnerabilidades

O SOC CORE foi projetado para **se adaptar ao ecossistema de Gestão de Vulnerabilidades já existente na organização**. Quando a empresa já possui uma plataforma dedicada de vulnerability management ou scanning, o SOC CORE pode consumir os achados e o contexto disponibilizados por essa tecnologia por meio dos mecanismos de integração suportados, incorporando essas informações aos fluxos de correlação, priorização e operação de segurança.

Quando a organização não dispõe de uma solução dedicada de scanning, o **SOC CORE também possui capacidade integrada de varredura de vulnerabilidades**, permitindo identificar exposições técnicas e utilizar esses achados no mesmo contexto operacional empregado para análise, priorização e resposta.

Dessa forma, a Gestão de Vulnerabilidades pode funcionar tanto como uma **capacidade externa integrada quanto como uma capacidade nativa do SOC CORE**, de acordo com a infraestrutura e o ecossistema de segurança da empresa.

### Gestão de Inventário de Ativos

O **SOC CORE possui capacidade integrada de Gestão de Inventário de Ativos**, criada para consolidar a visibilidade de ativos relevantes para Segurança da Informação a partir de múltiplas fontes autorizadas em uma única visão operacional.

O inventário pode combinar informações provenientes de plataformas de endpoint/segurança e mecanismos de descoberta de rede, correlacionando observações para reduzir duplicidades e preservar a origem de cada evidência.

Entre as capacidades disponíveis estão:

- descoberta e consolidação de ativos a partir de múltiplas fontes;
- correlação de identidades de dispositivos entre integrações suportadas;
- classificação de endpoints, servidores, infraestrutura de rede, appliances de segurança, impressoras, câmeras, dispositivos de voz e outros tipos observados;
- visão operacional baseada na atividade recente dos ativos;
- visibilidade de hostname, endereço IP, MAC, sistema operacional, fabricante e serviços expostos quando disponibilizados pela fonte;
- identificação da origem das informações, permitindo visualizar ativos observados por uma ou mais integrações;
- pesquisa e filtros por tipo de ativo e fonte;
- visão detalhada por ativo, incluindo identificadores e observações recentes;
- exportação em CSV para apoio operacional, relatórios e auditorias;
- identificação de ativos desconhecidos ou com classificação insuficiente para revisão do analista.

A Gestão de Inventário segue a arquitetura integration-first do SOC CORE. As tecnologias existentes podem continuar sendo a fonte autoritativa de seus próprios dados enquanto o SOC CORE atua como uma **camada de correlação, normalização e visibilidade operacional** entre elas.

> A documentação pública descreve somente a capacidade funcional e o comportamento conceitual da Gestão de Inventário. Listas reais de ativos, endereços internos, hostnames, identificadores de dispositivos, regras de correlação e configurações operacionais não são publicados.

### Cloud Security / CASB

O **SOC CORE possui capacidade CASB (Cloud Access Security Broker) integrada**, voltada à descoberta, visibilidade e governança do uso de aplicações e serviços em nuvem dentro do ambiente corporativo.

A capacidade de Cloud Security pode utilizar telemetria proveniente das integrações já disponíveis no ecossistema de segurança para identificar aplicações utilizadas por usuários e dispositivos, normalizar essas informações e incorporá-las ao contexto operacional do SOC CORE.

Entre as capacidades disponíveis estão:

- **Cloud Discovery**, para identificar aplicações e serviços em nuvem observados no ambiente;
- **Shadow IT**, para destacar aplicações ainda não revisadas, não autorizadas ou fora da governança definida pela organização;
- classificação e categorização de aplicações por contexto de uso;
- acompanhamento de usuários, ativos e volume de eventos relacionados às aplicações identificadas;
- avaliação de risco e priorização de aplicações que exigem análise;
- fluxo de governança para aplicações **não revisadas, permitidas, não autorizadas, bloqueadas ou homologadas**;
- manutenção de uma lista corporativa de aplicações homologadas, conforme decisão da própria organização;
- separação entre aplicações relevantes para governança CASB e telemetria puramente técnica de rede, infraestrutura ou protocolos;
- visão de auditoria por período para apoiar revisões recorrentes do uso de aplicações em nuvem.

A arquitetura do CASB segue o mesmo princípio de integração do SOC CORE: **as decisões de governança permanecem sob controle humano e organizacional**. A plataforma identifica, classifica, contextualiza e apresenta as aplicações para revisão, sem substituir a aprovação formal da empresa.

> A documentação pública apresenta somente a capacidade funcional e a arquitetura conceitual do CASB. Regras internas, integrações de produção, listas corporativas, usuários, endereçamento, credenciais e configurações operacionais não são publicados.

### Exposição de Rede e Varredura de Portas

O SOC CORE também oferece **avaliação de exposição de rede por meio de varredura de portas** como parte de suas capacidades de visibilidade de segurança.

Essa capacidade pode ser utilizada para identificar:

- portas TCP/UDP abertas em ativos autorizados;
- serviços de rede expostos pelos hosts;
- exposições de serviços potencialmente desnecessárias ou inesperadas;
- informações que apoiem a validação de ativos e a análise de vulnerabilidades;
- contexto de exposição de rede para investigação de segurança e fluxos de remediação.

Os resultados da varredura de portas complementam a Gestão de Vulnerabilidades ao ajudar o analista a entender **quais serviços estão acessíveis e potencialmente expostos**, adicionando contexto para priorização e remediação.

> A varredura de portas é destinada exclusivamente a ativos e ambientes nos quais a organização possui autorização para realizar avaliações de segurança. A documentação pública do SOC CORE não expõe alvos de produção, endereços internos, comandos de varredura ou configurações operacionais.

### Detecção e Prevenção de Intrusão (IDS/IPS)

O **SOC CORE possui uma capacidade modular de Detecção e Prevenção de Intrusão (IDS/IPS)** criada para analisar telemetria de rede autorizada e incorporar detecções de rede ao mesmo contexto operacional utilizado pelos demais módulos da plataforma.

Entre as capacidades disponíveis estão:

- monitoramento e análise de tráfego de rede a partir de sensores e integrações suportadas;
- detecção de padrões suspeitos ou maliciosos por meio de regras, assinaturas e lógica contextual;
- normalização de alertas de rede para correlação com contexto de ativos, identidade, vulnerabilidades e inteligência de ameaças;
- **modo IDS** para detecção passiva, visibilidade e geração de alertas;
- **modo IPS** para controles preventivos quando a arquitetura de rede, o método de integração e a política da organização permitirem aplicação segura;
- priorização das detecções de rede utilizando criticidade do ativo, exposição e demais contextos de segurança disponíveis no SOC CORE;
- integração das detecções com investigação de incidentes, automação e fluxos operacionais do analista;
- políticas de prevenção auditáveis e controladas pela organização, com supervisão humana para ações de maior impacto.

O IDS/IPS segue a abordagem integration-first do SOC CORE e pode operar como uma capacidade nativa ou integrada de defesa de rede, conforme o ambiente da organização.

> As capacidades de prevenção dependem do posicionamento dos sensores, arquitetura de rede, mecanismos de integração suportados e política de segurança da organização. A documentação pública não expõe regras de produção, assinaturas, topologia interna, endereçamento, políticas de bloqueio ou configurações operacionais.

---

### Active Response — Contenção Automatizada de Ameaças

O SOC CORE possui a capacidade **Active Response**, conectando detecção de intrusão na rede, validação por inteligência de ameaças e aplicação de controles de proteção nos endpoints por meio de um fluxo auditável.

**Fluxo conceitual de resposta:**

```mermaid
flowchart LR
    IDS[Detecção de segurança autorizada] --> TI[Enriquecimento de inteligência]
    TI --> POLICY{Avaliação de risco e segurança}
    POLICY -->|Ação autorizada| MDE[Controle de segurança de endpoint]
    POLICY -->|Requer análise| MON[Revisão humana e preservação de evidências]
    MDE --> AUDIT[Registro de auditoria]
```

- As detecções podem ser enriquecidas com reputação externa e inteligência contextual de ameaças.
- As decisões automatizadas seguem **limiares internos de risco, validações e controles de exclusão**. Os critérios exatos de produção não são publicados.
- Quando suportado e autorizado, indicadores de IP público podem ser aplicados pelo **Microsoft Defender for Endpoint**, respeitando permissões e propagação das políticas.
- Prazo dos indicadores, duplicidades, ações conflitantes, exclusões de endereços privados e listas de exceção seguem políticas internas de resposta.
- Decisões e resultados são registrados para auditoria. Pontuações de inteligência representam risco, não comprovação de comprometimento.
- Indicadores de endpoint não equivalem a bloqueios no perímetro da rede. Ações automáticas exigem validação e autorização organizacional.

### SOAR — Defesa Automatizada contra Força Bruta e Isolamento de Dispositivos

O SOC CORE amplia o Active Response com fluxos de **Security Orchestration, Automation and Response (SOAR)** para dois cenários distintos de contenção:

- **Proteção contra força bruta:** correlaciona falhas recorrentes de autenticação e alertas de segurança, enriquece indicadores elegíveis de IP público com inteligência de ameaças e aplica bloqueio automatizado de indicadores autorizados quando os critérios de confiança e segurança são atendidos. Casos ambíguos ou de baixa confiança seguem para análise humana.
- **Isolamento autônomo de endpoints:** em incidentes que atendem aos critérios configurados de autorização e validação, orquestra o isolamento de dispositivos por meio do **Microsoft Defender for Endpoint (MDE)** para conter possíveis comprometimentos e reduzir o risco de movimentação lateral. A integração contempla rastreabilidade das ações e vínculo auditável entre incidente e chamado, quando suportado.
- **Segurança e governança:** escopo restrito de ativos, validação de identidade do dispositivo, permissões, exceções, prevenção de ações duplicadas, verificação do estado da resposta e registro dos resultados. O isolamento é uma medida de alto impacto, sujeita à política de autorização da organização, supervisão humana e procedimentos de recuperação.
- **Escopo de implantação:** a automação de isolamento foi exercitada em **escopo restrito e autorizado de homologação**; isso não representa isolamento autônomo indiscriminado em toda a infraestrutura nem garante isolamento para todo evento suspeito.

Os controles são distintos: o **bloqueio de indicadores IP** não equivale a um bloqueio em todo o perímetro de rede, enquanto o **isolamento de endpoint** se limita aos dispositivos elegíveis e autorizados. Sinais de detecção e inteligência orientam a análise de risco, mas não comprovam, isoladamente, um comprometimento.

> Esta documentação apresenta apenas as capacidades em alto nível. Gatilhos exatos, limiares de confiança, listas de exceção, identidades dos dispositivos, detalhes de rede, credenciais e playbooks operacionais permanecem privados.

**Evolução de engenharia:** aprimoramento contínuo da integração controlada com gestão de incidentes e análise humana em situações ambíguas; estado de implantação, horários e detalhes internos permanecem privados.

> **Nota de segurança pública:** Não são divulgados IPs de produção, identidades, dados do tenant, credenciais, regras exatas de detecção ou caminhos privados de implantação. Bloqueios automáticos exigem autorização da organização e manutenção criteriosa das exceções.

### SOAR — Proteção de Arquivos por Indicadores SHA-256 (novembro de 2026)

O SOC CORE incorporou um **fluxo de resposta por hash de arquivo**, integrando **Microsoft Defender for Endpoint**, inteligência de ameaças do **VirusTotal** e gestão de incidentes no **DeskManager**.

**Fluxo conceitual:**

```mermaid
flowchart LR
    DET[Alerta de arquivo no Defender] --> HASH[Extração da evidência SHA-256]
    HASH --> TI[Correlação com inteligência de ameaças]
    TI --> GATE{Critérios e escopo autorizados?}
    GATE -->|Elegível| BLOCK[Indicador de bloqueio restrito no Defender]
    GATE -->|Ambíguo| REVIEW[Revisão do analista]
    BLOCK --> TICKET[Chamado na gestão de incidentes]
    BLOCK --> AUDIT[Auditoria e reversão]
```

- **Classificação baseada em evidências:** correlaciona evidências de arquivos dos alertas do Defender com reputação VirusTotal; a quantidade de detecções, isoladamente, não comprova ameaça nem autoriza bloqueio.
- **Bloqueio por indicador com escopo restrito:** cria indicadores de bloqueio de hash no Microsoft Defender for Endpoint somente em grupo de endpoints autorizado para homologação. Servidores de infraestrutura e o parque geral de produção permanecem **fora do escopo atual**.
- **Chamados e auditoria:** abertura de chamado vinculada a um indicador confirmado foi homologada, incluindo informações de contexto, rastreabilidade e orientação à equipe de segurança.
- **Controles de segurança:** prevenção de duplicidades, estados persistentes de ações, desligamento emergencial de novas escritas e reversão controlada dos indicadores criados pelo fluxo.
- **Situação em 09/11/2026:** extração de SHA-256 e consulta ao VirusTotal testadas com arquivo inofensivo EICAR; criação de indicador restrito no Defender, abertura de chamado e exclusão do indicador comprovadas individualmente. O orquestrador agendado foi instalado, inicializado e executou um primeiro ciclo sem novas evidências elegíveis. **Ainda falta validar um novo evento percorrendo automaticamente todas as etapas** antes de ampliar a implantação.

> A documentação pública omite hashes reais, IDs de chamados e incidentes, nomes de dispositivos, grupos específicos da organização, critérios internos de autorização, credenciais e configurações de produção.

#### Contenção de ransomware e proteção de servidores (novembro de 2026)

O fluxo SOAR de contenção de endpoints evoluiu da homologação restrita para o **monitoramento agendado, condicionado por políticas de segurança**, em um escopo explicitamente autorizado de dispositivos do Service Desk. O primeiro ciclo em produção terminou com sucesso, sem ocorrência elegível para isolamento. A abertura de chamado e o isolamento de um incidente real de ransomware que atenda aos critérios ainda **não foram validados de ponta a ponta em produção**.

A arquitetura de proteção em camadas contempla:

- **Filtro rigoroso de ransomware:** os alertas do Microsoft Defender for Endpoint precisam atender a critérios de severidade, classificação de ameaça, identidade do equipamento e evidências maliciosas independentes de processo e arquivo. O fluxo exige evidências recentes e revalida o estado atual do alerta antes de solicitar ações de impacto.
- **Escopo de ativos restrito:** os IDs dos dispositivos são conferidos com uma lista autorizada; identidade, sistema operacional, saúde do agente e registros ambíguos são avaliados antes da contenção.
- **Exclusão de servidores:** o projeto inclui uma barreira independente adicional contra isolamento de servidores, com escopo de autorização fixo e verificação de indicadores de função de servidor. A proteção adicional é uma etapa de endurecimento e só deve ser considerada operacional após instalação e validação do executor atualizado.
- **Integração com o Service Desk:** em evento elegível, o fluxo foi projetado para abrir um chamado normal pelo sistema de gestão de incidentes **antes** de solicitar isolamento ao Microsoft Defender. Falha ou incerteza na abertura impede a solicitação de isolamento.
- **Prevenção de duplicidades e auditoria:** correlação de incidentes e estados persistidos evitam novas tentativas automáticas às cegas; a aceitação da API Microsoft é registrada separadamente da confirmação da conclusão da ação.
- **Proteção do servidor SOC Linux:** o Microsoft Defender for Endpoint para Linux já oferece proteção ativa em tempo real e monitoramento comportamental no servidor do SOC. Um monitor separado de alertas e abertura de chamados foi preparado para detecções graves, **sem isolamento automático do servidor**. Sua ativação é verificada separadamente.

**Limite operacional:** o isolamento automático fica restrito aos endpoints elegíveis e autorizados; servidores de infraestrutura e o servidor do SOC não são alvos previstos. Os controles reduzem riscos, mas não eliminam falsos positivos nem garantem sucesso da contenção. Identidades, regras exatas, credenciais, chamados e detalhes de implantação não são publicados.


### Redundância da Infraestrutura

O SOC CORE possui infraestrutura dedicada à redundância como parte da estratégia de resiliência operacional. Procedimentos de recuperação, integridade de backups e exercícios de restauração são atividades de validação distintas. A existência dessa infraestrutura não comprova failover automático, alta disponibilidade, SLA de recuperação ou RPO/RTO específicos. Topologia e configurações permanecem privadas.

### Proteção da Plataforma — Agendamento Automatizado de Verificações Antivírus

O SOC CORE integra o **Microsoft Defender for Endpoint para Linux** como parte das práticas de autoproteção e hardening operacional da plataforma.

- Verificações rápidas (Quick Scan) recorrentes e verificações completas (Full Scan) periódicas, com agendamento configurável para evitar duplicidade de verificações programadas.
- Operação com controle de recursos, preservando as proteções existentes de processamento e memória.
- Manutenção antivírus programada sem desativar a proteção em tempo real ou a detecção e resposta de endpoints (EDR).
- Registro de execução para acompanhamento e verificação operacional.
- Agendamento persistente após reinicializações, condicionado à disponibilidade do serviço e do equipamento.

**Status de validação:** o agendamento recorrente foi configurado e o serviço de agendamento foi verificado como ativo em ambiente autorizado. Execuções bem-sucedidas de verificações rápidas e completas foram observadas em ambiente autorizado; a efetividade e a cobertura recorrentes permanecem sujeitas ao acompanhamento operacional.

> A documentação pública não divulga janelas reais de verificação, identificadores de infraestrutura, limites de recursos, exclusões de antivírus, comandos ou configurações específicas de implantação.

---

### Risk Intelligence — Priorização de Vulnerabilidades

O **SOC CORE possui uma capacidade de Risk Intelligence** que consolida achados de vulnerabilidades provenientes de ferramentas de varredura e plataformas de segurança de endpoints integradas, oferecendo uma visão unificada para triagem baseada em risco.

Entre as funcionalidades estão:

- correlação de identificadores de vulnerabilidades (**CVEs**) entre fontes suportadas, preservando a origem das evidências;
- enriquecimento com **CVSS**, pontuações **FIRST EPSS** e catálogo **CISA Known Exploited Vulnerabilities (KEV)**;
- classificação explicável em **prioridades P1–P4**, com validação do analista antes de decisões de remediação;
- associação entre CVEs e ativos afetados quando a fonte disponibiliza referências confiáveis dos dispositivos, inclusive múltiplos ativos por vulnerabilidade;
- dashboard interativo com filtros por fonte, prioridade, CVE e presença no catálogo de exploração conhecida;
- rotinas agendadas de enriquecimento e atualização do painel, com cache, recuperação de execução e validação dos relatórios de origem;
- integração com o **chat da SOC CORE IA** para consultas em linguagem natural, somente leitura e fundamentadas nas evidências sobre prioridades, ativos afetados e justificativas de classificação.

O Risk Intelligence atua como camada de análise e priorização. Os resultados **não comprovam exploração nem confirmam automaticamente a aplicabilidade de uma CVE** a determinado equipamento. O EPSS representa uma estimativa estatística, não a probabilidade individual de ataque a um ativo. As conclusões dependem da atualização das fontes, qualidade dos achados, completude dos dados e revisão humana.

> **Divulgação pública:** Esta documentação descreve somente funcionalidades e fluxo conceitual. Achados reais, identidade dos dispositivos, hostnames, endereços internos, volumes de vulnerabilidades, horários de execução, credenciais, rotas operacionais e configurações específicas do ambiente não são divulgados.

---

### Web Chat / SOC CORE IA

O **SOC CORE possui uma interface Web Chat voltada às operações de Segurança da Informação**, permitindo que o analista interaja com as capacidades da plataforma por meio de perguntas em linguagem natural.

O objetivo do Web Chat é transformar dados técnicos de segurança em uma experiência operacional mais rápida e acessível. Em vez de exigir que o analista navegue manualmente por diferentes fontes para obter contexto, a interface atua como uma camada de interação com o backend do SOC CORE e suas integrações autorizadas.

Entre os casos de uso previstos estão:

- consultar e compreender incidentes e alertas de segurança;
- solicitar contexto sobre vulnerabilidades, CVEs e indicadores de comprometimento (IOCs);
- identificar ativos afetados e evidências relevantes disponíveis no SOC CORE;
- receber resumos objetivos, impacto e ações recomendadas de investigação ou remediação;
- correlacionar informações provenientes das integrações de segurança disponíveis;
- consultar detalhes de incidentes provenientes de plataformas XDR integradas, incluindo referência ao incidente na plataforma de origem quando disponível;
- apoiar o analista durante triagem, investigação e resposta a incidentes.

A **SOC CORE IA é especializada em Segurança da Informação**. A interface foi concebida para apoiar atividades operacionais do SOC e de Gestão de Vulnerabilidades, mantendo o foco em investigação, entendimento técnico, priorização e remediação.

O Web Chat **não substitui as plataformas de segurança integradas nem a decisão do analista**. Ele funciona como uma camada de consulta e assistência sobre os dados que o SOC CORE está autorizado a processar.

> A documentação pública descreve apenas o comportamento funcional da interface. Código de produção, URLs internas, credenciais, tokens, identificadores de ambiente, dados reais de incidentes e detalhes sensíveis do backend não são publicados.

---

## Princípios de Projeto

- Integração em primeiro lugar
- Arquitetura agnóstica de fabricante
- Normalização antes da correlação
- Contexto acima de volume de alertas
- Automação com supervisão humana
- IA como apoio ao analista
- Segurança por design

---

## Segurança da Publicação

Este repositório segue um modelo de publicação com **sanitização por padrão**.

Não são publicados:

- código de produção;
- credenciais, chaves ou tokens;
- IPs e hostnames internos;
- identificadores de tenant, assinatura ou cliente;
- dados de usuários ou colaboradores;
- incidentes reais identificáveis;
- topologia real de produção;
- controles internos que aumentem materialmente a superfície de ataque;
- configurações operacionais proprietárias.

Consulte [Política de Divulgação Pública](docs/PUBLIC-DISCLOSURE-POLICY.md).

---

## Áreas de Engenharia

O SOC CORE explora temas como:

- Security Operations Center (SOC)
- Integração SIEM / XDR
- Detection Engineering
- Correlação de incidentes
- Threat Intelligence
- Enriquecimento de IOC
- Gestão de Vulnerabilidades e scanning integrado
- Gestão de Inventário de Ativos
- Descoberta e correlação multi-source de ativos
- Cloud Security / CASB
- Cloud Discovery e Shadow IT
- Governança de aplicações em nuvem
- Exposição de rede e varredura de portas
- Detecção e Prevenção de Intrusão (IDS/IPS)
- Análise de tráfego e monitoramento de segurança de rede
- Segurança de identidade
- Automação e orquestração
- Análise assistida por IA
- Observabilidade de segurança
- Hardening da plataforma

---

## Filosofia de integração

O SOC CORE atua como camada de integração, correlação e orquestração sobre tecnologias existentes. A arquitetura admite múltiplos fabricantes, porém cada integração exige validação própria de permissões, qualidade de dados, escopo e resposta. Consulte [Integrações](docs/INTEGRATIONS.md).

## Ecossistema tecnológico

Microsoft Defender, Microsoft Sentinel, Wazuh, Suricata, Greenbone Community Edition, Nmap, VirusTotal, DeskManager, FIRST EPSS e CISA KEV compõem o ecossistema público descrito. Cada tecnologia possui papel e maturidade distintos; a lista não implica homologação completa em produção. Consulte a [matriz de validação](docs/CAPABILITIES.md).

## Documentação

| Documento | Descrição |
|---|---|
| [Arquitetura](docs/ARCHITECTURE.md) | Modelo conceitual |
| [Integrações](docs/INTEGRATIONS.md) | Filosofia de integração |
| [Modelo de segurança](docs/SECURITY-MODEL.md) | Princípios de segurança |
| [Análise assistida por IA](docs/AI-ASSISTED-ANALYSIS.md) | Uso responsável |
| [Arquitetura SOC CORE IA](docs/SOC-CORE-AI.md) | RAG local e governança |
| [Matriz de validação](docs/CAPABILITIES.md) | Capacidades e limites |
| [Política de divulgação](docs/PUBLIC-DISCLOSURE-POLICY.md) | Sanitização |
| [Roadmap](ROADMAP.md) | Evolução pública |
| [Changelog](CHANGELOG.md) | Histórico |
| [Política de segurança](SECURITY.md) | Divulgação responsável |

## Exemplos sanitizados

A pasta `examples/` contém material fictício ou sanitizado, sem informações de produção. Veja [incidente](examples/sanitized-incident.json), [detecção](examples/sanitized-detection.md) e [demonstração textual da IA](examples/soc-core-ai-demo.md).

## Propriedade intelectual

O repositório é a documentação pública de um projeto proprietário, não uma distribuição de código aberto da plataforma. Consulte [LICENSE](LICENSE) e [termos](TERMS.md). Componentes de terceiros mantêm suas licenças próprias.

## Status do projeto

Projeto em desenvolvimento ativo, com escopos de homologação distintos. A documentação não comprova certificação externa, cobertura universal nem implantação generalizada. Consulte a matriz de validação.

## Aviso

Referências a terceiros não implicam parceria, endosso ou certificação. Exemplos públicos têm finalidade educacional e de demonstração conceitual.

## Autor

**Danilo Sincerre Vida**  
Cybersecurity | Security Engineering | Security Operations | Vulnerability Management

GitHub: [@danilovida](https://github.com/danilovida)

---

## Engenharia de Investigação SOAR — V1–V9

A engenharia SOAR do SOC CORE explora investigação consultiva, extração de evidências, correlação histórica e orquestração controlada. Os materiais públicos descrevem conceitos técnicos validados sem divulgar o estado de implantação, periodicidade, condições internas de acionamento ou configurações dos componentes operacionais.

Consulte a [documentação SOAR V1–V9 em português](docs/soar-investigation-v1-v9.pt-BR.md) ou a [versão em inglês](docs/soar-investigation-v1-v9.md). Código de produção, dados de clientes e configurações internas não são publicados.
