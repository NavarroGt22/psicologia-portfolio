# Agenda e prontuário para psicólogos autônomos

**Projeto full stack · TypeScript · Next.js · NestJS · PostgreSQL**

Desenvolvi um MVP para acompanhar o trabalho de um psicólogo desde a reserva de horário até o registro da evolução. O desafio foi manter a agenda consistente mesmo com alterações simultâneas e preservar o histórico quando uma ficha precisa de correção.

> Demonstração local em desenvolvimento. As telas usam perfis fictícios. O código-fonte permanece privado e o sistema não está liberado para uso clínico.

![Agenda semanal com horários fictícios, indicação de disponibilidade e alternância entre dia, semana e mês](imagens/agenda-semanal.png)

[Atualizações, testes e próximos passos](ATUALIZACOES.md)

## O que mudou na última entrega

O painel reúne os atendimentos do dia, os registros pendentes e os valores a receber. Pela ficha do paciente, o profissional pode retomar um rascunho, revisar uma correção e baixar as evoluções publicadas em PDF após confirmar sua identidade.

No financeiro, implementei uma prévia para distribuir pagamentos parciais entre as consultas mais antigas do mesmo paciente. O fechamento mensal identifica alterações posteriores e preserva o resumo anterior para conferência.

## Destaques técnicos

- Consistência de agendamentos recorrentes com transações e restrições de exclusão no PostgreSQL.
- Preservação do histórico de evoluções por versionamento.
- Autorização, auditoria e isolamento por organização.
- Validação local de cenários de concorrência e navegação responsiva.

## Da agenda à evolução

1. **Agendamento.** O profissional escolhe um perfil fictício e confere a disponibilidade. Em uma série semanal, pode excluir ou remarcar datas antes de confirmar.
2. **Atendimento.** Ao abrir um horário realizado, o sistema localiza a sessão vinculada ou pede confirmação para criá-la. Reabrir o horário recupera a mesma sessão.
3. **Histórico.** A linha do tempo reúne sessões avulsas e agendadas. Ao expandir uma delas, o profissional consulta a evolução vigente, as versões anteriores e o motivo de cada correção.

## Como tratei conflitos de horário

Imagine uma série de 13 semanas. O profissional exclui uma data, remarca outra e deixa a prévia aberta. Enquanto isso, uma segunda aba reserva um dos horários selecionados.

Na confirmação, a API revalida os horários dentro de uma transação. O PostgreSQL usa bloqueio por organização e uma restrição de exclusão para impedir sobreposições. Se houver conflito, a operação inteira é revertida. O profissional pode revisar a prévia sem precisar desfazer uma série criada pela metade.

## Arquitetura e decisões

| Camada | Implementação |
| --- | --- |
| Interface | React, Next.js e Tailwind CSS. Agenda diária, semanal e mensal com navegação responsiva. |
| API | NestJS e TypeScript. Validação de entrada, autorização e auditoria das operações. |
| Persistência | Prisma e PostgreSQL. Transações, restrições de integridade e Row-Level Security para isolar organizações. |
| Acesso | OIDC local com chave de acesso WebAuthn e Windows Hello. |
| Privacidade | Campos sensíveis com AES-256-GCM. A busca é confirmada pelo usuário e executada em memória no servidor. |
| Ambiente | PostgreSQL temporário com opção de execução via Docker. O gerenciamento de chaves é simulado na demo. |

<details>
<summary>Ver cadastro em tela de celular · 360 px</summary>

<img src="imagens/novo-360.png" width="300" alt="Cadastro responsivo com seleção de perfil fictício e confirmação de maioridade">

</details>

## O que os testes verificam

| Cenário executado localmente | Resultado observado |
| --- | --- |
| Duas reservas concorrentes e uma prévia desatualizada | A agenda rejeitou o conflito e reverteu a gravação parcial. |
| Correção de uma evolução publicada | A versão anterior foi preservada e a nova versão passou a ser a vigente. |
| Falha na auditoria durante uma exportação | A entrega do arquivo foi bloqueada. |
| Navegação com Playwright em 360 e 1280 px | A linha do tempo exibiu as versões e a agenda reabriu a sessão sem duplicá-la. |

Os 40 testes unitários do Vitest passaram na última execução local. Os próximos passos incluem validar a acessibilidade em dispositivos físicos e preparar uma demonstração separada para profissionais convidados. O piloto com dados reais depende de revisão jurídica, avaliação de segurança e testes de recuperação.

[Perfil de desenvolvimento no GitHub](https://github.com/NavarroGt22)

## Outros projetos e contato

- [Perfil GitHub](https://github.com/NavarroGt22)
- [MeuCorteJá](https://github.com/NavarroGt22/Meucorteja-portfolio)
- [CEBE-Portal — projeto acadêmico em equipe, contribuição no chat em tempo real](https://github.com/gustavojgalvao/CEBE-Portal)
- [LinkedIn](https://www.linkedin.com/in/rafael-oliveira-navarro-de-andrade-822b23367)
