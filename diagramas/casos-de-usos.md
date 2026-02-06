flowchart LR

Admin[Administrador]
Professor[Professor/Servidor]
Tecnico[Técnico de Manutenção]
RFID[Sistema RFID]

Sistema((PATRI-TECH))

Admin -->|Cadastrar usuários| Sistema
Admin -->|Cadastrar equipamentos| Sistema
Admin -->|Gerar relatórios| Sistema

Professor -->|Solicitar equipamento| Sistema
Professor -->|Devolver equipamento| Sistema
Professor -->|Consultar histórico| Sistema

Tecnico -->|Registrar manutenção| Sistema
Tecnico -->|Atualizar status| Sistema

RFID -->|Ler etiquetas| Sistema
RFID -->|Registrar movimentações| Sistema
