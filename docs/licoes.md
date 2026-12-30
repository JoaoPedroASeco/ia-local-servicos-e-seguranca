# Lições

Erros do projeto e o que cada um ensinou. Os detalhes estão nos capítulos indicados.

## Serviços

- **Uma prévia não é um serviço.** Os primeiros servidores eram abertos por um terminal ou pela prévia de um agente de código e caíam com eles. Pergunte quem é o pai do processo no primeiro dia. ([1](01-servicos-no-windows.md))
- **Pedido ignorado sem erro é o pior tipo de falha.** Depois de mandar, confira o efeito e tente de novo.
- **Teste contra o mecanismo de verdade.** A bateria usa o Agendador real, em pasta, portas e estado próprios. O descarte silencioso é comportamento dele, e um simulado não o teria.

## Placa e portaria

- **Memória livre informada pode mentir.** 7.170 MiB no papel contra 600 de verdade. Use a memória total, reserve uma parte e meça o pico. ([2](02-portaria-do-modelo.md))
- **Meça a configuração inteira.** O portão mediu sem uma opção e subestimou uma build 8,3% melhor.
- **Ganho de medição sintética encolhe com uso real.** Uma configuração escolhida por leitura 27% a 31% mais rápida empatou com a anterior quando um agente de código fez tarefas de verdade (uma rodada, com outros programas abertos).

## Segurança

- **Endereço local não é fronteira.** O navegador e os contêineres estão do lado de dentro. ([2](02-portaria-do-modelo.md), [4](04-conteineres.md))
- **As proteções precisam ser as mesmas em todos os serviços.** A busca conferia `Sec-Fetch-Site`; a plataforma, não. Uma função comum teria evitado a diferença.
- **Confie num cabeçalho só se souber quem o escreveu.** A identidade do intermediário vale porque a porta não é alcançável por outro caminho.

## Dados

- **Código e banco voltam juntos.** O programa antigo deve recusar o banco novo em vez de tentar. ([5](05-copias-e-versoes.md))
- **A cópia para a volta deve sair com o programa parado.** O procedimento copiava antes da pausa.

## Operação

- **Um aviso sem recibo não distingue "não chegou" de "não interessou".** O envio de avisos não guardava o resultado, então não dava para saber se o canal funcionava.
- **Registro parcial engana.** O histórico guardava operações e omitia mudanças de limite. ([6](06-central.md))
- **O mesmo valor não pode ter dois sentidos.** Zero era "recuse tudo" num lugar e "sem limite" em outro.
- **O teste de um painel nunca deve operar o sistema real.** A instância de teste subia com as operações desligadas por variável de ambiente e só lia.
