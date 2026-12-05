# SOC CORE IA / SOC CORE AI — Local intelligence architecture

## Português (Brasil)

A SOC CORE IA é uma camada consultiva especializada em operações de cibersegurança. Combina inferência local com recuperação de conhecimento (RAG), evidências autorizadas e inteligência pública, quando disponível. Não é treinamento dos pesos do modelo nem garantia de precisão universal.

### Arquitetura conceitual

```mermaid
flowchart TD
    Q[Pergunta do analista] --> G[Validação de entrada e autorização]
    G --> R[Recuperação de evidências]
    K[Base curada de conhecimento] --> R
    T[Inteligência pública autorizada] --> R
    S[Telemetria autorizada somente leitura] --> R
    R --> M[Modelo local de linguagem]
    M --> V[Validação de política e evidências]
    V --> A[Resposta consultiva com fontes e limitações]
    A --> H[Revisão humana]
```

- Conhecimento: documentação técnica e fontes de segurança curadas; recuperação semântica e contextual com proveniência.
- Evidências: correlação de contexto interno autorizado e fontes públicas de vulnerabilidades; informações externas podem estar incompletas ou desatualizadas.
- Inferência local: processamento por modelo de linguagem em infraestrutura controlada; a recuperação de documentos não altera os pesos do modelo.
- Governança: acesso somente leitura, menor privilégio, tratamento de conteúdo recuperado como dado não confiável, separação entre recomendação e execução.
- Validação: política determinística orienta classificação e recomendações; incerteza ou evidência insuficiente deve ser explicitada. Ações com impacto permanecem fora da autoridade do chat.
- Privacidade: consultas a fontes públicas não devem transmitir dados operacionais sensíveis; detalhes de armazenamento, implantação, prompts internos e controles específicos permanecem privados.

### Validação e limites

Avaliações internas em conjunto limitado de cenários demonstraram capacidade de classificação assistida, recuperação e aplicação de política. Não equivalem a avaliação independente, garantia de ausência de alucinações, resistência universal a prompt injection ou aptidão para resposta autônoma. A qualidade depende da recuperação, atualização e pertinência das evidências, do modelo e da revisão humana.

## English

SOC CORE AI is a cybersecurity analyst-assistance layer combining local language-model inference, retrieval-augmented generation (RAG), authorized operational evidence and public intelligence when available. RAG does not train model weights.

The conceptual pipeline is input and access validation → authorized retrieval from curated knowledge and evidence sources → local inference → evidence and deterministic policy checks → advisory response → human review.

The assistant is read-only and must treat retrieved content as untrusted data. It cannot independently authorize consequential response actions. Public-source queries must not disclose sensitive operational data. Internal functional scenario tests are limited in scope; they do not establish independent certification, universal accuracy or immunity to prompt injection. Evidence freshness, retrieval relevance, model limitations and analyst review remain important.

See [fictional demonstration](../examples/soc-core-ai-demo.md) and [capability matrix](CAPABILITIES.md).
