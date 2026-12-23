# Jarvis

Painel pessoal mobile-first inspirado no Jarvis do Homem de Ferro, criado para organizar o meu dia, registrar tarefas e acompanhar entregas direto do iPhone, sem precisar abrir o computador.

## Sobre o projeto

O Jarvis nasceu de uma ideia simples: ter uma central de comando pessoal no celular. Em vez de espalhar anotações, tarefas, lembretes e arquivos em vários aplicativos, eu concentro tudo em um único painel, com visual de HUD (interface futurista), pensado para ser usado com uma mão só.

O painel roda no navegador do iPhone e pode ser adicionado à Tela de Início, funcionando como um aplicativo. A proposta é abrir, ver o que importa no dia, registrar o que precisa ser feito e acompanhar o andamento de cada tarefa até a entrega.

## O que o painel faz

- **Organiza o dia:** foco do dia editável, contadores de tarefas e próximas entregas logo na tela inicial.
- **Registra tarefas:** criação de missões com prioridade e acompanhamento de status até a conclusão.
- **Captura rápida:** anotação, lembrete ou nota em poucos toques, sem sair da tela principal.
- **Centraliza entregas:** arquivos e resultados ficam reunidos em um só lugar, com prévia, download, cópia e compartilhamento.
- **Galeria de mídia:** vídeos e artes organizados por filtro, com download em destaque ao abrir cada item.
- **Resumo do dia:** gera um resumo do que foi feito, que pode ser ouvido, copiado ou baixado.
- **Busca global:** encontra tarefas, entregas e anotações a partir de qualquer aba.
- **Backup completo:** exportação e importação dos dados em JSON pelo Terminal, sem duplicar registros.

## Abas

| Aba | Para que serve |
|---|---|
| **Hoje** | Saudação, data e hora, foco do dia editável, contadores, próximas entregas, atalhos e busca global |
| **Central** | Registrar novas tarefas e comandos, com definição de prioridade |
| **Áreas** | Áreas de trabalho do painel, organizadas por tipo de tarefa |
| **Missões** | Acompanhar tarefas em andamento, status e resultado; excluir com confirmação |
| **Entregas** | Prévia expansível de cada entrega, baixar, copiar, compartilhar e baixar tudo |
| **Vídeos & Design** | Galeria de vídeos e artes, com baixar no topo ao abrir e excluir/restaurar |
| **Terminal** | Configurações (voz, sons, animações e sensibilidade das palmas), auditoria, diagnóstico e backup JSON |

## Voz e ativação

O painel tem respostas por voz usando os recursos de voz do próprio iPhone, em português, com dois modos:

- **Modo Natsuki** (padrão): voz feminina jovem e energética, frases curtas e bem-humoradas, com acento visual rosa.
- **Modo mordomo:** voz masculina grave e calma, no estilo clássico de assistente pessoal.

Tom e velocidade da voz são ajustáveis e ficam salvos nas configurações.

Formas de ativação:

- **Frase de ativação:** "Jarvis, ativar sistemas".
- **Duas palmas:** gatilho experimental com sensibilidade ajustável (baixa, média ou alta), medidor visual, calibração guiada e proteção contra falso positivo. Vem desligado por padrão.

## Como funciona

1. Abro o painel no iPhone e vejo o resumo do dia na aba **Hoje**.
2. Registro uma tarefa na **Central** ou uso a captura rápida para anotar algo na hora.
3. Acompanho o andamento em **Missões**, atualizando o status conforme avanço.
4. Quando concluo, o resultado fica em **Entregas** (e em **Vídeos & Design**, se for mídia), pronto para baixar ou compartilhar.
5. No fim do dia, gero o resumo e faço backup pelo **Terminal** quando necessário.

Se algo falhar no registro de uma tarefa, a interface avisa e mantém o registro salvo — o painel nunca finge que algo foi feito.

## Limites no iPhone

- Voz, frase de ativação e palmas dependem da permissão de microfone e dos recursos de voz do aparelho; a escuta só funciona com o painel aberto.
- O download de entregas segue o fluxo do iOS: salvar em Arquivos ou Fotos pelo menu de compartilhamento.
- Excluir uma entrega ou item da galeria tira do painel sem apagar o arquivo original, com opção de restaurar.

## Estrutura deste repositório

```
jarvis/
├── README.md            # este arquivo
└── docs/
    ├── arquitetura.md   # como o painel é organizado por dentro
    └── modulos.md       # áreas e módulos do painel
```

## Status

Versão funcional em uso pessoal, testada em largura de celular: tarefas, capturas, foco do dia, entregas, galeria, backup e diagnóstico verificados. Voz, frase de ativação e palmas são validados diretamente no aparelho.

## Objetivo

Este é um projeto pessoal de estudo e produtividade. A ideia é evoluir o painel aos poucos — novas áreas e atalhos para o dia a dia — mantendo a experiência simples, rápida e feita para o celular.
