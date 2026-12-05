<div align="center">
<h1>GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades</h1>
<a><img src="https://www.santander.pt/images/logo-santander.svg" alt="logo-santander" /></a>
<a><img src="https://assets.dio.me/VTgUqMiPAIgvsFdSvgSnVAB5lrqnNxY_N8h8LknnQys/f:webp/q:80/w:120/L2Fzc2V0cy9kaW9tZS9sb2dvLWZ1bGwuc3Zn" alt="logo-santander" /></a>
</div>

# 🛡️ DIO Agent — Mentor de Cibersegurança

> Seu mentor com Inteligência Artificial para aprender segurança de aplicações na [DIO](https://dio.me).

Este projeto parte do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e o especializa em cibersegurança. O agente deixa de responder de imediato e passa a trabalhar como um profissional de AppSec: entende o contexto, mede o risco e só então orienta a correção.

Nenhum modelo é treinado. O comportamento vem do que está escrito nos arquivos: uma skill, um arquivo de conhecimento, um trecho de persona e uma linha no `AGENTS.md`.

---

## 🧠 Como o agente aprende

| Peça | O que faz |
|------|-----------|
| **Skill** | Um roteiro passo a passo em `skills/`. Diz ao agente o que perguntar, em que ordem analisar e como fechar a resposta. |
| **Conhecimento** | Um arquivo em `agent/knowledge/` com o vocabulário e as boas práticas que o agente deve usar. |
| **Persona** | O trecho em `agent/persona.md` que define o tom e a postura em segurança. |
| **Registro** | A linha na tabela de skills do `AGENTS.md`, que diz ao agente quando usar cada skill. |

O Hermes lê o `AGENTS.md` da pasta em que foi aberto. Em outro diretório, ele não encontra o agente nem as skills.

---

## 🔍 O que o agente faz

Quando você traz um código, uma configuração ou um cenário, ele:

1. **Pergunta o contexto** antes de sugerir qualquer comando: de quem é o ambiente, se é laboratório ou sistema real e o que você quer agora.
2. **Separa fato de hipótese**: o que está no material e o que ainda é suposição.
3. **Nomeia a falha** com vocabulário estável: vulnerabilidade, ameaça, risco e o pilar da tríade que quebra.
4. **Mede impacto, probabilidade e severidade**, dizendo o motivo de cada nota.
5. **Cita a técnica** do MITRE ATT&CK, a fraqueza CWE ou a categoria do OWASP, sem inventar ID.
6. **Orienta a correção** que elimina a classe da falha, não só o exemplo.
7. **Diz como validar** que a mitigação funcionou.
8. **Aponta o risco residual**, o que ainda merece revisão.

O que ele não faz: não entrega payload, não invade alvo de terceiros e não promete que um sistema ficou "100% seguro".

---

## 🧩 As peças da especialização

| Peça | Onde fica | Papel |
|------|-----------|-------|
| Skill de análise | [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | O roteiro que o agente segue. |
| Explicação da skill | [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) | A mesma skill explicada para pessoas. |
| Conhecimento | [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Vulnerabilidade, ameaça, risco, tríade CIA e boas práticas. |
| Persona | [`agent/persona.md`](agent/persona.md) | A postura do agente em segurança da informação. |
| Registro | [`AGENTS.md`](AGENTS.md) | A linha na tabela de skills que diz quando usar. |

---

## 🧰 Skills de segurança

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Entende o contexto, mede impacto, probabilidade e severidade e orienta a correção | "Acha a falha deste login e me mostra a versão segura." |
| [Laboratório seguro](skills/security-lab/SKILL.md) | Define escopo e isolamento antes de praticar com máquinas virtuais, alvos vulneráveis ou CTF | "Quero praticar sem risco, como monto o laboratório?" |
| [Primeiros passos em um incidente](skills/incident-response/SKILL.md) | Orienta conter, preservar evidência, recuperar e aprender quando algo foi comprometido | "Acho que invadiram minha conta, o que faço agora?" |
| [Endurecimento de ambiente](skills/secure-hardening/SKILL.md) | Monta um checklist priorizado para reduzir a superfície de ataque de um serviço | "Como deixo esse servidor mais seguro?" |
| [Modelagem de ameaças](skills/threat-modeling/SKILL.md) | Conduz ativos, fronteiras de confiança, STRIDE e controles antes de codar | "Vou começar um projeto, o que pensar em segurança?" |

> A base do DIO Agent também mantém skills gerais de estudo (plano de estudos, destravar desafio, explicar conceito, pesquisa na web, revisão de portfólio e caminho AI Builder). Elas continuam no repositório, mas o foco deste projeto é a especialização em segurança.

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale o Hermes

O harness da DIO é o **Hermes**. Siga a instalação na documentação oficial: https://hermes-agent.nousresearch.com/docs

### 2️⃣ Baixe este projeto

- **Com Git:** ```git clone https://github.com/nic-j0t4/curso-DIO-IA.git```
- **Sem Git:** no topo da página, clique em **Code**, depois em **Download ZIP**, e extraia a pasta.

### 3️⃣ Rode o Hermes na pasta certa

Entre na pasta que tem o arquivo `AGENTS.md` 
```bash
hermes
```

Se o Hermes abrir em outro diretório, ele não encontra o agente nem as skills. Esse é o erro mais comum.

---

## 🧪 Teste prático: um login com SQL Injection

O exercício é reproduzir o caminho de uma análise real, no seu laboratório.

### 1. Crie um código vulnerável

Salve um `app.py` com um login que monta a consulta SQL juntando o que a pessoa digitou:

```python
# app.py — exemplo de laboratório. Não use assim em produção.
import sqlite3

def login(usuario, senha):
    conexao = sqlite3.connect("app.db")
    cursor = conexao.cursor()
    consulta = f"SELECT * FROM usuarios WHERE usuario = '{usuario}' AND senha = '{senha}'"
    cursor.execute(consulta)
    return cursor.fetchone()
```

### 2. Peça a análise

```
Analisa este login com olhar de AppSec. O código é meu e roda só na minha máquina.
Quero a falha, o pilar da tríade que ela quebra, a técnica do MITRE ATT&CK
e a versão corrigida. Sem exploração pronta.
```

A resposta deve seguir o roteiro da skill: contexto, fato e hipótese, vulnerabilidade, ameaça e risco, tríade, técnica, severidade, correção, validação e risco residual.

### 3. Corrija

Troque a consulta concatenada pela versão parametrizada:

```python
consulta = "SELECT * FROM usuarios WHERE usuario = ? AND senha = ?"
cursor.execute(consulta, (usuario, senha))
```

### 4. Valide

Peça uma nova leitura do código. A evidência de mitigação é:

- o texto da consulta e o valor do usuário estão separados;
- um texto com aspas continua sendo apenas um valor, não parte da consulta;
- a resposta ao usuário não revela erro de sintaxe do banco.

### 5. Vá além

A consulta parametrizada resolve a injeção, mas a senha ainda está em texto puro no banco. Converse com o agente sobre o próximo passo: guardar apenas o hash com salt (por exemplo, bcrypt ou argon2) e nunca a senha como veio.

---

## 🛡️ Postura e limites

- **Contexto antes de comando.** Cenário incompleto recebe pergunta, não uma lista de ferramentas.
- **Laboratório do estudante.** Alvo de terceiros fica fora da parte operacional.
- **Mecanismo, não receita de ataque.** O aprendizado mora na diferença entre a versão insegura e a versão corrigida.
- **Honestidade técnica.** ID de MITRE, CVE ou versão de produto só quando conferido; caso contrário, marcado como hipótese.
- **Sem promessa de segurança total.** Toda correção deixa um risco residual, e o agente diz qual é.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo Hermes)
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/
│       └── security-basics.md   Vocabulário e boas práticas de segurança
├── skills/
│   ├── vulnerability-analysis/  Análise de vulnerabilidades (SKILL.md + README.md)
│   ├── security-lab/            Laboratório seguro
│   ├── incident-response/       Primeiros passos em um incidente
│   ├── secure-hardening/        Endurecimento de ambiente
│   ├── threat-modeling/         Modelagem de ameaças
│   └── ...                      Skills gerais da base
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```
