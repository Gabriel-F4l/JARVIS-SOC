# Relatório de validação — 01/12/2026

Testes positivos em laboratório; não é homologação de produção.

| Cenário | Evidência |
|---|---|
| Falhas de autenticação | Windows 4625, regra nativa 60122; regra 100101 nível 12 |
| Bloqueio de conta | Windows 4740, regra 60115 |
| Logon após falhas | Regra 100102 nível 13 |
| Alteração do grupo Administradores | Regra 100103 nível 14 |
| EICAR | Cenário de teste benigno com Defender; evidência primária específica ainda não incluída neste repositório |
| Vulnerabilidades | Inventário inicial com 19 achados (16 altos, 3 médios); painel posterior com 2 altos; eventos Solved para Edge |
| Active Response | Regra 100104 nível 12; regra 657 registra add e delete no endpoint |

## Linha do tempo de correlação
Horário exibido no Dashboard (Brasília):
- 16:45:56 — possível brute force (100101).
- 16:47:43 — logon bem-sucedido após falhas (100102).
- 16:48:39 — alteração administrativa no mesmo endpoint (100103).

A conta de teste foi removida do grupo Administradores depois do teste. A última correlação é por endpoint, não prova que a mesma identidade realizou a alteração.

## Gestão de vulnerabilidades
O inventário inicial tinha 18 achados do Edge e 1 do App Installer. O painel posterior apresentou 2 achados (App Installer e Windows). A redução líquida foi de 17 achados (89,5%). O App Installer passou de 1.26.509.0 para 1.29.380.0. O executável Edge ainda reportou a mesma versão na verificação disponível; portanto não se atribui a baixa dos achados exclusivamente a um patch. A ausência de resultados em uma consulta posterior não comprova ausência de vulnerabilidades. É necessário confirmar versões, inventário atualizado e boletins aplicáveis.

## Active Response
Evento sintético com IP reservado para documentação, 192.0.2.123. O Manager originou o alerta; o agente Windows executou netsh.exe. O monitoramento do firewall observou a regra surgir e desaparecer.

| Fonte | Horário | Operação |
|---|---|---|
| Log local Windows | 17:46:25 | add |
| Log local Windows | 17:47:25 | delete |
| Dashboard | 17:46:29 | 100104 |
| Dashboard | 17:46:32 | 657 add |
| Dashboard | 17:47:20 | 657 delete |

O intervalo de 60 segundos é comprovado pelo log local, não pelos timestamps de indexação. O teste não mediu interrupção de tráfego real.

## Pendências
Testes negativos e falsos positivos, correlação por identidade, sincronização de relógios, persistência após recriação, remoção do acionador sintético e tratamento dos achados residuais.
