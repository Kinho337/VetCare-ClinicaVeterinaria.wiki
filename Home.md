# VetCare — Sistema de Clínica Veterinária

## Visão geral
O **VetCare** é uma aplicação web para apoiar a gestão de uma clínica veterinária e permitir que tutores acompanhem os animais associados às suas contas. O sistema reúne cadastro de tutores e animais, agendamentos, atendimentos clínicos, relatório para impressão e portal do tutor.

## Tecnologias
- ASP.NET Core MVC
- **.NET 8** (`TargetFramework: net8.0`)
- C#
- Entity Framework Core
- MySQL
- Razor Views, HTML, CSS e JavaScript

## Principais funcionalidades
- Autenticação e controle de acesso por perfil.
- Cadastro e manutenção de tutores e animais.
- Cadastro de veterinários e serviços.
- Agendamentos e alteração de status.
- Registro de atendimentos e relatório clínico para impressão.
- Portal do tutor com animais associados, agendamentos e histórico disponível.
- Solicitação e aprovação de vínculo familiar por código.
- Relacionamento entre vários tutores e um mesmo animal, mantendo uma única ficha clínica.

## Demonstração e evidência
A demonstração prática dos fluxos do sistema foi registrada em vídeo e **enviada ao professor junto ao acesso ao repositório da clínica**. O vídeo é indicado como evidência audiovisual da execução dos cenários demonstrados, em complemento à documentação desta Wiki.

## Documentação
- [Instalação e configuração](Instalacao-e-Configuracao)
- [Plano de testes](Plano-de-Testes)
- [Testes funcionais](Testes-Funcionais)
- [Testes não funcionais](Testes-Nao-Funcionais)
- [Relatório de qualidade](Relatorio-de-Qualidade)
- [Defeitos e limitações](Defeitos-e-Limitacoes)

## Estrutura do projeto
- `Controllers/` — ações MVC e controle de acesso.
- `Models/` — entidades e relacionamentos.
- `ViewModels/` — modelos usados em formulários e no portal.
- `Data/` — contexto Entity Framework, dados iniciais e serviço de fotos.
- `Views/` — páginas Razor.
- `wwwroot/` — arquivos estáticos, estilos e imagens.
- `Database/` — scripts SQL de criação e atualização do banco.
- `Program.cs` — configuração e inicialização da aplicação.

## Observação
Esta Wiki documenta a estrutura, os fluxos e a estratégia de validação do projeto. A demonstração em vídeo comprova os cenários que aparecem efetivamente no vídeo; verificações não visíveis nele devem ser entendidas como critérios de teste documentados, não como resultados instrumentais medidos.
