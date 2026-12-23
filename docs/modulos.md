# Módulos do painel

O Jarvis é dividido em módulos, cada um responsável por uma parte da rotina. A ideia é separar bem as funções: planejar, registrar, acompanhar e guardar entregas, sem misturar tudo na mesma tela.

## Módulos principais

| Módulo | Responsabilidade |
|---|---|
| **Hoje** | Tela inicial do dia: saudação, data e hora, foco do dia editável, contadores, próximas entregas e atalhos |
| **Central** | Registro de novas tarefas e comandos, com definição de prioridade |
| **Áreas** | Organização do trabalho por área: pesquisa, roteiro, vídeo, design, desenvolvimento, marketing, documentos, dados e atendimento |
| **Missões** | Lista de tarefas em andamento, com status, resultado e exclusão com confirmação |
| **Entregas** | Resultados concluídos, com prévia expansível, baixar, copiar, compartilhar e baixar tudo |
| **Vídeos & Design** | Galeria de vídeos e artes, com filtros, download em destaque e excluir/restaurar |
| **Terminal** | Configurações, auditoria de ações, diagnóstico do painel e backup JSON |

## Recursos que atravessam os módulos

- **Captura rápida:** anotação, lembrete ou nota registrados em poucos toques, de qualquer tela.
- **Busca global:** encontra tarefas, entregas e anotações a partir da aba Hoje.
- **Resumo do dia:** reúne o que foi feito e permite ouvir, copiar ou baixar o texto.
- **Voz:** respostas faladas em dois modos (Natsuki e mordomo), com tom e velocidade ajustáveis.
- **Ativação:** frase "Jarvis, ativar sistemas" e gatilho experimental de duas palmas, com calibração.
- **Backup:** exportação e importação completa dos dados em JSON, sem duplicar registros.

## Como os módulos se conectam

1. Uma tarefa nasce na **Central** (ou pela captura rápida) e entra em **Missões**.
2. A área escolhida define o tipo de trabalho e organiza a tarefa junto das semelhantes.
3. Ao concluir, o resultado vai para **Entregas**; se for mídia, aparece também em **Vídeos & Design**.
4. A aba **Hoje** reflete tudo isso nos contadores e nas próximas entregas.
5. O **Terminal** guarda o histórico na auditoria e permite exportar o estado completo do painel.

Novos módulos só entram quando aparece uma necessidade repetida no uso real. A prioridade é manter o painel leve, rápido e fácil de usar no celular.
