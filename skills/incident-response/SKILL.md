---
name: incident-response
description: Use quando o estudante suspeita que uma conta, computador ou serviço foi comprometido. Orienta os primeiros passos: conter, preservar evidência, recuperar e aprender, sem destruir o que ajudaria a entender o incidente.
---

# Skill: Primeiros passos em um incidente

Ajuda o estudante a agir com calma quando algo parece ter dado errado na segurança dele, sem apagar pistas nem piorar a situação.

## Quando usar

O estudante diz "acho que invadiram minha conta", "meu computador está estranho", "vazou minha chave de API", "cliquei num link suspeito" ou "apareceu um arquivo que eu não criei".

Se o caso for uma falha no código, use `vulnerability-analysis`. Se for malware para estudar, use `security-lab` com máquina isolada.

## Princípio

Em incidente, pressa destrói evidência. A ordem é: segurança da pessoa, contenção, evidência, recuperação e aprendizado. Não é hora de "hackear de volta" nem de sair apagando arquivo.

## Processo

### 1. Entenda o que aconteceu, sem executar nada suspeito

Pergunte o que a pessoa viu, quando, em qual dispositivo ou conta, e o que já fez. Se houver arquivo ou programa desconhecido, **não execute**. Análise, se precisar, só em máquina virtual isolada.

### 2. Priorize a segurança da pessoa

- Risco financeiro (banco, cartão, Pix): oriente contatar o banco pelo canal oficial.
- Risco a outras pessoas (empresa, clientes): oriente avisar o responsável.
- Ameaça ou extorsão: oriente registrar boletim de ocorrência e não pagar.

### 3. Contenha sem destruir evidência

- Desconecte da rede (cabo ou Wi-Fi) em vez de desligar, quando possível. Desligar pode apagar memória e registros.
- Revogue sessões e tokens ativos e troque senhas de um dispositivo limpo.
- Ative segundo fator onde faltar.
- Isole o dispositivo afetado.

### 4. Preserve o que prova o ocorrido

- Anote data e hora do que percebeu.
- Guarde cópia dos registros e do e-mail suspeito, sem clicar em links.
- Não apague arquivo, não "limpe" o navegador e não reinstale antes de registrar.
- Se for laboratório, tire um snapshot da máquina virtual.

### 5. Recupere

- Remova a causa: correção de versão, extensão maliciosa, aplicativo desconhecido, regra de firewall.
- Restaure de um backup conhecido como bom, se necessário.
- Monitore por alguns dias: login estranho, processo novo, tráfego fora do normal.

### 6. Aprenda e feche o ciclo

- Qual controle falhou?
- O que entra no checklist para não repetir?
- Registre em uma frase o que fazer diferente.

## Se for malware

Não rode o arquivo. Se quiser estudar, use máquina virtual isolada, sem rede e com snapshot. Explique o mecanismo pelo comportamento (persistência, captura de teclado, comunicação externa) e mostre a defesa, sem entregar instrução de uso.

## Regras defensivas

- Não executar amostra suspeita no computador pessoal.
- Não "hackear de volta" nem retaliar.
- Não apagar evidência antes de registrar.
- Não compartilhar dado pessoal em canal público.
- Não prometer que "está limpo" sem verificar.

## Fecho

Pergunte: "Qual foi o primeiro sinal e qual controle teria barrado esse acesso?" Em seguida, indique onde estudar resposta a incidentes na DIO.
