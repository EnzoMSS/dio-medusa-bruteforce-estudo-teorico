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

## Objetivos do Projeto

* Compreender a mecânica de ataques automatizados de autenticação (**força bruta clássica**, ***password spraying*** e ***credential stuffing***).
* Analisar como diferentes protocolos (**FTP**, **SMB** e **HTTP/Web**) expõem superfícies de ataque distintas.
* Documentar o funcionamento conceitual do **Medusa** em conjunto com o **Kali Linux**.
* Propor controles práticos de **prevenção, detecção e mitigação** aplicáveis a ambientes reais.

---

## Arquitetura Conceitual do Laboratório

Em um cenário prático controlado, o laboratório recomendado pelo desafio utiliza duas máquinas virtuais isoladas no VirtualBox:

+-----------------------+       Rede Interna / Host-Only       +---------------------------+
|      Kali Linux       |  <-------------------------------->  |  Metasploitable 2 / DVWA  |
|   (Máquina Auditora)  |       (Sem acesso à internet)        |     (Ambiente Alvo)       |
|  - Nmap               |                                      |  - FTP (21/TCP)           |
|  - Medusa             |                                      |  - HTTP/DVWA (80/TCP)     |
|  - Wordlists          |                                      |  - SMB (139/445/TCP)      |
+-----------------------+                                      +---------------------------+
