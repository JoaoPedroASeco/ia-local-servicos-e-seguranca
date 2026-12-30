# 4. Contêiner não separa o Windows dos serviços locais

**Resultado medido:** com o Docker Desktop, um contêiner comum alcança um serviço do Windows que escuta só em 127.0.0.1. O serviço vê a conexão chegando de **127.0.0.1**. A regra "só aceito conexões deste computador" não distingue o Windows de um contêiner.

Medido em 17/12/2026 com Docker 29.10.1 sobre WSL 2, a camada de Linux do Windows.

## O que foi medido

| De onde | Para onde | Resultado |
|---|---|---|
| Contêiner comum | Serviço em 127.0.0.1 do Windows, por `host.docker.internal` | Conecta, com origem 127.0.0.1 |
| Contêiner em rede interna | `host.docker.internal` pelo nome | Não resolve |
| Contêiner em rede interna | O endereço do Windows, direto | Sem rota |
| Contêiner em rede interna | Um site da internet | Não resolve |
| Contêiner em rede interna, sem a opção `isolated` | O gateway da rede | Responde, recusando as portas testadas |

O nome `host.docker.internal` existe no Docker Desktop para o contêiner falar com a máquina. A surpresa é a origem. Uma imagem de terceiros em rede comum alcança o chat, o modelo e qualquer painel local sem senha. Ela também escreve os cabeçalhos `Host` e `Content-Type` que quiser. As conferências do [capítulo 2](02-portaria-do-modelo.md) contra páginas da web não a detêm: elas dependem de o navegador ser honesto.

Consequências:

- **Serviço local com dado pessoal precisa de chave**, mesmo em 127.0.0.1.
- A chave tem de ficar **fora de qualquer pasta montada** no contêiner.
- Contêiner que não precisa do Windows deve ir para uma rede interna.

## Como isolar

O projeto isolava agentes de código, que executam comandos por conta própria. O desenho serve para outros programas em que você não confia:

```
agente ──rede interna──► porteiro ──rede comum──► serviço do modelo no Windows
 (sem rota para fora)    (lista fechada)
```

1. **Rede interna** (`--internal`, com gateway `isolated`). O agente fica sem internet, sem Windows e sem a máquina do Docker.
2. **Um porteiro** nas duas redes: um pequeno proxy com destino fixo e lista fechada de rotas. Ele põe a chave do modelo, que o agente nunca vê, e descarta `Authorization`, `Origin`, `Cookie` e `X-Forwarded-*` vindos do agente.
3. **Contêiner magro:** usuário sem privilégio, `--cap-drop ALL`, `no-new-privileges`, raiz só de leitura, limite de memória, de processador e de processos. Uma pasta montada, sem o socket do Docker e sem porta publicada.

Preparar rede e porteiro levou 479 ms na mediana de dez vezes, e a execução inteira de um agente ganhou cerca de 1,6 s.

Teste o isolamento **pelos dois lados**: a mesma porta que falha de dentro da rede interna tem de responder a um contêiner comum.

## O que isso não resolve

- **O porteiro alcança mais do que repassa.** Ele está na rede comum. Só o código dele limita o destino.
- **Uma busca na web é uma saída.** Se o agente pode pedir a leitura de um endereço, pode pôr dados da pasta nesse endereço. A política adotada foi só ler páginas que já apareceram numa busca, num link escrito pela pessoa ou numa página lida. Ela estreita o vazamento sem fechá-lo: o texto da própria busca também sai.
- **O leitor de páginas pode virar ponte para dentro.** Um serviço que busca endereços a pedido precisa recusar os internos: 127.0.0.1, a rede da casa, a rede privada, e nomes que resolvem para eles. Confira o endereço no momento da conexão e a cada redirecionamento.
- **O que o agente escreve roda fora se você rodar.** Testes, ganchos do git e scripts do `package.json` da pasta viram código não confiável no Windows.
- **Contêiner divide o núcleo com a máquina do Docker**, que enxerga o disco do Windows. A fuga do contêiner não foi testada.

Para contêiner de dependência, como o buscador local, valeu também: porta publicada só em `127.0.0.1`, imagem fixada pelo resumo (digest) em vez de só pela etiqueta, disco só de leitura e nenhum privilégio extra.

O desenho completo da caixa está em [ia-local-agentes-de-codigo](https://github.com/JoaoPedroASeco/ia-local-agentes-de-codigo). O que um texto malicioso consegue fazer com um agente, e quais defesas foram medidas, está em [ia-local-agentes-proativos](https://github.com/JoaoPedroASeco/ia-local-agentes-proativos).
