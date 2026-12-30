# 7. Lista de conferência e desmonte

## Antes de deixar no ar

### Serviço

- [ ] O programa não descende do terminal, do editor nem do agente que o criou (linhagem conferida).
- [ ] Roda com permissão comum, sem senha guardada.
- [ ] Derrubado de propósito, voltou. O tempo foi anotado.
- [ ] O comando de parar desativa a tarefa, encerra a árvore inteira e confere que nada sobrou.
- [ ] Reiniciar logo depois de parar funciona.
- [ ] A porta ocupada por outro programa causa recusa, sem derrubar ninguém.
- [ ] O registro tem limite de tamanho.
- [ ] Está escrito o que acontece depois de reiniciar o computador sem ninguém entrar na conta.

### Rede local

- [ ] Todo serviço escuta em 127.0.0.1. Confira com `Get-NetTCPConnection -State Listen`, sem confiar na configuração.
- [ ] `Host`, `Origin` e `Sec-Fetch-Site` são conferidos em cada pedido.
- [ ] Escrita exige `POST` com `Content-Type: application/json`. Leitura (`GET`) não muda nada nem dispara trabalho pesado.
- [ ] Há chave de cliente, em arquivo fora do repositório e fora das pastas montadas em contêiner.
- [ ] Rotas de depuração do servidor do modelo estão fechadas.
- [ ] Contêiner que não precisa do Windows está em rede interna.

### Placa e limites

- [ ] Um árbitro só decide quem usa a placa. Toda pausa automática tem prazo.
- [ ] Pedido tem tempo máximo, e o cancelamento chega ao modelo.
- [ ] Gasto pago tem trava antes da chamada **e** limite na conta do provedor.

### Acesso de fora

- [ ] O endereço é alcançável só pela rede privada. O modo público está desligado.
- [ ] A conta é conferida em cada pedido, e os casos da [tabela de testes](03-acesso-de-fora.md#o-que-testar-antes-de-confiar) passaram.
- [ ] Existe um jeito de desligar na hora, já testado.
- [ ] Segundo fator no provedor de login e aprovação de aparelhos ligados.

### Dados e versões

- [ ] A cópia é aberta e comparada com o original. Uma restauração de ensaio já foi feita.
- [ ] Existe cópia fora do disco principal, cifrada se sair da máquina.
- [ ] O programa recusa banco de versão mais nova.
- [ ] Versões fixadas e sha256 conferido.

### Vigia

- [ ] A vigia não mora dentro de uma peça vigiada.
- [ ] Toda mudança de configuração deixa registro.
- [ ] O aviso de queda chega com a máquina desligada.

## Desmontar

A ordem abaixo foi derivada dos comandos do projeto. O relato do desmonte real, de 30/12/2026, fica em [ia-local-decisoes](https://github.com/JoaoPedroASeco/ia-local-decisoes).

1. **Feche o acesso de fora primeiro.** Apague o arquivo que liga o acesso remoto, depois `tailscale serve reset`. Confirme com `tailscale serve status` e tentando abrir pelo celular.
2. **Desligue as rotinas** da central e espere a fila esvaziar.
3. **Faça a última cópia e confira-a.** Decida o que guardar: conversas, banco do assistente, medições. Leve para outro disco.
4. **Remova os serviços**, do que depende para o que é dependido: chat, busca, assistente, plataforma. `servico.ps1 remover <nome>` encerra a árvore e apaga a tarefa. O supervisor do assistente tem o próprio `-Remover`.
5. **Apague contêineres, redes, volumes e imagens** do projeto. Volume não sai junto com o contêiner.
6. **Procure sobras:** tarefas na pasta do Agendador, portas em escuta, processos `llama-server`, `node` e `python`, programas que se registraram para abrir com o Windows.
7. **Revogue credenciais.** Chaves de API paga no painel do provedor, sessões abertas por pontes de mensagens, aparelhos que não fazem mais parte da rede privada. Apagar o arquivo local não invalida a chave.
8. **Só então apague** modelos, bibliotecas e pastas de dados.
9. **Reinicie, entre na conta e repita o passo 6.**

Guarde os scripts de instalação e as medições: são o que permite refazer.
