# 1. Serviços no Windows sem administrador

**Resultado:** uma tarefa do Agendador de Tarefas, chamada a cada minuto e com repetição ignorada enquanto o programa roda, mantém um serviço no ar com as permissões comuns do usuário. Ela sobrevive ao fechamento do terminal ou do editor.

## O problema

Um servidor aberto por um terminal é filho desse terminal. Fechou a janela, ele cai. O mesmo vale para o servidor que um editor ou um agente de código abre para mostrar uma prévia: ele vive enquanto aquele programa quiser.

A pergunta é **quem é o pai do processo**. No arranjo final, a linhagem era esta, da folha para a raiz:

```
llama-server < powershell < node < cmd < conhost < svchost
```

O `svchost` é o próprio Windows (o Agendador). Confira a linhagem num teste, em vez de supor.

## A tarefa

```powershell
# $lancador é um .cmd que entra na pasta, chama o programa e guarda a saída num registro
$acao = New-ScheduledTaskAction -Execute "$env:SystemRoot\System32\conhost.exe" `
  -Argument ('--headless cmd.exe /d /c "{0}"' -f $lancador) -WorkingDirectory $pasta
$gatilho = New-ScheduledTaskTrigger -Once -At (Get-Date).Date `
  -RepetitionInterval (New-TimeSpan -Minutes 1)
$ajustes = New-ScheduledTaskSettingsSet -MultipleInstances IgnoreNew `
  -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries `
  -DontStopIfGoingOnBatteries -StartWhenAvailable
$quem = New-ScheduledTaskPrincipal -LogonType Interactive -RunLevel Limited `
  -UserId ([Security.Principal.WindowsIdentity]::GetCurrent().Name)
Register-ScheduledTask -TaskPath '\Locais\' -TaskName $nome -Action $acao `
  -Trigger $gatilho -Settings $ajustes -Principal $quem -Force
```

O que cada escolha faz:

| Opção | Motivo |
|---|---|
| Gatilho a cada minuto | Serve de partida e de conserto: se o programa caiu, a chamada seguinte o abre |
| `IgnoreNew` | Com o programa de pé, a chamada nova é descartada |
| Tempo máximo zero | O Agendador não encerra a tarefa por duração |
| `RunLevel Limited` e `Interactive` | Permissão comum, sessão do usuário, nenhuma senha guardada |
| `conhost --headless` | Nenhuma janela na tela |
| Pasta própria (`\Locais\`) | Achar e remover tudo depois, sem tocar em tarefas alheias |

O script completo é o `servicos/servico.ps1` do repositório [ia-local](https://github.com/JoaoPedroASeco/ia-local). Os serviços ficam declarados num JSON com nome, pasta, comando, porta e endereço de saúde. Ele roda também tarefas avulsas longas, como uma bateria de medições.

## Parar é tão importante quanto subir

Um serviço que volta sozinho precisa de uma ordem de parada que ele respeite. A sequência que funcionou:

1. **Desativar a tarefa**, senão o Agendador reabre o programa no minuto seguinte.
2. **Encerrar a árvore inteira** (`taskkill /PID <raiz> /T /F`). Encerrar só a tarefa não basta: `Stop-ScheduledTask` matou o `conhost` e deixou os filhos órfãos, rodando.
3. **Encerrar a instância da tarefa**, para uma partida logo em seguida não ser ignorada.
4. **Conferir** que nenhum processo do serviço sobrou.

Para saber o que é seu, o script procura o `cmd.exe` cuja linha de comando contém o caminho do lançador. Número de processo guardado em arquivo é frágil: o Windows reaproveita números.

**Nunca derrube o que não foi aberto por ali.** Com a porta ocupada por outro programa, o script recusa a partida e diz quem está nela.

## Quanto tempo leva para voltar

Medido derrubando os processos de propósito:

| O que foi derrubado | Tempo até responder | Quando |
|---|---|---|
| Serviço de mentira, na bateria de testes | 11 a 15 s | dezembro de 2026 |
| Chat | 9 s | 18/12/2026 |
| Plataforma do modelo | 62 s | 18/12/2026 |
| Assistente, reaberto pelo supervisor próprio | 6 s | 11/12/2026 |
| O próprio supervisor, reaberto pelo Agendador | 10 a 40 s | 11/12/2026 |

A documentação prometia até 1 minuto. Conte com cerca de um minuto mais o tempo de o programa abrir: o Agendador confere por minuto e a partida vem depois. São poucas medições: leia como ordem de grandeza.

## Quando vale um supervisor próprio

O Agendador vê se o processo existe. Ele não vê um processo travado. O assistente tinha um supervisor em Node, o **vigia**, aberto pelo Agendador, que fazia o resto:

- perguntava ao programa se estava vivo a cada 30 segundos e o encerrava depois de 3 falhas seguidas;
- reabria com espera crescente (de 2 segundos a 1 minuto) quando o programa caía logo depois de abrir, para não entrar em laço;
- atendia pedidos por arquivo: enquanto existisse `vigia.pausa`, o programa ficava parado; `vigia.reiniciar` pedia um reinício;
- conferia as dependências e tentava reabri-las no máximo a cada 5 minutos.

O controle por arquivo funciona de qualquer programa e foi o que permitiu trocar de versão com segurança ([capítulo 5](05-copias-e-versoes.md)).

## Armadilhas

**Reinício que para e não volta.** Com `IgnoreNew`, um pedido de partida feito enquanto o Agendador ainda conta a instância anterior é descartado **sem erro**. Aconteceu num reinício com muita memória para liberar. O conserto foi encerrar a instância na parada e, na partida, pedir de novo aos 10 e aos 25 segundos se nenhum processo apareceu.

**PowerShell 5.1**, o que vem com o Windows:

- `$PSScriptRoot` vem vazio nos valores padrão do `param` quando o script é chamado com `-File`. Resolva o caminho no corpo do script.
- Script com acento precisa ser salvo em UTF-8 **com** a marca inicial (BOM). O `.cmd` que ele gera precisa ser gravado **sem** ela.
- Com a tarefa desativada, o campo `State` mostra `Disabled` mesmo que uma instância ainda viva.

**O lançador `.cmd`:**

- O `cmd` lê o arquivo aos poucos. Reescrever o lançador de um serviço de pé faz o `cmd` continuar no meio de outro texto. Mudança de comando só vale na partida seguinte.
- `%` no comando precisa ser escrito `%%`.
- Para o registro pegar a saída inteira de `a & b`, o comando vai numa sub-rotina, e a chamada dela é que é redirecionada.

## O limite do método

**Sem alguém entrar na conta do Windows, nada sobe.** Isso vem do tipo de logon escolhido, `Interactive`, e vale para qualquer sistema montado assim: depois de um reinício, tudo espera a primeira entrada.

As saídas têm preço:

- **Tarefa que roda sem usuário conectado, ou serviço do Windows.** Passa a rodar na Sessão 0, separada da tela. O acesso à placa GeForce ali tem relatos contraditórios nos fóruns da NVIDIA ([um diz que não funciona](https://forums.developer.nvidia.com/t/cuda-from-a-windows-service/35546), [outro depende de driver e de login](https://forums.developer.nvidia.com/t/windows-service-failed-to-detect-and-read-properties-all-gpus-by-cudagetdevicecount-and-getpro/32579)), e não se achou documento atual que decida. Teste antes de contar com isso.
- **Entrada automática na conta.** Resolve a partida e deixa a máquina aberta para quem estiver na frente dela.

A volta depois de reiniciar o computador inteiro não foi testada.
