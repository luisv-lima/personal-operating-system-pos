# Meu Sistema Operacional Pessoal (POS): IA Aplicada à Gestão do Tempo, Comunicação e Produtividade

Sistema pessoal de organização desenvolvido para centralizar demandas acadêmicas, projetos de desenvolvimento de software, estudos de certificação, comunicação profissional e acompanhamento de hábitos, integrando métodos ágeis de produtividade e Inteligência Artificial.

---

## Descrição do Sistema

O **Personal Operating System (POS)** funciona como uma central única de comando para a rotina semanal. Em vez de manter tarefas, prazos e anotações espalhados em diferentes aplicativos, a solução unifica:
* **Monitoramento de metas em tempo real:** indicadores visuais de horas líquidas de foco, taxa de conclusão de demandas e metas de bem-estar.
* **Priorização orientada a impacto:** triagem de atividades pela Matriz de Eisenhower combinada com acompanhamento visual em Kanban e Calendário.
* **Alocação protegida de tempo:** conversão de tarefas prioritárias em blocos fechados na agenda semanal (*Time Blocking*).
* **Apoio cognitivo com IA:** uso de prompts estruturados para classificar demandas brutas, distribuir carga horária em ciclos Pomodoro (50/10) e sintetizar mensagens extensas.

---

## Ferramentas Utilizadas

| Ferramenta | Papel no Sistema Operacional Pessoal |
| :--- | :--- |
| **Notion** | Hub central contendo o painel de indicadores (Dashboard), a base de dados **Backlog & Prioridades** (visualizações em Tabela, Quadro Kanban e Calendário) e o **Rastreador de Hábitos** semanal. |
| **Google Agenda** | Gestão visual de compromissos e aplicação de *Time Blocking* com categorias separadas por cores para foco profundo, aulas, saúde física e revisão semanal. |
| **Google Gemini** | Copiloto de produtividade utilizado para classificar tarefas na Matriz de Eisenhower, sugerir distribuição semanal de blocos Pomodoro e resumir comunicações longas em ações objetivas. |
| **Técnica Pomodoro (50/10)** | Metodologia de execução focada em ciclos de 50 minutos de trabalho contínuo seguidos de 10 minutos de pausa longe de telas. |

---

## Fluxo de Organização

O funcionamento semanal do sistema segue cinco etapas contínuas:

    [1. Captura no Notion] ──> [2. Triagem com Gemini] ──> [3. Time Blocking na Agenda] ──> [4. Execução 50/10] ──> [5. Revisão Semanal]

1. **Captura Centralizada:** Todas as demandas de faculdade, estudos de certificação, desenvolvimento e saúde entram na base `Backlog & Prioridades` no Notion.
2. **Triagem e Priorização com IA:** O Google Gemini analisa a lista bruta de tarefas, classifica cada item na Matriz de Eisenhower (*Fazer Agora*, *Agendar*, *Delegar/Automatizar*, *Eliminar*) e estrutura respostas curtas para alinhamentos de equipe.
3. **Alocação Temporal (*Time Blocking*):** As tarefas priorizadas são distribuídas em blocos fixos no Google Agenda, protegendo horários de estudo profundo pela manhã, treinos físicos no fim da tarde e disciplinas acadêmicas à noite.
4. **Execução Focada:** As atividades são executadas em blocos Pomodoro de 50/10 minutos, atualizando o status no quadro Kanban conforme o avanço.
5. **Revisão e Acompanhamento de Hábitos:** Toda sexta-feira (16h00 às 16h45), o painel superior e o `Rastreador de Hábitos` são atualizados para medir constância e ajustar a semana seguinte.

---

## Evidências Visuais do Sistema em Funcionamento

### 1. Hub Central, Indicadores e Rastreador de Hábitos (Notion)
Visão geral da página principal contendo os três cards de acompanhamento semanal, a base `Backlog & Prioridades` em formato de tabela e o `Rastreador de Hábitos` com caixas de seleção diárias.

<img width="2085" height="1234" alt="01-notion-dashboard-geral" src="https://github.com/user-attachments/assets/f4bf6179-5329-42c1-ba35-9b18311adc20" />


### 2. Quadro Kanban por Status (Notion)
Visualização em quadro da mesma base de dados, permitindo acompanhar visualmente o fluxo entre *Não iniciada*, *Em andamento* e *Concluído*.

<img width="655" height="342" alt="02-notion-kanban-status" src="https://github.com/user-attachments/assets/5076e9d9-09e9-4465-8764-16cf9e261984" />


### 3. Planejamento Semanal e Time Blocking (Google Agenda)
Distribuição semanal dos blocos de tempo por categoria: foco profundo 50/10 em roxo (09h–11h), treinos e Pilates em verde (17h–18h15), disciplinas da graduação em azul (19h–20h30) e revisão semanal em amarelo (sexta-feira, 16h–16h45).

<img width="2097" height="1243" alt="03-google-agenda-semana" src="https://github.com/user-attachments/assets/d2de1693-a803-49f6-9ee9-a442ea42f45a" />


### 4. Triagem de Prioridades, Cronograma e Comunicação (Google Gemini)
Aplicação prática de prompt estruturado para classificar demandas na Matriz de Eisenhower, distribuir ciclos Pomodoro na semana e resumir mensagens de equipe com sugestão de resposta objetiva.

<img width="387" height="724" alt="04a-gemini-prompt-demandas" src="https://github.com/user-attachments/assets/349f5443-b214-4ffd-ae03-08f7567e5062" />

<img width="694" height="1175" alt="04b-gemini-eisenhower-cronograma" src="https://github.com/user-attachments/assets/c2296c41-3608-4a3c-868b-cc5e31764110" />

<img width="550" height="333" alt="04c-gemini-sintese-comunicacao" src="https://github.com/user-attachments/assets/d7b18255-28f1-4174-8936-a3de154a49e5" />


---

## Como Utilizar a Solução

1. **Estruturar o Hub no Notion:**
   * Crie uma página principal com três blocos de destaque (*Callout*) no topo para monitorar horas de foco, demandas concluídas e metas de bem-estar.
   * Crie uma base de dados (`Backlog & Prioridades`) com as propriedades `Tarefa` (Título), `Contexto` (Seleção), `Matriz Eisenhower` (Seleção), `Status` (Status) e `Data` (Data), habilitando as visualizações de **Tabela**, **Quadro** (agrupado por Status) e **Calendário**.
   * Adicione uma segunda base de dados (`Rastreador de Hábitos`) com colunas de `Seg` a `Dom` do tipo *Caixa de seleção*.
2. **Configurar o Time Blocking no Google Agenda:**
   * Na visão **Semana**, crie eventos recorrentes com cores distintas para separar blocos de foco cognitivo, compromissos fixos e horários de descanso.
3. **Executar a Rotina com Apoio de IA:**
   * No início da semana ou ao receber novas demandas, envie a lista de tarefas e mensagens extensas ao Google Gemini solicitando a classificação pela Matriz de Eisenhower, a sugestão de distribuição em ciclos 50/10 e a síntese dos próximos passos.
   * Atualize os status no Notion ao final de cada ciclo de foco e realize a revisão geral na sexta-feira.
