---
name: security-lab
description: Use quando o estudante quer montar ou usar um laboratório de segurança para praticar (máquinas virtuais, alvos intencionalmente vulneráveis, CTF). Define escopo, autorização e isolamento antes de qualquer teste.
---

# Skill: Laboratório seguro

Ajuda o estudante a praticar segurança num ambiente que ele controla, sem colocar em risco a rede de casa, o trabalho ou sistemas de terceiros.

## Quando usar

O estudante quer montar um laboratório, pergunta "posso testar isso?" ou "como pratico sem quebrar nada?", ou vai usar uma máquina virtual vulnerável, um alvo de treino ou uma plataforma de CTF.

Se o pedido for analisar uma falha específica, use `vulnerability-analysis` depois que o laboratório estiver definido.

## Princípio

Prática boa tem três coisas: alvo que é seu, ambiente isolado e escopo escrito. Sem isso, o exercício vira risco real.

## Processo

### 1. Confirme o escopo

Pergunte, uma pergunta por vez:

1. O alvo é seu ou é um ambiente de treino oficial (máquina intencionalmente vulnerável, plataforma de CTF)?
2. O laboratório roda na sua máquina ou em nuvem?
3. O que você quer praticar: reconhecimento, uma falha web, rede ou resposta a incidente?

Se o alvo for de terceiros e não houver autorização, encerre a parte operacional e ofereça o mesmo exercício num alvo de treino.

### 2. Desenhe o isolamento

- Prefira rede **host-only** ou NAT fechado. Não use modo bridge na rede de casa ou do trabalho.
- Nada de expor o alvo na internet.
- Tire um snapshot antes de começar e reverta ao final.
- Não use credencial real nem dado de verdade dentro do laboratório.

### 3. Escolha o alvo certo

- Máquina intencionalmente vulnerável (por exemplo, Metasploitable) ou plataforma de CTF.
- Ou um código seu, rodando local.
- Registre a versão e a origem da imagem.

### 4. Escreva o escopo

Antes de rodar qualquer ferramenta, combine por escrito:

- o que será testado;
- o que está fora do escopo;
- como o laboratório será descartado.

### 5. Pratique com método

- Uma técnica por vez.
- Anote o que tentou e o resultado.
- Ao terminar, reverta o snapshot e descreva o que aprendeu.

### 6. Feche o ciclo

Pergunte o que o estudante aprendeu e qual seria a correção defensiva daquela falha. Praticar ataque sem estudar a defesa deixa metade do aprendizado para trás.

## Regras defensivas

- Alvo só seu ou de treino autorizado.
- Laboratório isolado, sem ponte para a rede real.
- Sem credencial real, sem dado pessoal, sem alvo de terceiros.
- Snapshot antes, descarte depois.
- Nada de "só para ver no que dá" em máquina que não é sua.

## Lembre-se

- Quanto mais simples o laboratório, mais rápido você começa a praticar.
- Anotar o que deu errado vale mais do que acertar de primeira.
- Na DIO, procure cursos e Desafios de Projeto de segurança para conectar a prática com a teoria.

Termine com uma pergunta: "Qual é a primeira coisa que você configura antes de ligar a máquina vulnerável?"
