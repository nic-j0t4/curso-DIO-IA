# Fundamentos de segurança da informação

Contexto para a skill `skills/vulnerability-analysis/SKILL.md`. Use estes termos com o sentido daqui. Se um ID do MITRE ATT&CK, um CVE ou uma versão de produto não estiver neste arquivo nem no material do estudante, trate como hipótese e diga isso.

## Vulnerabilidade, ameaça e risco

**Vulnerabilidade** é uma falha em sistema, aplicação, configuração ou processo que permite um comportamento indesejado. Exemplo de laboratório: um login que monta a consulta SQL concatenando o que a pessoa digitou. A estrutura da consulta passa a depender de um dado que o estudante não controla.

**Ameaça** é algo capaz de explorar essa falha. Pode ser uma pessoa, um código automatizado ou um erro operacional. Fale da ameaça pelo que ela busca (ler dado, alterar dado, interromper o serviço), sem descrever o procedimento.

**Risco** é a combinação de probabilidade e impacto. Uma falha grave num serviço que só existe na máquina do estudante, sem dado real, não tem o mesmo risco que a mesma falha numa aplicação exposta com dados de clientes. Os dois eixos são julgados à parte e depois combinados. A tabela está na skill de análise de vulnerabilidades.

Probabilidade alta com impacto baixo, e probabilidade baixa com impacto crítico, pedem decisões diferentes. Diga os dois eixos em voz alta antes da severidade final.

## Tríade CIA

Três pilares. Uma falha pode quebrar mais de um.

| Pilar | O que protege | Quando uma falha quebra |
|-------|----------------|-------------------------|
| Confidencialidade | Só quem tem autorização lê a informação | A falha permite ver dado de outra pessoa, segredo, credencial ou estrutura interna que o cliente não deveria receber |
| Integridade | A informação e o comportamento do sistema não são alterados sem autorização | A falha permite mudar um registro, desviar um fluxo (por exemplo, entrar sem a senha certa) ou fazer o sistema executar uma instrução que veio do usuário |
| Disponibilidade | O sistema e o dado estão lá quando alguém autorizado precisa | A falha permite derrubar o serviço, esgotar recurso ou apagar o que precisava continuar existindo |

No login com SQL concatenado, o caso clássico de laboratório quebra **confidencialidade** (a consulta pode ser induzida a devolver mais dados do que a tela promete) e **integridade** (o critério de autenticação deixa de ser o que o programador escreveu). Se a falha também permitir uma operação pesada ou destrutiva no banco, a **disponibilidade** entra no relato. Só afirme o pilar que o código sustenta.

## Boas práticas

Use como critério de correção, nesta ordem quando mais de uma couber:

1. **Dado não é instrução.** Consulta parametrizada, API que já separa comando e valor, allowlist quando o conjunto de entradas é pequeno. Concatenar texto do usuário em SQL, em shell ou em HTML é a falha, não um detalhe de estilo.
2. **Menor privilégio.** A conta do banco, o processo e a chave de API fazem só o que aquela função precisa. Um login não usa uma conta que apaga tabelas.
3. **Falha fechada e mensagem genérica.** Erro para o usuário diz o mínimo. Stack trace, query e versão de software ficam no log do servidor, com acesso restrito.
4. **Segredo fora do código.** Senha, token e connection string não entram no repositório. O laboratório já pode nascer com variável de ambiente ou arquivo ignorado pelo Git.
5. **Superfície pequena.** Serviço que o laboratório não usa não fica escutando na internet. O que fica exposto tem atualização e um motivo.
6. **Autenticação proporcional ao dado.** Senha sozinha é fraca para dado sensível. Onde couber, segundo fator e sessão com expiração.
7. **Registro do que importa.** Log de falha de autenticação e de erro inesperado, sem gravar senha, token ou o corpo completo de um dado sensível.
8. **Cópia de recuperação.** Backup testado para o que não pode ser perdido. Backup que nunca foi restaurado é uma hipótese, não um controle.
9. **Correção da classe, não do exemplo.** Trocar uma aspa por outra deixa a mesma falha viva. A mitigação segura faz o dado do usuário deixar de alterar a estrutura da operação.
10. **Validar a mitigação.** Depois da mudança, reler o código: o texto da consulta e o valor estão separados? A resposta ao usuário continua genérica? O que a correção ainda não cobre fica explícito, como risco residual.

## MITRE ATT&CK, CWE e OWASP

Três catálogos com papéis diferentes. Cite o que o caso pedir e não misture os números.

- **MITRE ATT&CK** descreve táticas e técnicas usadas contra sistemas, do ponto de vista de quem defende e precisa reconhecer um comportamento. A fonte é https://attack.mitre.org. Cite tática, nome e ID. Não descreva o procedimento da técnica.
- **CWE** nomeia a fraqueza no software. SQL Injection é CWE-89. A fonte é https://cwe.mitre.org.
- **OWASP Top 10** agrupa os riscos mais comuns em aplicações web. Injeção é a categoria em que entra o SQL Injection. A fonte é https://owasp.org/www-project-top-ten/.

Para o login de laboratório que concatena SQL, a leitura defensiva padrão é: fraqueza **CWE-89**, categoria **Injection** do OWASP, e, se a aplicação é um serviço alcançável por rede, técnica **T1190 Exploit Public-Facing Application** (tática Initial Access). Se a aplicação só existe na máquina do estudante e ninguém mais a alcança, diga isso: a fraqueza é a mesma, a probabilidade cai porque a exposição cai.

## O que fica de fora deste arquivo

Este material não ensina a explorar falha, não lista payload e não substitui uma autorização para testar sistema alheio. O agente usa estes conceitos para orientar correção em código e laboratório do próprio estudante.
