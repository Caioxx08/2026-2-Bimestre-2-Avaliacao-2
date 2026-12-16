# Atividade 2.2 — Problemas clássicos de concorrência

## Informações gerais

- **Aluno:** Caio Arthur Cardozo Da Silva
- **Disciplina:** Sistemas Operacionais
- **Linguagem:** Scala 3
- **Versões:** Scala 3.3.6 e sbt 1.10.7

## Objetivo

Implementar soluções para quatro problemas clássicos de concorrência — Jantar dos Filósofos, Produtor-Consumidor, Leitores e Escritores e Barbeiro Dorminhoco — utilizando threads e mecanismos de sincronização disponíveis na plataforma JVM.

## Problemas implementados

| Problema | Estratégia utilizada |
|---|---|
| Jantar dos Filósofos | \`ReentrantLock\` para controlar os garfos compartilhados e inversão da ordem de aquisição para evitar deadlock. |
| Produtor-Consumidor | \`ArrayBlockingQueue\` com capacidade limitada para sincronizar produtor e consumidor. |
| Leitores e Escritores | Semáforos para permitir leituras simultâneas e escrita exclusiva. |
| Barbeiro Dorminhoco | Fila limitada, semáforos e \`CountDownLatch\` individual para coordenar os atendimentos. |

## Organização do projeto

\`\`\`text
scala3/
├── build.sbt
├── README.md
├── relato.md
├── project/
│   └── build.properties
└── src/
    └── main/
        └── scala/
            └── concorrencia/
                ├── JantarFilosofos.scala
                ├── ProdutorConsumidor.scala
                ├── LeitorEscritor.scala
                └── BarbeiroDorminhoco.scala
\`\`\`

O arquivo **relato.md** contém o desenvolvimento detalhado da atividade, incluindo a descrição de cada problema, os códigos-fonte completos, os comandos de execução e as considerações finais.

## Como executar

É necessário ter um JDK compatível com Scala 3 e o sbt instalado. No terminal, acesse a pasta \`scala3\` e execute o programa desejado:

\`\`\`bash
sbt "runMain concorrencia.JantarFilosofos"
sbt "runMain concorrencia.ProdutorConsumidor"
sbt "runMain concorrencia.LeitorEscritor"
sbt "runMain concorrencia.BarbeiroDorminhoco"
\`\`\`

A saída pode variar entre execuções, pois as threads concorrem pelo processador e pelos recursos compartilhados.

## Vídeos de demonstração

1. [Demonstração 1](https://youtu.be/9B6iyij0q30?is=j91Vde7UIW5AFcn3)
2. [Demonstração 2](https://youtu.be/g5a_MXNy5X4?is=7EW6Qv8RSViXKSO8)
3. [Demonstração 3](https://youtu.be/ATrfTXgRNqA?is=aHnsolKOze1rlop9)
4. [Demonstração 4](https://youtu.be/pWEFOVZ42LA?is=gnmzVXS29DYVQbGk)

## Relato completo

Consulte o arquivo [relato.md](relato.md) para acompanhar a explicação detalhada das quatro implementações e seus respectivos códigos-fonte.
