# 3. Acesso de fora, só para os próprios aparelhos

**Decisão:** para uma pessoa só, usar uma rede privada entre os próprios aparelhos (Tailscale Serve), manter o programa escutando em 127.0.0.1 e conferir a conta **em cada pedido**. O endereço nunca fica público.

## As opções

Conferidas nas páginas oficiais em 17/12/2026, salvo indicação. Planos gratuitos mudam.

| Opção | Quem alcança o endereço | Quem confere a identidade | O que pesa |
|---|---|---|---|
| [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve) | Só aparelhos da sua rede privada | O Tailscale entrega a conta num cabeçalho; seu programa decide | Exige o aplicativo em cada aparelho. Plano pessoal gratuito para até 6 usuários |
| [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel) | A internet inteira | Ninguém: chega sem identidade | Seu programa precisa de login próprio |
| Cloudflare Tunnel com Access | Público, com login na frente | A Cloudflare | Exige domínio ativo na Cloudflare. A criptografia termina na borda deles, que vê o conteúdo |
| ngrok, plano gratuito | Público | OAuth para até 3 usuários | 1 GB e 20 mil pedidos por mês, com página de aviso no navegador |

Ressalvas da tabela:

- O ponto sobre a Cloudflare ver o conteúdo vem de comparativos de concorrentes ([NetBird](https://netbird.io/knowledge-hub/netbird-reverse-proxy-vs-cloudflare), [Tailscale](https://tailscale.com/compare/cloudflare-access)), que concordam entre si e têm interesse no assunto.
- Os números do ngrok foram anotados sem guardar o endereço da página.

O Serve ganhou porque um erro no programa fica exposto só aos aparelhos da rede. Com endereço público, fica exposto à internet inteira. O risco é concreto: numa [amostra de 7.675 servidores Ollama expostos](https://labs.cloudsecurityalliance.org/research/csa-research-note-exposed-ollama-third-party-occupation-2026/) (Rapid7, novembro de 2026), 54,8% tinham nomes de modelo que sugerem uso por terceiros. O estudo olhou só os nomes, numa única chamada, e não prova invasão.

## O caminho de um pedido

```
celular ──rede privada──► Tailscale do PC ──127.0.0.1──► chat ──127.0.0.1──► assistente
                          (põe a conta)                  (confere a conta)
```

Publicar é um comando: `tailscale serve --bg 4400`. O assistente não era publicado: o chat repassava os pedidos dele, com uma trava só para manter.

## O que o programa confere

A regra mora num módulo de menos de cem linhas (`chat/remoto.mjs`, no [ia-local](https://github.com/JoaoPedroASeco/ia-local)):

1. **É local mesmo?** Só se o `Host` é 127.0.0.1 ou localhost **e** não há nenhum cabeçalho que um intermediário acrescenta (`X-Forwarded-*`, `Tailscale-*`, `Forwarded`, `Via`). Sem a segunda metade, um pedido de fora entregue com o endereço local passaria por local.
2. **O acesso remoto está ligado?** Só com um arquivo de configuração presente, relido a cada pedido. **Apagar o arquivo desliga tudo na hora**, sem reiniciar nada. Arquivo inválido conta como desligado.
3. **A conta é a esperada?** O cabeçalho `Tailscale-User-Login` precisa ser igual ao do arquivo. Pedido sem ele é recusado, o que cobre o Funnel e os aparelhos com etiqueta, que não trazem conta.
4. **O pedido saiu da própria página?** Um site malicioso aberto no celular chegaria com a identidade certa, porque o aparelho é o certo. Por isso a escrita exige a origem exata do endereço remoto, e a API recusa pedido marcado pelo navegador como vindo de outro site.

### Cabeçalho forjado

O Serve [descarta o cabeçalho de identidade mandado pelo cliente](https://tailscale.com/docs/features/tailscale-serve) e põe o verdadeiro. Essa garantia vale só para o que passa por ele. Quem alcança a porta por outro caminho escreve o cabeçalho que quiser. Daí a regra: **o programa que confia nesse cabeçalho precisa escutar só em 127.0.0.1**. Em todas as interfaces, qualquer aparelho da rede da casa se passaria pela conta certa. Um programa ou contêiner na mesma máquina ainda consegue forjar ([capítulo 4](04-conteineres.md)).

### Ao repassar para outro programa

O chat tirava os cabeçalhos do Tailscale, reescrevia `Host` e `Origin` para os do assistente e **recusava a escrita de origem errada antes de repassar**. A ordem importa. Com a origem reescrita, o programa de trás não tem como saber que o pedido veio de outro site.

## O que testar antes de confiar

A bateria do chat fazia o papel do Serve e cobria estes casos. Repita também com pedidos reais pelo endereço publicado:

| Pedido | Resposta esperada |
|---|---|
| Conta certa, nome certo | 200 |
| Outra conta | 403 |
| Sem identidade | 403 |
| Endereço local com cabeçalho de intermediário e sem conta | 403 |
| Outro nome de host | 403 |
| Escrita sem origem, com origem de outro site ou com origem local | 403 |
| Leitura da API marcada como de outro site | 403 |
| Arquivo de configuração apagado ou inválido | 403 |
| Acesso local, em todos os casos acima | 200 |

A recusa de uma segunda conta foi testada só com pedidos simulados. Também teste de fora com o cabeçalho de identidade forjado: ele deve chegar trocado pela sua conta verdadeira.

## Recomendações para a conta

A conta da rede privada vira a chave de tudo. Então:

- **Ligue o segundo fator** no provedor de login (Google, Microsoft, GitHub ou outro). O Tailscale herda o segundo fator de lá.
- **Ligue a aprovação de aparelhos.** Senha vazada sozinha deixa de bastar para pôr um aparelho novo na rede.
- **Confira a validade da autorização** de cada aparelho e decida se um computador sempre ligado deve renová-la à mão.
- **Revise o que mais escuta nessa rede.** Programas que abrem porta em todas as interfaces passam a ser alcançáveis pelos aparelhos dela, se o firewall deixar.

O Tailscale tem um [modo para manter a conexão sem ninguém na conta do Windows](https://tailscale.com/docs/how-to/run-unattended). Com serviços no Agendador, a rede estaria de pé e os programas não ([capítulo 1](01-servicos-no-windows.md)).
