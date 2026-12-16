# Atividade 2.2 — Problemas clássicos de concorrência (Scala 3)

**Aluno:** Caio Arthur Cardozo Da Silva  
**Linguagem:** Scala 3  
**Versões:** Scala 3.3.6 e sbt 1.10.7

> **Relato completo:** [acesse o relato da atividade](relato.md), com explicações, códigos-fonte completos dos quatro problemas e instruções individuais de execução.

## Introdução

Concorrência é a execução de múltiplas tarefas cujos períodos de execução podem se sobrepor. Ela permite aproveitar melhor os recursos do computador, mas exige cuidado quando diferentes threads acessam recursos compartilhados. Sem coordenação, podem ocorrer condições de corrida, inconsistência de dados, deadlocks e starvation.

Esta implementação apresenta quatro problemas clássicos usando recursos da biblioteca padrão da JVM. Os códigos-fonte estão organizados individualmente na pasta `src/main/scala/concorrencia` e também são apresentados integralmente no [relato](relato.md).

## Problemas implementados

1. **Jantar dos Filósofos:** cinco filósofos, três refeições por filósofo e locks (`ReentrantLock`) para controlar os garfos compartilhados. A ordem de aquisição é invertida para o último filósofo para evitar espera circular.
2. **Produtor-Consumidor:** uma fila bloqueante (`ArrayBlockingQueue`) com capacidade cinco, um produtor e um consumidor, com dez itens e sinal de encerramento.
3. **Leitores e Escritores:** semáforos para permitir leituras simultâneas e escrita exclusiva. A estratégia não garante justiça entre leitores e escritores e pode causar starvation de escritores.
4. **Barbeiro Dorminhoco:** fila de espera com três lugares, semáforos para sincronização e um `CountDownLatch` individual para cada cliente.

## Como executar

É necessário ter um JDK compatível com Scala 3 e o sbt instalado. No terminal, entre na pasta `scala3` e execute um dos comandos:

```bash
sbt "runMain concorrencia.JantarFilosofos"
sbt "runMain concorrencia.ProdutorConsumidor"
sbt "runMain concorrencia.LeitorEscritor"
sbt "runMain concorrencia.BarbeiroDorminhoco"
```

A ordem das mensagens pode variar entre execuções, pois as threads concorrem pelo processador e pelos recursos compartilhados.

## Vídeos de demonstração

As gravações de execução dos programas estão disponíveis no YouTube:

1. [Assistir à demonstração 1](https://youtu.be/9B6iyij0q30?is=j91Vde7UIW5AFcn3)
2. [Assistir à demonstração 2](https://youtu.be/g5a_MXNy5X4?is=7EW6Qv8RSViXKSO8)
3. [Assistir à demonstração 3](https://youtu.be/ATrfTXgRNqA?is=aHnsolKOze1rlop9)
4. [Assistir à demonstração 4](https://youtu.be/pWEFOVZ42LA?is=gnmzVXS29DYVQbGk)

## Considerações finais

Os quatro problemas demonstram diferentes formas de coordenar threads e recursos compartilhados. Para a explicação detalhada, os códigos completos e os comandos de execução de cada solução, consulte o [relato da atividade](relato.md).
