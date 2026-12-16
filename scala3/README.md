# Atividade 2.2 — Problemas clássicos de concorrência (Scala 3)

**Aluno:** Caio Arthur Cardozo Da Silva  
**Linguagem:** Scala 3  
**Versões:** Scala 3.3.6 e sbt 1.10.7

## Introdução

Concorrência é a execução de múltiplas tarefas cujos períodos de execução podem se sobrepor. Ela permite aproveitar melhor os recursos do computador, mas exige cuidado quando diferentes threads acessam recursos compartilhados. Sem coordenação, podem ocorrer condições de corrida, inconsistência de dados, deadlocks e starvation.

Esta implementação apresenta quatro problemas clássicos usando recursos da biblioteca padrão da JVM.

## 1. Jantar dos filósofos

Cinco filósofos compartilham uma mesa circular e precisam dos dois garfos adjacentes para comer. Se todos pegarem primeiro o garfo do mesmo lado, cada um pode ficar esperando pelo segundo, formando um deadlock.

Cada garfo é representado por um `ReentrantLock`. Quatro filósofos pegam primeiro o garfo esquerdo e depois o direito; o quinto inverte a ordem. Essa assimetria quebra a espera circular necessária para o deadlock. Os locks são liberados em blocos `finally`.

O programa cria cinco threads e cada filósofo realiza três refeições.

## 2. Produtor-consumidor

Um produtor gera itens e os coloca em um buffer compartilhado. Um consumidor retira os itens. O produtor não pode inserir quando o buffer está cheio, e o consumidor não pode retirar quando está vazio.

A solução usa uma `ArrayBlockingQueue` com capacidade cinco. O método `put` bloqueia quando a fila está cheia e `take` bloqueia quando está vazia. Um produtor gera dez itens e envia um valor especial de encerramento ao terminar.

## 3. Leitores e escritores

Vários leitores podem acessar simultaneamente uma informação, mas a escrita precisa ser exclusiva.

Dois semáforos coordenam o acesso. `mutex` protege o contador de leitores ativos. O primeiro leitor bloqueia `recurso`, impedindo escritores de entrar; o último leitor libera esse recurso. Um escritor adquire `recurso` antes de alterar o dado e o libera ao terminar.

**Limitação:** essa estratégia permite leituras simultâneas e escrita exclusiva, mas não garante justiça entre leitores e escritores. Em determinadas condições, escritores podem sofrer starvation. Uma política justa exigiria coordenação adicional.

## 4. Barbeiro dorminhoco

A barbearia possui um barbeiro e três cadeiras de espera. Se não houver clientes, o barbeiro dorme. Quando um cliente chega, ele sinaliza que há trabalho. Se as cadeiras estiverem ocupadas, o cliente vai embora.

A sala de espera é uma fila limitada a três clientes. O semáforo `mutex` protege as operações sobre a fila e `clientesProntos` avisa ao barbeiro que há trabalho. Cada cliente possui seu próprio `CountDownLatch`, garantindo que somente o cliente efetivamente atendido receba a confirmação de conclusão. Um cliente especial encerra o expediente depois que todos os clientes terminam.

## Como executar

É necessário ter um JDK compatível com Scala 3 e o sbt instalado. No terminal, entre na pasta `scala3` e execute um dos comandos:

```bash
sbt "runMain concorrencia.JantarFilosofos"
sbt "runMain concorrencia.ProdutorConsumidor"
sbt "runMain concorrencia.LeitorEscritor"
sbt "runMain concorrencia.BarbeiroDorminhoco"
```

A ordem das mensagens pode variar entre execuções, pois as threads concorrem pelo processador e pelos recursos compartilhados.

## Considerações finais

Os quatro problemas demonstram diferentes formas de coordenar threads e recursos compartilhados. Locks e semáforos controlam regiões críticas; filas bloqueantes simplificam a comunicação entre produtor e consumidor; mecanismos de sinalização coordenam a conclusão de tarefas. A solução deve evitar condições de corrida e deadlocks e também considerar justiça e starvation.
