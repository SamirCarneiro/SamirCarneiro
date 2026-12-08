# Samir Carneiro

**Arquiteto de IA · AI Architect**

Meu foco é arquitetura de sistemas com agentes e modelos de linguagem integrados a dados, APIs e fluxos de trabalho. Em operações industriais e ferramentas de engenharia, priorizo evidências rastreáveis, ações com limites claros e decisões que uma pessoa consegue revisar.

## Projetos em destaque

### Shiftroom · Investigação de desvios industriais

Demonstração local que compara a produção do turno com o plano e conduz uma investigação pelas etapas de Produção, Qualidade e Manutenção. Um coordenador reúne os achados em uma proposta para revisão humana. Cada execução preserva a revisão dos dados, as evidências e a decisão, com exportação em JSON.

Implementei o aplicativo na branch `industrial` do fork do Commonly. A versão pública usa etapas determinísticas, dados sintéticos para a demonstração e importação de snapshots em JSON. O painel e o chat consultam a mesma revisão dos dados.

[Código e execução local](https://github.com/SamirCarneiro/industrial-agent-room/tree/industrial) · [Decisões de arquitetura](https://github.com/SamirCarneiro/industrial-agent-room/blob/industrial/docs/research-and-plan.md) · [Contrato de importação](https://github.com/SamirCarneiro/industrial-agent-room/blob/industrial/docs/snapshot-import.md) · [Testes do fluxo](https://github.com/SamirCarneiro/industrial-agent-room/blob/industrial/tests/workflow.test.ts)

### Getter Code e Getter Tots · Execução local de agentes de código

O Getter Code adapta o T3 Code para executar agentes em um workspace desktop e web, com diretório de dados isolado e compatibilidade com o protocolo de orquestração upstream. O Getter Tots, derivado do T3 Tots, complementa o workspace com uma CLI que consulta o SQLite em modo somente leitura e mantém os controles de aprovação para ações nas sessões.

[Getter Code](https://github.com/SamirCarneiro/getter-code) · [Guia de operação e integração no Windows](https://github.com/SamirCarneiro/getter-code/blob/main/docs/operations/getter-code.md) · [Getter Tots](https://github.com/SamirCarneiro/getter-tots)
