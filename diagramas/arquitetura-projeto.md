flowchart TD

Frontend[Interface / API]
Aplicacao[Lógica de Negócio]
Persistencia[Banco de Dados]
RFID[Integração RFID]

Frontend --> Aplicacao
Aplicacao --> Persistencia
Aplicacao --> RFID
