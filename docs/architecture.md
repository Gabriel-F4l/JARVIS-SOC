# Arquitetura e fluxo de dados

Laboratório pessoal defensivo, com duas VMs no VirtualBox. Não representa infraestrutura de uma empresa.

| Componente | Função |
|---|---|
| SOC-SRV01 / Ubuntu / Docker | Wazuh Manager, Indexer e Dashboard |
| SOC-WIN11 / Windows 11 Pro | Agente Wazuh, Microsoft Defender e Windows Firewall |

O agente envia eventos ao Manager (TCP 1514). O Manager analisa regras; Filebeat encaminha alertas ao Indexer; o Dashboard permite investigação. Active Response envia ações ao agente autorizado.

```mermaid
flowchart LR
 W[Windows 11: Agent e Defender] -->|Eventos| M[Wazuh Manager]
 M --> F[Filebeat]
 F --> I[Indexer]
 I --> D[Dashboard]
 M -->|Active Response| B[Windows Firewall]
 B -->|Registro de execução| W
```

Versão observada: Wazuh 4.14.11. O ambiente usa uma rede virtual de laboratório. Endereços internos e segredos não são necessários para reproduzir a arquitetura.

## Operação
A configuração do Manager é montada pelo Docker, e as regras ficam em volume persistente. Durante os testes, uma alteração no arquivo montado não apareceu no arquivo ativo após restart do container; foi necessário aplicar o bloco ao arquivo ativo e reiniciar os serviços internos. A persistência após recriação ainda precisa ser testada. Não copiar configurações completas contendo chaves, senhas ou certificados privados.
