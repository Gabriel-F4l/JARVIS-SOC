# Evidências visuais — JARVIS SOC

O conjunto selecionado contém oito capturas reais dos testes de 01/12/2026, recortadas para retirar cabeçalhos com identificadores e elementos do navegador. A publicação dos arquivos PNG ainda está pendente.

| Arquivo | O que demonstra |
|---|---|
| `01-active-response.png` | Detecção 100104 e eventos 657 de bloqueio e reversão no mesmo painel |
| `02-correlacao-logon.png` | Falhas repetidas seguidas de logon bem-sucedido, regra 100102 |
| `03-correlacao-administrativa.png` | Alteração administrativa após logon suspeito no mesmo endpoint, nível 14 |
| `04-vulnerabilidades-antes.png` | 19 achados: 16 altos e 3 médios |
| `05-vulnerabilidades-depois.png` | Avaliação posterior: 2 achados altos |
| `06-vulnerabilidades-solved.png` | Histórico de vulnerabilidades do Edge classificadas como Solved |
| `07-defender-deteccao.png` | Alerta antimalware do Microsoft Defender, regra 62123, nível 12 |
| `08-bloqueio-conta.png` | Evento Windows 4740, bloqueio de conta |

A primeira captura é a principal evidência do ciclo de detecção e resposta. A redução de achados não comprova, isoladamente, a instalação de todos os patches. O alerta Defender comprova a detecção antimalware; a identificação específica do EICAR exige detalhes adicionais. O teste de firewall não mediu interrupção de tráfego real.

Para completar a galeria, enviar os oito arquivos PNG para esta pasta. Não publicar chaves de cluster, credenciais, tokens ou dados corporativos.

[Relatório de validação](../docs/validation.md) · [Arquitetura](../docs/architecture.md)
