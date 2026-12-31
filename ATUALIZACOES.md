# Evolução do projeto

**Dezembro de 2026 · MVP local em validação**

[Voltar à apresentação do projeto](README.md)

## Funcionalidades implementadas

- **Agenda individual** com dia, semana e mês, disponibilidade, bloqueios e atendimentos presenciais ou online. A prévia de uma série permite remarcar ou excluir datas antes da confirmação.
- **Painel e ficha individual** com pendências de registro, histórico, próximas consultas e resumo financeiro. Ao navegar pelo histórico do navegador, a lista volta sem reabrir a ficha selecionada.
- **Evolução clínica simulada** com rascunho, publicação, correção versionada e exportação em PDF e JSON. O PDF reúne versões publicadas e exclui anotações restritas.
- **Financeiro manual** com entradas, saldos, fechamento mensal, transferências de crédito entre consultas do mesmo paciente e relatórios PDF e CSV.
- **Documentos e lista de espera** com modelos fictícios, revisão antes de finalizar e conversão de uma entrada em cadastro.

## Como validei o comportamento

| Cenário | Resultado nos testes locais |
| --- | --- |
| Pagamento parcial | Em uma consulta fictícia de R$ 200, o sistema calculou R$ 65 de complemento sobre os R$ 35 já recebidos para atingir 50%. |
| Correção de uma evolução | A nova versão passou a ser a vigente e a anterior continuou disponível no histórico. |
| Relatório extenso | A exportação de 100 evoluções gerou 20 páginas. |
| Interface responsiva | O Playwright percorreu os fluxos principais em 360 e 1280 px. Documentos e lista de espera também foram verificados em 768 e 1440 px. |

Na revisão de dezembro, passaram **40 testes unitários em cinco arquivos do Vitest**. Os testes de integração e navegador são executados separadamente.

## Próximos passos

- Validar a experiência com dispositivos físicos e tecnologias assistivas.
- Revisar as regras para faltas e devoluções. Hoje o sistema apenas simula a devolução.
- Testar recuperação do ambiente e preparar uma demonstração isolada para convidados.

O projeto usa apenas dados fictícios. O código-fonte permanece privado. Qualquer piloto clínico depende de avaliação jurídica, de segurança e de produto.
