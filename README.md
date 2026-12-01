# JARVIS SOC | Cybersecurity Lab

**Monitoramento de segurança, investigação de incidentes e resposta automatizada.**

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-1679B8)
![Windows](https://img.shields.io/badge/Endpoint-Windows%2011-0078D4)
![Docker](https://img.shields.io/badge/Infrastructure-Docker-2496ED)
![Status](https://img.shields.io/badge/Status-Lab%20validated-238636)

## Sobre o projeto

Imagine uma empresa em que alguém tenta acessar um computador repetidamente com senhas incorretas. Como a equipe de tecnologia identifica esse comportamento, investiga o ocorrido e reage antes que o problema se agrave?

O **JARVIS SOC** é um laboratório pessoal de Segurança da Informação desenvolvido para demonstrar esse processo. Ele centraliza registros de segurança, identifica comportamentos suspeitos, acompanha vulnerabilidades e executa respostas automatizadas.

Um SOC (Security Operations Center) é uma estrutura de monitoramento e resposta a incidentes. Neste projeto, o Wazuh funciona como plataforma SIEM, reunindo e analisando informações de segurança em um único ambiente.

## O que o projeto demonstra na prática

| Funcionalidade | Benefício para uma organização |
|---|---|
| Detecção de tentativas repetidas de acesso | Identificar possíveis tentativas de comprometimento de contas |
| Monitoramento de malware | Apoiar a identificação de ameaças no computador |
| Correlação de eventos | Relacionar acontecimentos isolados e priorizar investigações |
| Gestão de vulnerabilidades | Identificar softwares vulneráveis e acompanhar ações corretivas |
| Resposta automatizada | Reduzir o tempo de reação a eventos de segurança |

## Resultados observados

- Regra de detecção de possíveis tentativas de força bruta disparada com nível 12.
- Correlação entre falhas de autenticação, logon bem-sucedido e alteração administrativa, atingindo nível 14.
- Redução líquida de **19 para 2 achados de vulnerabilidade** entre avaliações do painel (89,5%); ainda existem riscos residuais e a causa de todas as baixas não foi comprovada.
- Bloqueio automatizado de um IP de teste no firewall Windows e reversão após **60 segundos**, confirmados por logs e monitoramento.
- Detecção, execução e reversão registradas no Dashboard do Wazuh.

## Arquitetura

```mermaid
flowchart TD
 A[Windows 11 - Endpoint monitorado] -->|Eventos de segurança| B[Wazuh Manager]
 B --> C[Indexer]
 C --> D[Dashboard - Investigação]
 B -->|Resposta automatizada| E[Windows Firewall]
 E -->|Evidências de execução| B
```

O ambiente utiliza duas máquinas virtuais: um servidor Ubuntu com Wazuh em Docker e um Windows 11 com agente de monitoramento, Microsoft Defender e firewall.

## Tecnologias e competências

**Wazuh · SIEM · Blue Team · Windows Event Logs · Linux · Docker · PowerShell · JSON · XML · MITRE ATT&CK · Vulnerability Management · Active Response**

O desenvolvimento envolveu configuração de infraestrutura, análise de logs, criação de regras personalizadas, troubleshooting, validação de controles e registro de evidências.

## Documentação técnica

| Documento | Conteúdo |
|---|---|
| [Arquitetura](docs/architecture.md) | Componentes e fluxo de dados |
| [Relatório de validação](docs/validation.md) | Resultados, horários e limitações |
| [Catálogo de regras](rules/README.md) | Regras 100100 a 100104 e técnicas MITRE |
| [Evidências visuais](screenshots/README.md) | Índice de capturas a publicar |

## Escopo e responsabilidade

Projeto educacional defensivo em ambiente virtual de laboratório, sem utilização de dados corporativos ou testes contra terceiros. A validação de Active Response empregou um evento sintético e um endereço IP reservado para documentação. Não representa um SOC corporativo em produção nem comprova interrupção de tráfego real. A persistência após recriação do container, os testes negativos e a revisão dos riscos residuais permanecem como melhorias.

## Autor

**Gabriel Alexandre** — profissional de TI com foco em evolução para Segurança da Informação, SOC e Blue Team.

[GitHub](https://github.com/Gabriel-F4l)

---

*Projeto de portfólio | Dezembro de 2026*
