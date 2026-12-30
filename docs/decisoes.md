# Decisões

## Agendador de Tarefas em vez de serviço do Windows

- **Por quê:** dispensa administrador e senha, roda na sessão em que a placa e a detecção de tela cheia funcionam, e já vem com o sistema.
- **Descartado:** NSSM (sem atualização significativa há anos, segundo [um comparativo de 2026](https://earezki.com/ai-news/2026-01-26-servy-vs-nssm-vs-winsw/)); [WinSW](https://github.com/winsw/winsw), ativo, com versão 2.15.0 em 12/12/2026, mas que levaria o servidor à Sessão 0; Linux no WSL com systemd, uma camada a mais.
- **Evidência:** 35 conferências automáticas com o Agendador de verdade e quedas provocadas ([capítulo 1](01-servicos-no-windows.md)).
- **Mudaria com:** exigência de subir sem ninguém na conta, ou prova de que a placa funciona na Sessão 0.

## Portaria própria em vez do modo roteador do llama.cpp

- **Por quê:** era preciso ceder a placa, contar uso e encerrar o processo ao descarregar.
- **Descartado:** o modo roteador, que tinha [defeitos abertos no Windows](https://github.com/ggml-org/llama.cpp/issues/32580) e está fora do escopo da [política de segurança do projeto](https://github.com/ggml-org/llama.cpp/security). O llama-swap, que também usa um processo por modelo, inspirou o desenho.
- **Evidência:** 41 testes com servidor falso e 13 de 13 casos com o modelo real em 16/12/2026.
- **Mudaria com:** mais de uma placa ou de uma pessoa. Aí, um servidor pronto e mantido por mais gente.

## Encerrar o processo em vez de usar o modo de sono

- **Por quê:** o sono deixava cerca de 158 MB presos na placa. Ele também teve uma falha de memória, [CVE-2026-43631](https://nvd.nist.gov/vuln/detail/CVE-2026-43631), cujo [mecanismo foi consertado](https://github.com/ggml-org/llama.cpp/pull/32133) no build b12340. A ligação entre os dois é inferida: o projeto não cita o número.
- **Mudaria com:** a [questão em aberto](https://github.com/ggml-org/llama.cpp/issues/25570) resolvida.

## Pausas com chave e prazo

- **Por quê:** vários programas pediam a placa e qualquer um podia cair segurando-a.
- **Evidência:** 72% de perda na leitura com dois modelos na placa ([capítulo 2](02-portaria-do-modelo.md#ceder-a-placa)).
- **Mudaria com:** memória de vídeo que coubesse os dois ao mesmo tempo.

## Rede privada em vez de endereço público

- **Por quê:** uso de uma pessoa só; um erro no programa não encontra a internet do outro lado.
- **Descartado:** Funnel (público, sem identidade), Cloudflare com Access (exige domínio e a empresa vê o tráfego), ngrok gratuito (limites e página de aviso).
- **Mudaria com:** a necessidade de abrir de um aparelho em que não se pode instalar nada.

## Promoção de versão sempre manual

- **Por quê:** o portão mede velocidade e uma prova curta, e já errou uma vez por medir sem uma opção.
- **Descartado:** promoção automática. O [Red Hat OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/controlled-deployment_distributed-inference) também deixa a promoção e a volta para uma pessoa.
- **Mudaria com:** um histórico longo em que o portão e o uso concordassem.

## Trava de gasto no programa que gasta

- **Por quê:** só ele consegue recusar antes de enviar. A central apenas avisa.
- **Mudaria com:** mais de um programa pagante. Aí, uma saída única para as chamadas pagas.

## A central dentro do chat

- **Por quê:** reaproveitava tela, acesso remoto e supervisão.
- **Avaliação:** foi errado para a parte de vigia, pelo [ponto cego](06-central.md#o-ponto-cego). Tela e operações podem ficar no chat; a vigia deve sair.
