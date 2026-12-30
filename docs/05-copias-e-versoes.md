# 5. Cópias conferidas e troca de versão com volta

**Resultado:** cada cópia do banco era aberta e comparada com o original antes de contar como feita. Versão nova só entrava com uma cópia boa ao lado, e a volta levava código e banco juntos. A troca documentada, em 12/12/2026, deixou o assistente 5 segundos fora do ar.

## Copiar um SQLite em uso

O SQLite, no modo usado aqui, guarda gravações recentes num arquivo ao lado (`-wal`). Copiar o `.db`, o `-wal` e o `-shm` um por um, com o programa gravando, pode juntar pedaços de momentos diferentes. O próprio banco resolve isso:

```sql
VACUUM INTO 'copias/meu-banco-2026-12-12-021500.db';
```

O resultado é um arquivo único e coerente, feito sem parar o programa.

## Conferir

O assistente (`src/backup.ts`, em [ia-local-assistente](https://github.com/JoaoPedroASeco/ia-local-assistente)) fazia, logo depois de copiar:

1. abrir o arquivo como banco, só para leitura;
2. rodar `PRAGMA integrity_check`;
3. comparar a versão do banco e **o número de linhas de cada tabela** com o original;
4. renomear para `.com-defeito` o que não conferisse, para nunca ser confundido com cópia boa.

A comparação de linhas pega o que a checagem de integridade não pega: um banco íntegro e vazio passa nela. A cópia do chat, feita pela central, usava só a checagem de integridade.

Também valeu:

- **Limpar com cuidado.** A rotina apagava só arquivos com o nome exato que ela mesma cria, e só depois de uma cópia boa.
- **Registrar a falha e mostrá-la na tela.** Uma cópia boa com mais de 26 horas já aparecia como atenção.
- **Oferecer uma segunda pasta, com cifra opcional.** Cópia no mesmo disco protege de arquivo corrompido ou apagado por engano. A perda do disco leva o original e a cópia. Com senha, a cópia ia cifrada (AES-256-GCM) e era decifrada de volta para provar que saía idêntica.
- **Restaurar sem apagar.** A restauração conferia a cópia antes de usá-la e guardava o banco atual ao lado.

Ensaie a restauração num arquivo de teste antes de precisar dela.

## Separar onde se desenvolve de onde se roda

O programa no ar carregava o código ao abrir e servia a tela direto do disco. Editar naquela pasta mudava a tela na hora, e um reinício no meio carregaria código pela metade. O desenvolvimento passou para outra pasta do mesmo repositório (um *worktree* do git), com banco e porta de demonstração.

## A troca

1. Na pasta de trabalho: testes e checagem de tipos passando, nada por gravar.
2. Cópia do banco feita pelo próprio programa, conferida.
3. Pausa pelo supervisor: criar o arquivo `vigia.pausa` e esperar a porta parar de responder.
4. Levar o código com avanço direto do ramo (`git merge --ff-only`), que recusa misturar históricos.
5. Apagar o arquivo de pausa. O programa reabre e as migrações do banco rodam na partida, cada uma dentro de uma transação.
6. Conferir a versão do banco, a contagem das tabelas principais, todas as rotas e o registro.

**Um ponto a melhorar:** a cópia do passo 2 sai antes da pausa. O que for gravado entre os dois passos se perde numa volta. Num programa com escrita frequente, faça a cópia com ele já pausado.

## A volta

Voltar só o código não funciona, e isso é de propósito. O banco guarda um número de versão (`PRAGMA user_version`), e **o programa antigo recusa abrir um banco mais novo que ele**. Sem essa recusa, ele gravaria num formato que não conhece.

A volta tem três passos inseparáveis: pausar, voltar o código ao commit anterior e restaurar a cópia do passo 2. O custo é perder o que entrou depois da troca: confira logo e decida cedo.

Não há registro de uma volta completa feita no sistema em uso. A restauração tem testes automáticos.

## O que vem de fora

Atualização também é porta de entrada. Em 2026 o pacote LiteLLM, um intermediário popular para modelos, [teve versões infectadas publicadas](https://osv.dev/vulnerability/MAL-2026-2144) em março e em outubro. Em outubro, etiquetas de imagem como `latest` [apontaram para a imagem infectada](https://github.com/BerriAI/litellm/issues/47826). Daí as regras: versão fixada, arquivo de travamento no repositório, sha256 conferido, imagem pelo resumo e nunca por `latest`, e nenhuma atualização que se promova sozinha.
