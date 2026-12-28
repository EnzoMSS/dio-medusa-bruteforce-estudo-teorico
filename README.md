# Simulação de Ataques de Força Bruta com Kali Linux e Medusa — Estudo Teórico e Guia Defensivo (DIO)

> **Aviso de escopo e ética:** Este repositório adota a modalidade **teórica e documental** permitida pelo desafio da DIO. Nenhum teste real foi realizado contra alvos externos. Todos os comandos, *wordlists* e fluxos apresentados têm caráter exclusivamente didático, voltados à compreensão de vetores de autenticação e estratégias de defesa.

---

## Sumário

1. [Objetivos do Projeto](#objetivos-do-projeto)
2. [Arquitetura Conceitual do Laboratório](#arquitetura-conceitual-do-laboratório)
3. [Fundamentos de Ataques contra Autenticação](#fundamentos-de-ataques-contra-autenticação)
4. [Análise dos Serviços-Alvo (FTP, SMB e Web/DVWA)](#análise-dos-serviços-alvo-ftp-smb-e-webdvwa)
5. [Referência Conceitual do Medusa](#referência-conceitual-do-medusa)
6. [Exemplos Didáticos de Wordlists](#exemplos-didáticos-de-wordlists)
7. [Modelagem de Ameaças (Visão Simplificada)](#modelagem-de-ameaças-visão-simplificada)
8. [Detecção, Telemetria e Resposta (Blue Team)](#detecção-telemetria-e-resposta-blue-team)
9. [Recomendações de Mitigação e Hardening](#recomendações-de-mitigação-e-hardening)
10. [Trade-offs de Segurança](#trade-offs-de-segurança)
11. [Referências Oficiais](#referências-oficiais)

---

## 1. Objetivos do Projeto

* Compreender a mecânica de ataques automatizados de autenticação (**força bruta clássica**, ***password spraying*** e ***credential stuffing***).
* Analisar como diferentes protocolos (**FTP**, **SMB** e **HTTP/Web**) expõem superfícies de ataque distintas.
* Documentar o funcionamento conceitual do **Medusa** em conjunto com o **Kali Linux**.
* Propor controles práticos de **prevenção, detecção e mitigação** aplicáveis a ambientes reais.

---

## 2. Arquitetura Conceitual do Laboratório

Em um cenário prático controlado, o laboratório recomendado pelo desafio utiliza duas máquinas virtuais isoladas no VirtualBox:

+-----------------------+       Rede Interna / Host-Only       +---------------------------+
|      Kali Linux       |  <-------------------------------->  |  Metasploitable 2 / DVWA  |
|   (Máquina Auditora)  |       (Sem acesso à internet)        |     (Ambiente Alvo)       |
|  - Nmap               |                                      |  - FTP (21/TCP)           |
|  - Medusa             |                                      |  - HTTP/DVWA (80/TCP)     |
|  - Wordlists          |                                      |  - SMB (139/445/TCP)      |
+-----------------------+                                      +---------------------------+

## 3. Fundamentos de Ataques contra Autenticação

| Vetor | Estratégia | Vantagem principal | Limitação / Risco | Assinatura típica nos logs |
| :--- | :--- | :--- | :--- | :--- |
| **Força bruta clássica** | Muitas senhas para 1 (ou poucas) contas | Alta cobertura em alvos específicos | Travada facilmente por *lockout* ou *rate limit* | Pico concentrado de falhas no mesmo username |
| ***Password spraying*** | Poucas senhas comuns em várias contas | Evita estourar limite de falha por conta | Exige base grande de usuários válidos | Falhas horizontais espaçadas em várias contas |
| ***Credential stuffing*** | Pares usuario: senhas vazadas de terceiros | Explora reutilização real de senhas | Requer rotação de IP/ASN e triagem | Múltiplas origens com taxa anômala de acertos |

- **Entropia e histórico:** senhas curtas, padrões de teclado ou credenciais já vazadas caem primeiro.
- **Custo computacional:** *hashes* lentos (ex.: Argon2id ou bcrypt) reduzem testes *offline*; *endpoints* remotos sofrem com latência e *throttling*.
- **Estado da sessão:** tokens de curta duração, MFA e desafios adaptativos quebram automações simples.

## 4. Análise dos Serviços-Alvo (FTP, SMB e Web/DVWA)

### 4.1 FTP (porta `21/TCP`)
- **Mecânica:** protocolo legado de transferência; sem TLS, credenciais e comandos não têm criptografia nativa.
- **Riscos:** tentativas automatizadas, enumeração de banner e interceptação em redes não confiáveis.
- **Observabilidade:** repetição de respostas 530 na mesma origem ou abertura/fechamento rápido de sessões.

### 4.2 SMB (portas `139/445/TCP`)
- **Mecânica:** compartilhamento de arquivos, impressão e autenticação em redes internas (Windows/Samba).
- **Riscos:** em redes mal segmentadas, combina enumeração e *spraying*, podendo virar pivô para movimentação lateral.
- **Observabilidade:** sequências de falhas de logon de rede, sobretudo em várias contas consecutivas.

### 4.3 Formulário Web / DVWA (porta `80/TCP`)
- **Mecânica:** login via POST/GET, cookies de sessão e, em aplicações maduras, tokens anti-CSRF.
- **Comportamento:** sem proteção, aceita rajadas contínuas; com tokens por requisição, CAPTCHA ou *rate limiting*, automações genéricas falham ou geram 429/403.

## 5. Referência Conceitual do Medusa

Utilitário de linha de comando para testes paralelos de autenticação em protocolos de rede.

| Flag | Função | Observação de estudo |
| :--- | :--- | :--- |
| -h | IP ou *hostname* do alvo | Confirmar sempre que está no escopo autorizado |
| -u / -U | Usuário único ou arquivo de usuários | Evitar duplicatas e contas inexistentes |
| -p / -P | Senha única ou arquivo de senhas | Listas gigantes elevam ruído e tempo de análise |
| -M | Módulo (ftp, smbnt, http, etc.) | Deve corresponder ao serviço real detectado |
| -t | *Threads* simultâneas | Valores altos aumentam carga e risco de DoS |
| -f | Para na primeira credencial válida | Reduz volume desnecessário de requisições |

bash
medusa -h <IP_ALVO_LAB> -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4 -f
medusa -h <IP_ALVO_LAB> -U wordlists/users.txt -P wordlists/passwords.txt -M smbnt -t 4

## 6. Exemplos Didáticos de Wordlists

Arquivos de texto simples (um candidato por linha) usados para estruturar testes de dicionário ou *spraying*.

**wordlists/users.txt**
text
admin
administrator
user
guest
service

## 7. Modelagem de Ameaças (Visão Simplificada)

- **Ativos críticos:** contas administrativas, compartilhamentos internos, painéis web e integridade dos logs de autenticação.
- **Perfis de ameaça:** scripts oportunistas, adversários focados em *spraying* interno e operadores de credenciais vazadas.
- **Pontos de falha:** ausência de MFA, reutilização de senhas, protocolos legados ativos e falta de correlação falha-sucesso.
- **Impactos esperados:** exfiltração de dados, alteração de configuração, escalonamento de privilégios, movimentação lateral e bloqueio indevido de contas.

## 8. Detecção, Telemetria e Resposta (Blue Team)

- **Concentração vertical (SIEM):** N falhas no mesmo usuário em janela curta -> indício de força bruta clássica.
- **Varredura horizontal (SIEM):** falhas em vários usuários a partir da mesma origem -> indício de *password spraying*.
- **Transição anômala:** sequência de falhas seguida de login válido -> prioridade alta de triagem.
- **Desvio de contexto:** horário atípico, ASN/geolocalização incomum ou *user-agent* automatizado.
- **Contenção e resposta:** bloqueio temporário (fail2ban/WAF/*rate limit*), revogação de sessões/tokens, troca de senha e auditoria pós-login.

## 9. Recomendações de Mitigação e Hardening

- **Identidade e acesso:** MFA resistente a *phishing* (FIDO2/WebAuthn), remoção de contas padrão/inativas e checagem contra vazamentos.
- **Rede e protocolos:** desativar FTP legado (usar SFTP/FTPS), restringir SMB a redes internas segmentadas (bloquear 139/445 na borda) e exigir TLS.
- **Aplicações web:** tokens anti-CSRF, *rate limiting* por IP e conta, *backoff* progressivo e mensagens de erro uniformes.

## 10. Trade-offs de Segurança

- **Lockout vs. disponibilidade:** bloqueio rígido trava força bruta, mas abre espaço para DoS em contas legítimas; prefira *rate limiting* + *backoff* adaptativo.
- **Atrito vs. proteção:** CAPTCHA em todo login reduz adesão; aplique de forma condicional quando houver sinal de risco.
- **Visibilidade vs. custo:** reter e correlacionar logs detalhados custa armazenamento e engenharia, mas sem telemetria a resposta fica cega.

## 11. Referências Oficiais

- [Kali Linux — Site Oficial](https://www.kali.org/)
- [Medusa — Repositório e Documentação](https://github.com/jmk-foofus/medusa)
- [Nmap — Manual Oficial](https://nmap.org/docs.html)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
