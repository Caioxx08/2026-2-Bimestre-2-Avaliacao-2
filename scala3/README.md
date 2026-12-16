# Atividade 2.2 - Problemas clássicos de concorrência

## Informações gerais

- **Público-alvo**: estudantes da disciplina de **Sistemas Operacionais** do curso de [TADS](https://diatinf.ifrn.edu.br/cursos/tecnologia-em-analise-e-desenvolvimento-de-sistemas/) na [DIATINF](https://diatinf.ifrn.edu.br/).
- **Professor**: [L. A. Minora](https://github.com/leonardo-minora/).
- **Aluno**: Caio Arthur Cardozo Da Silva.
- **Linguagem**: Scala 3.
- **Objetivo geral**: implementar soluções para os problemas clássicos de concorrência — Jantar dos Filósofos, Produtor-Consumidor, Leitores e Escritores e Barbeiro Dorminhoco — utilizando threads e mecanismos de sincronização.

---

## Exemplo em Scala 3

### Jantar dos filósofos

A implementação utiliza cinco filósofos e bloqueios (`ReentrantLock`) para controlar o acesso aos garfos compartilhados. A ordem de aquisição dos garfos é invertida para um dos filósofos, evitando a espera circular e prevenindo deadlock.

### Produtor e consumidor

O problema é resolvido com uma fila limitada (`ArrayBlockingQueue`), compartilhada por uma thread produtora e uma consumidora. As operações `put` e `take` sincronizam automaticamente o acesso à fila quando ela está cheia ou vazia.

### Leitores e escritores

A solução utiliza semáforos para controlar o acesso ao recurso compartilhado. Vários leitores podem acessar o recurso simultaneamente, enquanto a escrita ocorre de forma exclusiva.

### Barbeiro dorminhoco

A barbearia possui três cadeiras de espera. Semáforos coordenam a chegada dos clientes e o trabalho do barbeiro, enquanto um `CountDownLatch` individual permite sincronizar corretamente cada atendimento.

Para consultar os códigos-fonte completos, as explicações detalhadas e os comandos de execução, acesse o [relato da atividade](relato.md).

---

## Vídeos de demonstração

1. [Demonstração 1](https://youtu.be/9B6iyij0q30?is=j91Vde7UIW5AFcn3)
2. [Demonstração 2](https://youtu.be/g5a_MXNy5X4?is=7EW6Qv8RSViXKSO8)
3. [Demonstração 3](https://youtu.be/ATrfTXgRNqA?is=aHnsolKOze1rlop9)
4. [Demonstração 4](https://youtu.be/pWEFOVZ42LA?is=gnmzVXS29DYVQbGk)

---

## Equipe

| Linguagem | Integrante | Repositório |
| --- | --- | --- |
| Scala 3 | [Caio Arthur Cardozo Da Silva](https://github.com/Caioxx08/) | [2026-2-Bimestre-2-Avaliacao-2](https://github.com/Caioxx08/2026-2-Bimestre-2-Avaliacao-2) |
