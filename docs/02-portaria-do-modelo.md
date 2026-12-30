# 2. A portaria na frente do modelo

**Resultado:** nenhum programa falava direto com o servidor do modelo. Todos chamavam um endereço fixo, `127.0.0.1:8080`, atendido por um serviço em Node de um arquivo só. Ele carregava o modelo quando alguém pedia, tirava-o da placa quando sobrava, cedia a vez a outros programas e recusava o que não devia entrar.

Por baixo estava o `llama-server`, o servidor HTTP do [llama.cpp](https://github.com/ggml-org/llama.cpp), que executa modelos abertos. O modelo principal era o Qwen3.6-35B-A3B, comprimido em 3 bits (Q3_K_M). A escolha e as velocidades estão em [ia-local-modelos-de-texto](https://github.com/JoaoPedroASeco/ia-local-modelos-de-texto).

## Por que um servidor local fica aberto a qualquer site

"Escuta só em 127.0.0.1" quer dizer que outra máquina não conecta. O navegador roda **na sua máquina**, e a página que ele abre pode mandar pedidos para `http://127.0.0.1:8080`. O que normalmente impede a página de ler a resposta é a regra de origem do navegador, chamada CORS: o servidor precisa autorizar aquele site.

O `llama-server` b12977 autorizava todos. Sem a opção `--cors-origins`, ele devolvia como permitida qualquer origem recebida, com credenciais. Isso foi lido no `--help` e testado: um site aberto numa aba poderia usar o modelo e ler as respostas.

Em agentes o risco é maior. O CVE-2026-25253, do OpenClaw, entregava o token de acesso a partir de um clique num link, mesmo com o serviço só em 127.0.0.1: quem conectava era o navegador da vítima.

## As conferências, na ordem

| Conferência | O que barra |
|---|---|
| Endereço de quem conecta é local | Outra máquina, se a porta for exposta por engano |
| Cabeçalho `Host` é `127.0.0.1` ou `localhost`, com a porta | *DNS rebinding*: um site aponta o próprio nome para 127.0.0.1 para parecer de mesma origem |
| Cabeçalho `Origin`, se vier, é o do próprio serviço | Página de outro site |
| Chave do cliente, se configurada | Programa local ou contêiner sem a chave |
| Lista de rotas | `/slots`, que mostra e apaga o estado de outras conversas, ficava desligada |

O processo interno do modelo ainda exigia uma **chave sorteada a cada partida**. Ela ia num arquivo da conta do usuário, porque a linha de comando pode ser lida por outros programas. A portaria trocava as credenciais do cliente por essa chave e removia `Origin` e `Referer` antes de repassar.

**O que faltava.** Relendo o código para este texto, sobrou uma fresta. O navegador só manda `Origin` em parte dos pedidos: uma imagem apontada para um endereço local sai sem ele. Um `GET` assim, para uma rota repassada ao modelo, passaria pela portaria e poderia causar a carga do modelo. A página não leria a resposta, e as ações próprias do serviço exigiam `POST`. É uma leitura do código, sem teste. O serviço de busca do mesmo projeto já fechava isso conferindo também `Sec-Fetch-Site`, cabeçalho em que o navegador diz se o pedido vem de outro site. Copie a versão dele.

**A chave do cliente vinha desligada por padrão no código.** Em montagem nova, comece com ela ligada; o [capítulo 4](04-conteineres.md) mostra por quê.

## Carregar sob demanda, descarregar parado

- O modelo entrava na placa no **primeiro pedido**. Na primeira carga real medida, em 18/12/2026, levou 17 segundos.
- Depois de **30 minutos** sem uso, saía. Se apenas o assistente pessoal, que faz rajadas curtas, o tivesse usado, saía em **5 minutos**: carregado, o modelo segurava cerca de 16 GB de memória.
- Descarregar era **encerrar o processo**. O modo de sono do próprio llama.cpp deixava cerca de 158 MB presos na placa ([medição de quem propôs o conserto](https://github.com/ggml-org/llama.cpp/pull/25271)).
- A saúde era conferida a cada 5 segundos. Três falhas seguidas derrubavam o processo, e quedas repetidas aumentavam a espera, de 1 segundo a 5 minutos.
- Se a portaria caísse sem levar os filhos, a partida seguinte encerrava os `llama-server` órfãos. Só os abertos com o arquivo de chave dela.

## Ceder a placa

Numa placa de 8 GB cabe um interessado grande por vez. O pior caso medido foi ter dois servidores com modelo carregado: a leitura ficou **72% mais lenta** e o Windows passou a trocar memória com o disco. Confiar na memória livre informada não evita isso. Com 600 MiB realmente livres, o llama.cpp via 7.170 MiB, porque no Windows o número do CUDA (a camada de cálculo da NVIDIA) ignora os outros programas.

A solução foi um árbitro só, com dois tipos de pausa:

| Tipo | Quem usava | O que acontecia com o pedido |
|---|---|---|
| Dura | Jogo aberto, estúdio de imagem, medições | Modelo sai na hora; pedido recebe erro 503 com o motivo |
| Suave | Outro servidor de modelo | Termina o que está em andamento, sai, e segura os pedidos novos por até 10 minutos |

Cada pausa tinha **uma chave** (quem pediu) e podia ter **um prazo**. O serviço só voltava quando todas saíam. Quem usava a placa por muito tempo pedia 120 segundos e renovava a cada 30 (o estúdio, 90 e 20). Se caísse, a pausa vencia sozinha.

O jogo era detectado por uma lista de processos e de pastas, a cada 15 segundos. O modelo só voltava 60 segundos depois de o jogo fechar, para não carregar e descarregar em seguida se o jogo reabrisse.

Um limite do desenho: as pausas ficavam só na memória, então reiniciar o serviço apagava também a feita à mão.

## Limites de tempo e de uso

- **30 minutos** por pedido de geração. Passou, a portaria cortava dos dois lados, para o modelo parar de gerar.
- **10 milhões de tokens por dia** para agentes. Token é o pedaço de texto que o modelo lê ou escreve. Acima disso, erro 429 até a meia-noite. O chat e o assistente ficavam fora da conta, para uma noite de testes não deixá-los sem modelo.

O programa se identificava por um cabeçalho, `x-cliente`, que qualquer um pode escrever. **É freio contra descuido e não vale como barreira de segurança.**

Com um modelo que atende um pedido por vez, o tempo máximo por pedido é também o tempo que um pedido preso segura todos os outros. Um valor alto anula o freio.

## Trocar o motor sem regressão

O llama.cpp publicou 384 builds entre 04 e 16/12/2026. Seguir o mais novo sem medir é aceitar regressão. O procedimento:

1. baixar só do repositório oficial, com o sha256 conferido;
2. instalar numa pasta **ao lado** da atual, nunca por cima;
3. medir candidato e atual na mesma sessão, com a configuração inteira de uso;
4. promover por comando e guardar a anterior para `desfazer`.

O passo 3 falhou uma vez. O portão montava os argumentos à mão, esqueceu uma opção e deu empate (+1,7%). Com a configuração completa, a mesma build deu +8,3%. O resultado antigo ficou no histórico marcado como inválido.
