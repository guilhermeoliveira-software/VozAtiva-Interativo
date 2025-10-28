

📱 VozAtiva: Inclusão Digital por Comando de Voz para Idosos

!




🌟 Visão Geral do Projeto

O VozAtiva é um projeto acadêmico desenvolvido no contexto da Atividade Prática Supervisionada (APS) de Engenharia de Software. O objetivo principal é criar um protótipo de aplicativo móvel focado em inclusão digital e segurança para a população idosa, utilizando o comando de voz como interface primária para eliminar barreiras de usabilidade e leitura.

Este repositório detalha todo o processo de engenharia, desde a elicitação empática dos requisitos até a garantia de qualidade por meio de testes de software.

Foco Principal

Tópico

Detalhe

Público-Alvo

Idosos (65+) com baixa familiaridade com tecnologia.

Problema Solucionado

Isolamento social, dificuldades na comunicação e adesão ao tratamento médico.

Tecnologia Chave

Reconhecimento de Fala (Speech-to-Text) e UI/UX de alta acessibilidade.

🛠️ Engenharia de Requisitos (Questão 1)

A fase de requisitos foi conduzida com foco na elicitação empática, incluindo entrevistas com idosos e cuidadores para garantir que o produto fosse verdadeiramente útil e seguro.

Requisitos Funcionais (RFs) Chave

ID

Requisito

Foco

RF01

Navegação completa do app por comandos de voz.

Usabilidade

RF02

Realização de chamadas de voz/vídeo para contatos pré-cadastrados.

Comunicação

RF03

Criação de lembretes de medicamentos com alarme sonoro e confirmação.

Saúde/Rotina

RF06

Botão SOS de alta visibilidade para acionar serviços de emergência.

Segurança (Emergência)

Requisitos Não Funcionais (RNFs) Críticos

O RNF01, focado em acessibilidade visual, é a prioridade máxima para a qualidade do produto:

ID

Requisito

Detalhe

RNF01

Acessibilidade UI/UX: Botões com tamanho mínimo ($\ge 60\text{px}$), alto contraste ($\ge 4.5:1$), e fonte grande ($\ge 18\text{pt}$).



RNF02

Desempenho da IA: Tempo de resposta do assistente de voz $\le 1.5\text{s}$.



RNF03

Disponibilidade: Suporte offline para funcionalidades de emergência (SOS e Lembretes).



📐 Processo e Backlog (Agile)

Utilizamos uma abordagem ágil (Scrum) para gerenciar o desenvolvimento, com o Product Owner (PO) sendo o principal validador dos requisitos e o QA (Quality Assurance) definindo os critérios de aceitação.

Priorização MoSCoW e Story Points

O backlog do produto foi priorizado usando o método MoSCoW (Must, Should, Could) e as histórias de usuário foram estimadas em Story Points (SP).

História de Usuário (Exemplo)

Prioridade

Esforço (SP)

PB-02: Lembretes de remédio com alarme e confirmação (RF03).

Must

8

PB-04: Botão SOS que liga para SAMU e família (RF06).

Must

8

PB-05: Alerta automático para família em caso de inatividade do usuário.

Should

13

PB-08: Ajustar volume e tom da voz da IA.

Could

3

✅ Qualidade e Testes de Software (Questão 2)

A qualidade é garantida por meio de um ciclo de vida de testes integrado ao desenvolvimento (Shift Left).

Simulação de Relatório de Defeitos

Foram simulados e documentados defeitos (bugs) críticos, essenciais para a melhoria do produto:

Bug ID

Requisito Afetado

Falha Identificada

Severidade

BUG-001

RF01 (Navegação por Voz)

Aplicativo trava ao receber comando de voz em ambiente ruidoso.

Alta

BUG-002

RF03 (Lembrete)

O modelo de NLP falha em reconhecer sinônimos na confirmação do medicamento.

Média

Prática Ágil: BDD (Behavior-Driven Development)

Para alinhar os critérios de aceitação entre o negócio (PO) e a equipe técnica, utilizamos BDD, descrevendo o comportamento esperado em linguagem natural (Gherkin).

Feature: Confirmação de Medicamento por Voz

  Scenario: Idoso confirma toma por toque no botão principal (RF03/RNF01)
    Given que o alarme de medicamento 'Losartana' está ativo
    And o botão 'TOMEI AGORA' está visível (RNF01)
    When o idoso toca no botão 'TOMEI AGORA'
    Then o sistema deve registrar a hora da tomada
    And uma mensagem de voz deve dizer "Remédio registrado, bom dia!"


Padrões de Teste Aplicados

Teste Unitário: Utilizado para verificar isoladamente a lógica de registraMedicamento() e garantir a correta persistência de dados.

Teste de Aceitação (UAT): Sessões de uso guiadas com idosos para validar se o fluxo de emergência e a acessibilidade da interface (RNF01) atendem às necessidades reais do usuário.

🚀 Como Visualizar o Projeto

Para explorar o Relatório Interativo completo (incluindo o código-fonte HTML/JS/CSS do documento), navegue até o arquivo aps_vozativa_spa.html ou clique no link de preview da sua plataforma de desenvolvimento.

Relatório Interativo: aps_vozativa_spa.html