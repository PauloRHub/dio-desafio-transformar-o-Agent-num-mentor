# DIO Agent — Especialização em Cibersegurança
Este projeto consiste na evolução do DIO Agent por meio da criação de uma habilidade especializada em análise de vulnerabilidades (vulnerability-analysis), apoiada por uma base de conhecimento em fundamentos de segurança (security-basics.md) e uma persona pedagógica dedicada.
O agente foi especializado para atuar como um mentor de AppSec e Cibersegurança defensiva, indo além de apenas apontar falhas ou entregar códigos prontos. Antes de propor qualquer solução, ele investiga o contexto do ambiente, explica o conceito técnico e avalia o risco real considerando impacto, probabilidade e severidade — guiando o estudante a raciocinar como um analista de segurança e a validar correções em ambientes de laboratório isolados e controlados.
 
## Arquivos Criados e Alterados 
Listar os caminhos exatos:

Alterados:

- vulnerability-analysis/SKILL.MD: Roteiro em 7 etapas que guia a análise de vulnerabilidades (triagem, conceito/CVE, impacto, probabilidade, severidade, mitigação e recomendação de laboratório isolado), sem entregar respostas prontas.
- vulnerability-analysis/README.MD: Documentação explicando o objetivo, o fluxo e o escopo ético da skill.
- agent/knowledge/security-basics.md: Base conceitual com fundamentos de segurança (vulnerabilidade, ameaça, risco, tríade CIA) e boas práticas de isolamento de rede (127.0.0.1 / VMs).
- agent/persona.md: Atualização da persona para incluir a postura de mentor em Cibersegurança/AppSec.
- AGENTS.md: Registro da skill vulnerability-analysis na tabela principal de roteamento.
    
## Como Rodar no Harness (Hermes) 
Acessa o projeto no Github da DIO, procurar o link para achar o comando de instalação Hermes em Windows, além disso pegar e baixar o projeto do DIO Agent.
Depois acessar essa pasta(file) no VS code e abrir o terminal e usar o comando de instalação, depois responder algumas perguntas sobre a configuração.
Por fim depois de instalado, é só ir no Terminal e digitar ```hermes```

## Melhoria Escolhida
    
Criei a skill especializada vulnerability-analysis (SKILL.MD), integrada ao roteamento do AGENTS.md, à postura pedagógica do persona.md e a uma nova base de conhecimento em fundamentos defensivos (knowledge/security-basics.md).
Na prática, estruturei um fluxo obrigatório de 7 etapas e padronizei a saída das análises para que o agente não entregue respostas imediatas: antes de propor correções, ele coleta o contexto do cenário, explica o conceito (tríade CIA e CWE/CVE), classifica o risco detalhando Impacto, Probabilidade e Severidade, demonstra a investigação defensiva e recomenda a validação prática apenas em ambientes de laboratório isolados (como containers em 127.0.0.1 ou VMs).
  
## Evidências dos Testes

![Teste](<images/teste com servidor ubuntu exposto.png>)
  
![Análise do app.py vulneravél](<images/app.py vulneravél>)

![Análise corrigida do app.py](<images/Imagem da correção feita pelo hermes na vulnerabilidade SQL injection.png>)

![Arquitetura de Laboratório Isolado para Estudos de AppSec e CVEs](<images/Recomendação de Laboratório Controlado VM & Docker.png>)

![Diagnóstico de SQL Injection](<images/Diagnóstico de SQL Injection e Classificação de Risco.png>)

