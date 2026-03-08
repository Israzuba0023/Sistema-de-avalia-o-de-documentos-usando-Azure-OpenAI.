# Projeto de Sistema de Avaliação de Documentos com Azure OpenAI

Este projeto demonstra como construir um sistema de avaliação e análise de documentos utilizando o Azure OpenAI Service. O objetivo é carregar documentos, extrair seu conteúdo e, posteriormente, usar os modelos de linguagem avançados da OpenAI para avaliar ou processar o texto de acordo com critérios definidos.

## 🚀 Primeiros Passos

Siga os passos abaixo para configurar e executar o projeto.

### 1. Configuração do Azure OpenAI Service

Antes de começar, você precisará ter acesso a um recurso do Azure OpenAI. Certifique-se de ter as seguintes informações:

*   **Azure OpenAI Endpoint**: A URL do seu endpoint.
*   **Azure OpenAI API Key**: Sua chave de API para autenticação.
*   **Azure OpenAI API Version**: A versão da API que você está utilizando (ex: `2024-02-01`).

Essas credenciais serão configuradas nas variáveis de ambiente ou diretamente no código (preferencialmente usando Secrets do Colab).

### 2. Carregamento de Documentos

O sistema permite o carregamento de documentos para análise. Atualmente, suporta:

*   **Arquivos de Texto (`.txt`)**: Upload direto via Colab.
*   **Arquivos PDF (`.pdf`)**: Há um exemplo de como usar a biblioteca `PyPDF2` para extrair texto de PDFs.

### Próximos Passos

*   Definir os critérios de avaliação.
*   Desenvolver prompts para o modelo do Azure OpenAI.
*   Processar o conteúdo extraído com o modelo.
*   Apresentar os resultados da avaliação.
