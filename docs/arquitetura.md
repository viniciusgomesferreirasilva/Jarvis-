# Arquitetura

## Visão geral

O Jarvis é um painel web mobile-first, pensado para rodar no navegador do iPhone e ser usado com uma mão só. Ele pode ser adicionado à Tela de Início e aberto como um aplicativo.

A interface é organizada em 7 abas — Hoje, Central, Áreas, Missões, Entregas, Vídeos & Design e Terminal — e cada aba cuida de uma parte do fluxo pessoal: planejar o dia, registrar tarefas, acompanhar o andamento e guardar as entregas.

```
iPhone (painel Jarvis)
   │
   ├── Hoje ............ foco do dia, contadores e atalhos
   ├── Central ......... registro de tarefas e comandos
   ├── Áreas ........... organização por tipo de trabalho
   ├── Missões ......... acompanhamento de status
   ├── Entregas ........ resultados prontos para baixar
   ├── Vídeos & Design . galeria de mídia
   └── Terminal ........ configurações, auditoria e backup
```

## Fluxo de uso

1. Na aba **Hoje**, vejo o foco do dia, os contadores e as próximas entregas.
2. Na **Central**, registro uma nova tarefa com prioridade, ou uso a captura rápida para anotar algo sem sair da tela.
3. Em **Missões**, acompanho o status de cada tarefa até a conclusão.
4. O resultado fica em **Entregas**, com prévia, download, cópia e compartilhamento. Se for vídeo ou arte, também aparece em **Vídeos & Design**.
5. No **Terminal**, ajusto configurações, consulto a auditoria e exporto ou importo o backup.

Se o registro de uma tarefa falhar, a interface avisa e mantém o registro salvo. O painel nunca mostra como concluído algo que não foi registrado.

## Estado e backup

- Foco do dia, capturas rápidas, missões, entregas e configurações persistem entre aberturas do painel.
- O **Terminal** exporta e importa um backup JSON completo, sem duplicar nem apagar registros na importação.
- A auditoria registra as ações do painel para conferência posterior.
- Excluir uma entrega ou item da galeria tira do painel sem apagar o arquivo original, com opção de restaurar.
- O diagnóstico do Terminal verifica os principais recursos do painel e aponta o que depende de permissão do aparelho.

## Voz, ativação e palmas

- A voz usa os sintetizadores do próprio iPhone, em português, com dois modos: **Natsuki** (feminina jovem e energética, padrão) e **mordomo** (masculina grave e calma), com tom e velocidade ajustáveis e salvos.
- A frase de ativação ("Jarvis, ativar sistemas") e o gatilho de duas palmas usam o microfone apenas com o painel aberto e permissão concedida, com aviso de privacidade e bateria.
- O gatilho de palmas tem sensibilidade ajustável, medidor visual, janela de tempo para a segunda palma, proteção contra falso positivo e teste guiado de calibração. Vem desligado por padrão.

## Limites

- Voz, ditado e palmas dependem de permissão e dos recursos do aparelho.
- Downloads seguem o fluxo do iOS: menu de compartilhamento, salvar em Arquivos ou Fotos.
- O painel foi desenhado para o celular; em telas maiores ele continua utilizável, mas a experiência principal é mobile.
