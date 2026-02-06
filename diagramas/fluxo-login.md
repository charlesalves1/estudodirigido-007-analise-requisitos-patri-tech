sequenceDiagram
    participant Usuario
    participant Sistema
    participant Banco

    Usuario->>Sistema: Informa login e senha
    Sistema->>Banco: Valida credenciais
    Banco-->>Sistema: Retorna dados do usuário
    Sistema-->>Usuario: Libera acesso conforme perfil
