# Catálogo de regras personalizadas

| ID | Nível | Finalidade | MITRE ATT&CK |
|---|---:|---|---|
| 100100 | 13 | Adição ao grupo Administradores local | T1098.007 |
| 100101 | 12 | Falhas repetidas de logon, mesma conta e computador, frequência 5 em 120 s | T1110 |
| 100102 | 13 | Logon após alerta 100101, janela 300 s | T1110, T1078 |
| 100103 | 14 | Alteração administrativa após logon suspeito, mesmo computador, janela 300 s | T1098, T1078 |
| 100104 | 12 | Evento JSON sintético restrito ao IP documental 192.0.2.123 | Teste de automação, sem atribuição de técnica adversária |

O XML integral deve ser exportado do ambiente final, revisado e validado antes de publicação. O catálogo não é um arquivo de configuração executável.
