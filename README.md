# Serviços e segurança para IA local no Windows

Como manter programas de IA de pé num Windows comum, sem administrador, abri-los só para os próprios aparelhos e não deixar portas abertas no caminho.

**In English.** Notes from a local AI stack (text model server, chat, search, personal assistant) that ran on one Windows 11 desktop in December 2026 and was dismantled on 30/12/2026. They cover running services through Task Scheduler without admin rights, a gatekeeper in front of the model server, private remote access, container isolation, verified backups and a small operations panel. Each section separates what was measured on that machine from what third parties report, and says what was never tested. The text is in Brazilian Portuguese.

## O que era o sistema

Um computador de mesa com Windows 11, placa RTX 3060 de 8 GB, processador Ryzen 5 7600X e 32 GB de memória. Nele rodavam, cada um como um programa separado:

- a **plataforma**, que recebia os pedidos ao modelo de texto e decidia quando carregá-lo na placa de vídeo;
- o **chat**, com a tela, o estúdio de imagem e vídeo e a **central** de operação;
- um serviço de **busca** na web para agentes de código;
- um **assistente pessoal**, com banco de dados e supervisor próprios.

O ambiente foi desligado em 30/12/2026. O código está em [ia-local](https://github.com/JoaoPedroASeco/ia-local) e [ia-local-assistente](https://github.com/JoaoPedroASeco/ia-local-assistente). Aqui fica o que se aprendeu sobre operá-lo.

## Os resultados que importam

1. **O Agendador de Tarefas basta para manter um serviço no ar, sem administrador e sem senha guardada.** Derrubados de propósito, os programas voltaram em 6 a 62 segundos. O limite do método: ele só trabalha com a sessão do Windows aberta. [Detalhes](docs/01-servicos-no-windows.md)
2. **Escutar só em 127.0.0.1 não protege do navegador.** O servidor de modelo testado (llama.cpp, build b12977) aceitava, por padrão, chamadas de qualquer site aberto. Conferir quem conecta, `Host`, `Origin` e chave em cada pedido fecha quase tudo; o capítulo mostra a fresta que sobrou. [Detalhes](docs/02-portaria-do-modelo.md)
3. **Uma placa com vários interessados precisa de um árbitro só.** Dois modelos carregados juntos deixaram a leitura 72% mais lenta. Quem quer a placa pede, com prazo. [Detalhes](docs/02-portaria-do-modelo.md)
4. **Para uso próprio, uma rede privada com conferência da conta em cada pedido expõe menos do que um endereço público.** [Comparação](docs/03-acesso-de-fora.md)
5. **Contêiner comum alcança os serviços locais do Windows**, e chega a eles com origem 127.0.0.1. [Medições](docs/04-conteineres.md)
6. **Cópia só conta depois de aberta e conferida, e a volta de versão leva o código e o banco juntos.** A troca documentada deixou o assistente 5 segundos fora do ar. [Procedimento](docs/05-copias-e-versoes.md)
7. **A vigia que mora dentro do programa vigiado não registra a queda dele.** Foi o defeito de desenho da central. [Detalhes](docs/06-central.md)

## Como ler

Os documentos estão numerados na ordem de leitura, e cada resultado acima leva ao seu. Com pouco tempo, comece pela [lista de conferência e desmonte](docs/07-lista-e-desmonte.md). O porquê das escolhas está em [decisões](docs/decisoes.md); os erros, em [lições](docs/licoes.md); os links externos, em [fontes](docs/fontes.md).

## O que estes textos não provam

As medições são de um computador só, em dezembro de 2026, e o sistema ficou no ar por semanas. Não foram testados: a volta depois de reiniciar o computador inteiro, um ataque de verdade, a fuga de contêiner e o acesso remoto com uma segunda conta real. Não há registro de auditoria externa de segurança.

## Outros repositórios

- [ia-local-decisoes](https://github.com/JoaoPedroASeco/ia-local-decisoes): porta de entrada, linha do tempo e desmonte.
- [ia-local-modelos-de-texto](https://github.com/JoaoPedroASeco/ia-local-modelos-de-texto): configuração e medições do modelo servido pela plataforma.
- [ia-local-agentes-de-codigo](https://github.com/JoaoPedroASeco/ia-local-agentes-de-codigo): os agentes e a caixa isolada.
- [ia-local-agentes-proativos](https://github.com/JoaoPedroASeco/ia-local-agentes-proativos): injeção de instruções e quando um agente deve agir sozinho.
