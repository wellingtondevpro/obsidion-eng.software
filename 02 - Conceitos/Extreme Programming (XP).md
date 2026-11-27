---
tags:
  - extreme-programming
  - xp
  - metodologias-ageis
  - engenharia-de-software
tipo: conceito
status: em-estudo
criado: 2026-11-27
---

# Extreme Programming (XP)

**Extreme Programming (XP)** é uma metodologia ágil focada em **excelência técnica** para permitir mudanças frequentes de requisitos com baixo custo e alta qualidade. Enquanto outros métodos olham mais para gestão, o XP define práticas concretas de programação, testes e colaboração.

Parte de: [[Agilidade e Otimização de Processos (MOC)]]

## Como funciona / Pontos-chave

O XP se apoia em cinco valores (**Comunicação, Simplicidade, Feedback, Coragem e Respeito**) e em um conjunto de práticas que se reforçam mutuamente:

- **[[TDD]] (*Test-Driven Development*)**: testes automatizados escritos antes do código dão segurança para mudar sem quebrar o sistema.
- **Programação em Par (*Pair Programming*)**: duas pessoas no mesmo problema (uma pilota, outra revisa estrategicamente), reduzindo bugs e compartilhando conhecimento.
- **Integração Contínua (*CI*)**: integrar código na branch principal várias vezes ao dia com build e testes automatizados.
- **Refatoração Contínua**: melhorar o design do código constantemente sem alterar seu comportamento externo.
- **Design Simples (YAGNI)**: implementar apenas o necessário hoje, sem superengenharia (*You Aren't Gonna Need It*).
- **Propriedade Coletiva do Código**: qualquer pessoa do time pode melhorar qualquer parte da base de código.

> [!warning] Por que "Extreme"?
> O nome vem da ideia de levar boas práticas ao extremo: se revisar código é bom, faça *pair programming* o tempo todo; se testar é bom, escreva testes antes do código ([[TDD]]); se integrar é bom, integre várias vezes ao dia.

## Exemplo prático na Engenharia de Software

Um time precisa alterar a regra de cálculo de frete em um sistema legado que recebe mudanças toda semana:
1. Em **dupla (Pair Programming)**, dois devs escrevem primeiro os testes unitários da nova faixa de CEP usando **[[TDD]]**.
2. Implementam a solução mais simples possível (evitando abstrações prematuras — **YAGNI**).
3. Refatoram a função antiga de frete aproveitando a rede de segurança dos testes (**Refatoração Contínua**).
4. Fazem *merge* no mesmo dia, disparando o pipeline de **Integração Contínua** que valida toda a aplicação.

## Conexões

- [[TDD]] — prática fundamental do XP que viabiliza refatoração contínua e coragem para alterar código.
- [[BDD]] — complementa o XP na prática de *Customer Tests* (testes de aceite definidos com o cliente).
- [[Metodologias Ágeis]] — o XP é a principal referência de práticas de engenharia dentro do movimento ágil.
- [[Confiabilidade]] — integração contínua e testes automatizados elevam a estabilidade em produção.
