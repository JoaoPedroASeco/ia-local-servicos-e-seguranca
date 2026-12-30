# 6. A central: saúde, operação e gasto

**Resultado:** uma tela única mostrava como cada programa estava, permitia um conjunto pequeno de operações e guardava os limites. Ela unia a operação e deixava cada programa independente. O defeito de desenho foi morar dentro do chat, uma das peças que ela vigiava.

A saúde, a fila e as rotinas eram dela. Os limites eram aplicados por quem gasta, e as operações, pelo script de serviços e pelas rotas de cada programa.

## Saúde que diz alguma coisa

- **Três estados.** No ar, fora do ar e **parado sob demanda**. O motor de imagem só ligava quando havia pedido; tratar isso como falha ensinaria a ignorar o alarme.
- **Registrar mudanças em vez de leituras.** Cada queda e cada volta viravam uma linha. Depois de um reinício, a central comparava com o último estado gravado, para não repetir a mesma queda nem perder uma volta.
- **Falha da vigia não é falha do vigiado.** O comando que confere o acesso remoto passou de 5 segundos com a máquina ocupada, e a tela acusou "programa não encontrado". O prazo subiu para 15 segundos, e cada causa ganhou a própria mensagem: demorou, não existe ou respondeu outra coisa.
- **Responder não prova que funciona.** O buscador local respondia bem à conferência mesmo com um dos buscadores de origem devolvendo verificação contra robôs. Se a entrega importa, meça a última entrega.

## Operações de lista fechada

Cada peça declarava as operações que aceitava. Qualquer outra coisa recebia erro 400. Nenhum texto vindo da tela virava comando. Cada operação gravava hora, **quem mandou** (este computador, o celular ou o nome da rotina), resultado e duração. As que interrompem algo pediam confirmação.

O registro tinha um furo: só passava por ele o que era "operação". Mudar um limite, ligar uma rotina ou cancelar um trabalho **não deixava linha**. Registre toda escrita, com o valor antigo e o novo.

## Rotinas que só ligam depois de um teste

Rotina nascia desligada. O botão de ligar era recusado até uma rodada de teste terminar bem. Outras regras:

- uma tentativa por dia, para uma falha não virar laço;
- tempo máximo por trabalho (45 minutos por padrão); estourou, a árvore de processos é encerrada;
- trabalho que usa a placa espera por até 2 horas e depois é pulado, com o motivo registrado;
- trabalho interrompido por queda do chat fica marcado como erro.

Em 18/12/2026 foram ligadas duas rotinas: a cópia do banco do chat e uma bateria de 140 testes que não usam a placa. Em 19/12 entrou a prova rápida semanal do modelo. Só os resultados da prova rápida estão no repositório do código.

## Teto de gasto com modelo pago

O assistente podia pedir uma segunda opinião a um modelo pago. O teto padrão era de US$ 1 por dia e US$ 10 por mês, e valia assim:

- a trava ficava **em volta da chamada paga**, no programa que gasta. Estourado o teto, a chamada era recusada antes de sair do computador;
- o gasto vinha da tabela que registra cada chamada, a mesma mostrada na tela;
- a central guardava o valor, entregava ao assistente e mostrava **se ele aceitou**: aplicado, sem suporte ou falhou. Um limite que ninguém aplica precisa parecer o que é.

Dois cuidados de quem for copiar:

- **O teto é conferido antes da chamada, com o que já foi gasto.** O custo da chamada em curso ainda não entrou na conta, então a última pode passar um pouco do limite, e chamadas simultâneas podem passar mais. Ponha também um limite na conta do provedor.
- **Zero tinha dois sentidos.** No teto de gasto, zero recusava tudo. Nos limites da plataforma, zero desligava o limite. Escolha um só sentido e escreva-o ao lado do campo.

## O ponto cego

A central rodava dentro do chat porque ele já tinha tela, acesso remoto e supervisão. O preço:

- com o chat fora do ar, **ninguém registrava** quedas de nada;
- a queda do próprio chat não aparecia no histórico: ao voltar, ele se via no ar e seguia;
- os avisos só existiam na tela que tinha caído.

O assistente resolvia parte disso com uma **batida**: gravava a hora a cada 30 segundos e, ao abrir, comparava com a última. Diferença acima de 2 minutos virava um registro com início e fim, separando parada limpa de queda. Também avisava no celular quando uma peça dele parava.

Numa montagem nova, separe três coisas:

1. **a batida**, dentro de cada programa;
2. **a vigia**, num processo pequeno que não hospeda nada, supervisionado à parte;
3. **o aviso**, por um canal que funcione com a máquina desligada. Só algo fora dela percebe que ela sumiu: um serviço externo que espera um sinal e reclama quando ele falta.

Os itens 2 e 3 são recomendação. Não foram construídos aqui.
