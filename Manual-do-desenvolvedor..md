# Manual do Desenvolvedor: Aplicação ASP.NET Core com Entity Framework e PostgreSQL
Este manual do desenvolvedor fornece uma visão geral da estrutura de pastas e principais componentes de uma aplicação ASP.NET Core que utiliza o Entity Framework (EF) e o PostgreSQL como banco de dados. A aplicação é uma API REST que gerencia alunos, professores, cursos e projetos de um programa de pós-graduação. A autenticação e autorização são baseadas em JSON Web Tokens (JWT) e roles. A aplicação também inclui jobs diários para enviar e-mails aos alunos que estão concluindo seus cursos.

## Estrutura de Pastas
A aplicação segue uma hierarquia de pastas estruturada. Aqui está uma visão geral das principais pastas e arquivos:
```
- appsettings.Development.json
- appsettings.json
- Controllers/              # Contém controladores de API para cada entidade
- docker-compose.yaml       # Configuração do Docker Compose
- Dockerfile                # Dockerfile para a construção da aplicação
- gerdisc.csproj            # Arquivo de projeto
- gerdisc.sln               # Arquivo de solução
- Infrastructure/           # Contém vários componentes relacionados à infraestrutura
  - Extensions/             # Métodos de extensão e utilidades
  - Jobs/                   # Jobs em segundo plano (por exemplo, StudentsFinishing) usando o Hangfire
  - Repositories/           # Repositórios de acesso a dados
  - Validations/            # Atributos de validação personalizados
- Migrations/               # Migrações de banco de dados do EF
- Models/                   # Objetos de transferência de dados (DTOs), entidades, enums e mappers
- Properties/               # Propriedades relacionadas à configuração e segurança
- Services/                 # Serviços de lógica de negócio
  - Interfaces/             # Interfaces de serviço
- Settings/                 # Configurações da aplicação
- Startup.cs                # Configuração de inicialização da aplicação
```

## Principais Componentes

### Controllers
A pasta `Controllers` contém controladores de API responsáveis por lidar com as requisições e respostas HTTP para cada entidade. Aqui está um exemplo dos controladores disponíveis:

- CourseController
- DissertationController
- ExtensionController
- ExternalResearcherController
- ProfessorController
- ProjectController
- StudentController
- UserController

### Infrastructure
A pasta `Infrastructure` contém vários componentes relacionados à infraestrutura, incluindo extensões, jobs, repositórios e validações. Alguns componentes importantes são:

- Extensions: Contém métodos de extensão e utilidades utilizados em toda a aplicação.
- Jobs: Contém jobs em segundo plano implementados usando o Hangfire, como StudentsFinishing, que é executado diariamente para enviar e-mails aos alunos que estão concluindo seus cursos.
- Repositories: Contém repositórios de acesso a dados para cada entidade, implementando o padrão de repositório para interagir com o banco de dados.
- Validations: Contém atributos de validação personalizados usados para validar entradas, como `ValidCpfAttribute` e `ValidEmailAttribute`.

### Migrations
A pasta `Migrations` contém os arquivos de migração do banco de dados do Entity Framework. Esses arquivos são gerados automaticamente e refletem as alterações no modelo de banco de dados ao longo do tempo.

### Models
A pasta `Models` contém os objetos de transferência de dados (DTOs), entidades, enums e mappers.

- DTOs: Contém classes que representam os dados transferidos entre a API e o cliente.
- Entities: Contém as entidades do domínio que representam as tabelas do banco de dados.
- Enums: Contém enums utilizados na aplicação.
- Mapper: Contém mappers que fazem a conversão entre DTOs e entidades.

### Services
A pasta `Services` contém os serviços que implementam a lógica de negócio da aplicação. Cada serviço corresponde a uma entidade e fornece métodos para realizar operações relacionadas a essa entidade. Os serviços podem depender dos repositórios para acessar os dados e podem ser injetados em controladores ou outros componentes da aplicação.

- Interfaces: Contém interfaces dos serviços para facilitar a injeção de dependência.

### Settings
A pasta `Settings` contém as configurações da aplicação. Os arquivos de configuração fornecem valores que podem ser ajustados para diferentes ambientes, como desenvolvimento, teste e produção.

## Fluxo de Desenvolvimento
Para trabalhar efetivamente neste projeto, siga estas etapas:

1. Clone o repositório do projeto.
1. Certifique-se de ter as dependências necessárias instaladas: ASP.NET Core SDK, PostgreSQL, Docker, etc.
1. Revise a base de código existente e entenda a estrutura de pastas e os principais componentes.
1. Faça quaisquer alterações ou adições necessárias à base de código existente para implementar novos recursos ou corrigir problemas.
1. Teste suas alterações localmente, garantindo que a funcionalidade existente permaneça intacta.
1. Escreva novos testes ou atualize os testes existentes para cobrir suas alterações.
1. Use o Dockerfile e docker-compose.yaml fornecidos para criar e executar a aplicação em um ambiente de contêiner.
1. Implante a aplicação em um ambiente adequado, seguindo as melhores práticas de implantação.
1. Monitore e mantenha a aplicação em produção, garantindo sua estabilidade e desempenho.
1. Documente suas alterações e atualizações na base de código, incluindo comentários, mensagens de commit e descrições de pull requests.