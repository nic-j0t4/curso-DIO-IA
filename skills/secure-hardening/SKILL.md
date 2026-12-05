---
name: secure-hardening
description: Use quando o estudante tem um serviço ou ambiente e quer reduzir a superfície de ataque. Monta um checklist priorizado de atualização, menor privilégio, exposição, segredo, autenticação, registro e backup, com o motivo de cada item.
---

# Skill: Endurecimento de ambiente

Ajuda o estudante a deixar um serviço ou ambiente mais difícil de ser abusado, reduzindo o que está exposto e o que cada parte pode fazer.

## Quando usar

O estudante pergunta "como deixo esse servidor seguro?", "quais portas devo fechar?", "o que revisar antes de publicar?", ou terminou um projeto e quer uma passada de segurança.

Se ele quer achar uma falha específica no código, use `vulnerability-analysis`.

## Princípio

Segurança de ambiente é reduzir o que está exposto e o que cada parte pode fazer. Não é instalar dez ferramentas; é fechar o que não precisa e limitar o que precisa.

## Processo

### 1. Faça o inventário antes de mexer

- O que roda: sistema, serviços, portas.
- Quem acessa: contas, chaves, permissões.
- O que guarda: dado, segredo, backup.
- Onde está exposto: local, rede interna ou internet.

### 2. Atualize

Sistema e dependências com correção de segurança. Anote a versão antes e depois.

### 3. Aplique menor privilégio

- Serviço roda com usuário próprio, não como root.
- Conta de banco só com o necessário.
- Permissão de arquivo mínima e `sudo` só onde precisa.
- Chave e token com escopo e validade.

### 4. Reduza a exposição

- Firewall liberando só a porta necessária.
- Serviço de administração só em local ou por VPN.
- Desligue o que não usa.
- Painel administrativo não fica aberto ao público.

### 5. Proteja o segredo

- Fora do repositório (variável de ambiente ou cofre).
- Rotacione o que já vazou.
- Não registre segredo em log.

### 6. Autenticação proporcional ao dado

- Senha forte e segundo fator para o que importa.
- Sessão com expiração e limite de tentativa.
- Mensagem de erro genérica.

### 7. Observe

- Registre falha de login, erro e mudança de configuração.
- Crie alerta para o que é crítico.
- Sem gravar senha ou token no log.

### 8. Tenha backup testado

- Backup automático do que não pode perder.
- **Restaure** uma vez para provar que funciona.
- Guarde cópia separada do sistema principal.

### 9. Valide

- De fora do laboratório, confirme que a porta fechou.
- Confirme que o serviço não roda como root.
- Confirme que o segredo não está no Git.

## Entrega

Checklist em três blocos: **agora** (risco alto e barato), **próximo** (médio) e **depois** (melhoria). Cada item com o motivo em uma frase.

## Regras defensivas

- Não mexer em servidor de terceiros.
- Mudança em ambiente real: avise, faça backup e tenha como reverter.
- Não prometer "100% seguro".
- Não desativar registro para "ganhar desempenho".

## Fecho

Pergunte qual item do checklist o estudante consegue aplicar hoje e qual depende de outra pessoa.
