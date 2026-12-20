# dio-lab-brute-force-medusa
Desafio DIO - Simulação de Brute Force com Kali Linux e Medusa

# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio de Cibersegurança da **DIO**, com o objetivo de compreender o funcionamento de ataques baseados em credenciais em diferentes protocolos, validar vulnerabilidades em ambiente controlado e propor medidas efetivas de mitigação.

> **Aviso Legal:** Todos os testes documentados neste repositório foram executados exclusivamente em laboratório virtual isolado e autorizado, com finalidade estritamente educacional.

---

## 1. Arquitetura do Ambiente de Laboratório

Para evitar qualquer tráfego externo e garantir isolamento total, o ambiente foi estruturado em rede interna (*Host-Only*):

* **Máquina Atacante:** Kali Linux (ferramentas `medusa`, `nmap`, `enum4linux`)
* **Alvo Vulnerável:** Metasploitable 2 / DVWA (*Damn Vulnerable Web Application*)
* **Rede:** Modo *Host-Only* (comunicação restrita entre as máquinas virtuais)

### Reconhecimento Inicial
Antes dos testes de autenticação, foi realizada a descoberta de portas e serviços ativos no alvo:

```bash
nmap -sV -p 21,80,139,445 <IP_ALVO>
```

---

## 2. Estrutura do Repositório

```text
├── README.md
└── wordlists/
    ├── users.txt
    └── passwords.txt
```

---

## 3. Cenários Explorados

### Cenário 1: Força Bruta em Serviço FTP (Porta 21)
O protocolo FTP transmite credenciais em texto claro e, na configuração padrão do ambiente vulnerável, não impõe limite de tentativas falhas.

```bash
medusa -h <IP_ALVO> -U wordlists/users.txt -P wordlists/passwords.txt -M ftp
```

* **Resultado:** O Medusa identificou combinações válidas (como `msfadmin:msfadmin`) devido à ausência de bloqueio por tentativas consecutivas e ao uso de senhas fracas/padrão.

---

### Cenário 2: Automação de Tentativas em Formulário Web (DVWA - Porta 80)
Para testar aplicações web, utilizou-se o módulo `http` apontando para a rota de autenticação e identificando a mensagem de erro retornada pela aplicação (`Login failed`).

```bash
medusa -h <IP_ALVO> -u admin -P wordlists/passwords.txt -M http \
  -m DIR:/dvwa/login.php \
  -m FORM:"username=^USER^&password=^PASS^&Login=Login" \
  -m DENY-SIGNAL:"Login failed"
```

* **Resultado:** Sem mecanismos de proteção como CAPTCHA, tokens anti-CSRF validados por requisição ou atraso progressivo (*rate limiting*), o ataque automatizado testou toda a wordlist rapidamente até encontrar a credencial `admin:password`.

---

### Cenário 3: Enumeração de Usuários e Password Spraying em SMB (Portas 139/445)
Em vez de testar muitas senhas em uma única conta (o que costuma disparar bloqueios de conta), aplicou-se a técnica de **Password Spraying**: enumerar usuários válidos primeiro e testar uma única senha comum em todos eles.

**1. Enumeração de usuários via RPC/SMB:**
```bash
enum4linux -U <IP_ALVO>
```

**2. Execução do Password Spraying com Medusa:**
```bash
medusa -h <IP_ALVO> -U wordlists/users.txt -p msfadmin -M smbnt
```

* **Resultado:** A permissão de sessões nulas (*Null Sessions*) expôs a lista de usuários locais, viabilizando o teste horizontal de senhas padrão sem acionar alertas simples de tentativa repetida em um único usuário.

---

## 4. Medidas de Mitigação e Hardening

| Vetor / Falha | Contramedidas Recomendadas |
| :--- | :--- |
| **Força Bruta Geral** | Implementar política de bloqueio temporário de conta (*Account Lockout*), *rate limiting* e ferramentas de prevenção contra intrusão como **Fail2Ban**. |
| **Credenciais Fracas** | Exigir política de complexidade e comprimento mínimo de senha, proibir senhas padrão de fábrica e habilitar **Autenticação Multifator (MFA)**. |
| **FTP Inseguro** | Desativar o serviço FTP tradicional e migrar transferências de arquivos para **SFTP** (via SSH) ou **FTPS** com criptografia TLS. |
| **Formulários Web** | Aplicar atraso exponencial após falhas de login, monitoramento de anomalias no WAF e desafios CAPTCHA após múltiplas tentativas do mesmo IP. |
| **Enumeração SMB** | Restringir *Null Sessions* (`restrict anonymous`), desabilitar SMBv1, exigir assinatura de pacotes (*SMB Signing*) e segmentar o acesso via firewall. |

---

## 5. Principais Aprendizados

* Ferramentas automatizadas como o Medusa dependem diretamente da qualidade do reconhecimento prévio (identificação exata de rotas, parâmetros HTTP e mensagens de erro).
* Técnicas como *Password Spraying* mostram por que apenas bloquear contas após N tentativas não basta: é necessário monitorar padrões distribuídos de autenticação e eliminar exposição anônima de usuários.
* A defesa eficaz exige camadas combinadas: criptografia em trânsito, controle de taxa de requisições, MFA e remoção de credenciais padrão antes da colocação de qualquer serviço em produção.
