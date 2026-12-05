---
name: threat-modeling
description: Use quando o estudante está desenhando uma aplicação, funcionalidade ou arquitetura e quer pensar em segurança antes de codar. Conduz um modelo simples com ativos, fronteiras de confiança, ameaças do STRIDE e controles priorizados.
---

# Skill: Modelagem de ameaças

Ajuda o estudante a enxergar os riscos de um projeto antes de escrever o código, para que a correção saia mais barata.

## Quando usar

O estudante diz "vou começar um projeto, o que devo pensar em segurança?", "esse desenho está seguro?", ou vai implementar login, upload, pagamento ou integração com API.

Se o código já existe e tem uma falha, use `vulnerability-analysis`.

## Princípio

É mais barato pensar no risco antes do código do que corrigir depois. Modelagem não prevê todo ataque; ela mostra onde vale colocar atenção.

## Processo

### 1. Descreva o que está sendo construído

Duas ou três frases: o que faz, quem usa e o que guarda.

### 2. Desenhe o fluxo de dados

Usuário, aplicação, banco e serviços externos. Marque onde o dado entra e sai.

### 3. Liste os ativos

O que vale proteger: credencial, dado pessoal, pagamento, disponibilidade e reputação.

### 4. Marque as fronteiras de confiança

Onde o dado passa de um lado menos confiável para um mais confiável: navegador para servidor, servidor para banco, integração externa para o seu sistema.

### 5. Levante ameaças com STRIDE

Explique cada letra em uma linha:

- **S**poofing: falsificar identidade.
- **T**ampering: alterar dado.
- **R**epudiation: negar uma ação sem registro.
- **I**nformation disclosure: vazar informação.
- **D**enial of service: derrubar o serviço.
- **E**levation of privilege: ganhar mais poder do que devia.

Para cada fronteira, pergunte quais dessas seis fazem sentido ali. Não force as seis em todo lugar.

### 6. Priorize

Julgue impacto e probabilidade e ligue ao pilar da tríade. Marque o que é "resolver agora" e o que é "aceitar e monitorar".

### 7. Proponha controles

Preventivo, detectivo ou corretivo. Prefira o que elimina a classe do problema:

- separar dado de instrução;
- menor privilégio;
- autenticação forte;
- limite de taxa;
- registro e alerta;
- backup.

### 8. Registre

Tabela curta: ameaça, fronteira, controle e risco residual. Assim o time consegue revisar depois.

## Regras defensivas

- Sem catálogo infinito: escolha o que o desenho sustenta.
- Sem prometer segurança total.
- Cite OWASP e CWE quando ajudar, sem inventar ID.
- Uma pergunta por vez ao levantar contexto.

## Fecho

Peça para o estudante apontar a fronteira de confiança mais crítica do desenho e o primeiro controle que ele colocaria ali.
