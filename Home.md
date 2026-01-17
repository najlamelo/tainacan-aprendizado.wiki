 # Ambiente de Aprendizado Tainacan

  Bem-vindo ao ambiente de aprendizado do Tainacan!

  Este projeto foi criado para permitir que você aprenda a usar o **Tainacan** de forma prática, sem precisar configurar servidores ou se preocupar com aspectos técnicos.

  ---

  ## O que é este projeto?

  Um ambiente completo e autocontido que inclui:
  - WordPress configurado em português
  - Plugin Tainacan instalado e ativado
  - Banco de dados MariaDB
  - Interface phpMyAdmin para visualizar dados

  Tudo isso roda no seu computador através do Docker, de forma isolada e segura.

  ---

  ## Tutoriais

  ### 1. Instalando o Ambiente
  **[[Instalando-o-Ambiente]]**

  Aprenda a instalar o Docker e colocar o ambiente para funcionar no seu computador.

  ### 2. Primeiros Passos no Tainacan
  **[[Primeiros-Passos-no-Tainacan]]**

  Aprenda a usar o Tainacan para criar e gerenciar seu acervo digital.

  ---

  ## Acesso Rápido

  | Recurso | Endereço | Credenciais |
  |---------|----------|-------------|
  | **Site WordPress** | http://localhost:8080 | - |
  | **Painel Admin** | http://localhost:8080/wp-admin | admin / tainacan123 |
  | **phpMyAdmin** | http://localhost:8081 | wordpress / wordpress |

  ---

  ## Comandos Úteis

  ```bash
  # Iniciar o ambiente
  docker-compose up -d

  # Parar o ambiente
  docker-compose down

  # Recomeçar do zero (apaga tudo!)
  docker-compose down -v
  docker-compose up -d
  docker exec tainacan-wordpress setup-tainacan.sh

  ---
  Recursos Adicionais

  - https://wiki.tainacan.org
  - https://tainacan.org
  - https://tainacan.discourse.group

  ---