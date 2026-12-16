# dio-desafio-brute-force-madusa
Simulação de Ataque de Força Bruta com Medusa

## 🎯 Objetivo
Documentar uma simulação controlada de ataque de força bruta (Brute Force) utilizando a ferramenta *Medusa* (apresentada no laboratório com Kali Linux e adaptada para ambiente virtual Ubuntu Server no VirtualBox), compreendendo como ferramentas automatizadas testam credenciais e como aplicar medidas de mitigação.

## 🛠️ Ferramentas Utilizadas
* *Ambiente Virtual:* Oracle VirtualBox (Ubuntu Server — adaptação do laboratório Kali Linux / Metasploitable 2)
* *Ferramenta de Ataque:* Medusa
* *Serviço Alvo:* SSH (127.0.0.1)

## ⚙️ Passo a Passo da Execução

### 1. Configuração do Serviço Alvo e Wordlists
* Ativação do servidor openssh-server local.
* Criação de um usuário de teste (vitima) e das wordlists users.txt e passwords.txt.

### 2. Execução do Ataque com Medusa
bash
medusa -h 127.0.0.1 -U users.txt -P passwords.txt -M ssh


## 📸 Evidência da Execução
![Resultado Medusa](WhatsApp%20Image%202026-12-16%20at%2015.47.57.jpeg)

## 🛡️ Medidas de Mitigação
* *Políticas de Senhas Fortes:* Exigir senhas longas e complexas para evitar quebra por dicionário.
* *Bloqueio de Tentativas:* Utilizar ferramentas como Fail2Ban para bloquear IPs após múltiplas falhas.
* *Autenticação Multifator (MFA):* Adicionar uma segunda camada de verificação além da senha.
* *Chaves SSH:* Desativar autenticação por senha no SSH e utilizar pares de chaves criptográficas.
