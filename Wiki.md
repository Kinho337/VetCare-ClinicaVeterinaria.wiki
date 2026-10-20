

<!-- Página: Home.md -->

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


---

<!-- Página: Instalacao-e-Configuracao.md -->

# Instalação e configuração

## Requisitos
- .NET SDK 8.0.
- MySQL 8 ou compatível.
- Visual Studio 2022 com a carga de trabalho **Desenvolvimento ASP.NET e Web**.
- Conexão com a internet para recursos carregados por CDN, como Bootstrap, fontes e scripts de validação.

## Obter e abrir o projeto
1. Baixe ou clone o repositório.
2. Extraia o projeto em uma pasta nova, sem misturar arquivos com versões antigas.
3. Abra `VetCare.sln` no Visual Studio.
4. Aguarde a restauração dos pacotes NuGet.
5. Configure a conexão com o banco conforme as instruções abaixo.
6. Use **Compilação → Recompilar Solução** e depois execute com `F5` ou `Ctrl+F5`.

## Banco de dados: instalação nova
Para uma instalação nova, execute o script `VetCare/Database/vetcare_db.sql` no MySQL Workbench. Depois configure a conexão da aplicação e inicie o sistema.

## Banco de dados: base existente
Esta versão adiciona estruturas relacionadas aos vínculos de tutores e animais. **Faça backup antes de atualizar.**

1. Confira qual banco a aplicação utiliza.
2. Abra `VetCare/Database/upgrade_v1_vinculos.sql`.
3. Se o nome do banco for diferente, ajuste a instrução `USE vetcare_db;` para o nome correto.
4. Execute o script de atualização uma única vez.
5. Se o MySQL informar que uma coluna ou tabela já existe, pare e confira o estado do banco antes de tentar novamente.
6. Não execute `vetcare_db.sql` sobre uma base que já contém dados. Esse arquivo é destinado à criação de uma base nova.

O uso de `EnsureCreated()` não substitui a atualização de tabelas existentes.

## Configurar a conexão
No arquivo local `VetCare/appsettings.json`, configure `ConnectionStrings:DefaultConnection` com as credenciais do seu MySQL. Exemplo de formato:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=vetcare_db;Uid=SEU_USUARIO;Pwd=SUA_SENHA;"
  }
}
```

Use as credenciais locais do ambiente. **Não publique senhas reais, tokens ou strings de conexão privadas no GitHub.**

## Contas de demonstração
O README do projeto documenta as contas iniciais de demonstração para Administrador e Veterinário. Elas devem ser utilizadas apenas em ambiente local de teste e alteradas antes de qualquer implantação pública. O cliente/tutor pode criar a própria conta pela tela de cadastro.

## Fluxo de vínculo familiar
1. A equipe abre a ficha do animal e obtém o código de vínculo.
2. O familiar cria uma conta com seus próprios dados.
3. No portal, informa o código e envia a solicitação.
4. A equipe abre a área **Vínculos** e aprova ou recusa a solicitação.
5. Após aprovação, o animal aparece no portal do familiar associado à ficha existente, sem criação de uma ficha duplicada.


---

<!-- Página: Plano-de-Testes.md -->

# Plano de testes

## Objetivo
Verificar os fluxos principais do VetCare e avaliar se o comportamento observado corresponde ao esperado para uma aplicação de gestão veterinária.

## Escopo
- Autenticação, cadastro de cliente e controle de acesso.
- Cadastro e edição de tutores e animais.
- Validação de identificadores repetidos.
- Agendamentos e alteração de status.
- Registro de atendimentos e relatório clínico.
- Portal do tutor.
- Solicitação, aprovação e recusa de vínculos familiares.
- Responsividade, usabilidade, integridade e aspectos básicos de segurança.

## Estratégia
A validação combina:
1. Revisão estática da estrutura e da configuração do projeto.
2. Testes manuais dos fluxos pela interface.
3. Demonstração audiovisual dos cenários executados.
4. Verificação dos resultados esperados e registro de eventuais limitações.

## Evidência da execução
A demonstração em vídeo foi enviada ao professor junto ao acesso ao repositório da clínica. O vídeo deve ser considerado evidência dos passos e resultados que aparecem efetivamente nele. Esta documentação não substitui medições específicas de desempenho ou auditorias de segurança que não tenham sido realizadas.

## Critérios de status
- **Aprovado:** comportamento observado corresponde ao resultado esperado.
- **Reprovado:** comportamento observado diverge do resultado esperado.
- **Bloqueado:** não foi possível executar por falha de ambiente ou dependência.
- **Não executado:** cenário ainda não foi testado.

## Ambiente previsto
- Windows.
- Visual Studio 2022.
- .NET SDK 8.
- MySQL 8 ou compatível.
- Navegador atualizado.

## Critério de conclusão
Os cenários essenciais devem ser demonstrados e as falhas encontradas devem ser descritas com passos para reprodução. A conclusão de qualidade deve diferenciar o que foi demonstrado em vídeo, o que foi revisado no código e o que ainda exigiria testes adicionais.


---

<!-- Página: Testes-Funcionais.md -->

# Testes funcionais

Os testes funcionais verificam as operações e regras de negócio da VetCare. A demonstração em vídeo enviada ao professor documenta os cenários apresentados na gravação. Para manter a rastreabilidade, os casos abaixo descrevem o comportamento esperado.

| ID | Cenário | Resultado esperado |
|---|---|---|
| TF-01 | Login válido | Usuário acessa a área permitida ao seu perfil. |
| TF-02 | Senha incorreta | O acesso é negado e uma mensagem apropriada é exibida. |
| TF-03 | Cadastro de cliente | Uma conta pode ser criada com dados válidos e inéditos. |
| TF-04 | E-mail já utilizado | A duplicidade é bloqueada com uma mensagem compreensível. |
| TF-05 | Associação a tutor existente | CPF e e-mail correspondentes permitem associar a conta ao cadastro existente, conforme as regras implementadas. |
| TF-06 | Cadastro de animal | Animal é salvo com os dados informados e código de vínculo. |
| TF-07 | Identificação/microchip duplicado | O sistema impede criar outra ficha com o mesmo identificador. |
| TF-08 | Criar ou editar tutor | Os dados são persistidos corretamente. |
| TF-09 | Criar ou editar animal e fotos | Dados e imagens são salvos sem sobrescrever indevidamente outra ficha. |
| TF-10 | Agendamento válido | Um agendamento válido é criado para animal, serviço e profissional disponíveis. |
| TF-11 | Alterar status de agendamento | A alteração permitida é salva e refletida na listagem. |
| TF-12 | Registrar atendimento | O atendimento é salvo e pode ser consultado. |
| TF-13 | Relatório clínico | O relatório apresenta os dados clínicos disponíveis e pode ser enviado à impressão do navegador. |
| TF-14 | Solicitar vínculo familiar | A solicitação pelo código de vínculo fica disponível para análise da equipe. |
| TF-15 | Solicitação duplicada pendente | O sistema impede ou trata a repetição da solicitação pendente sem criar vínculos duplicados. |
| TF-16 | Aprovar vínculo | O animal aparece no portal da segunda conta associado à mesma ficha clínica. |
| TF-17 | Recusar vínculo | A solicitação recusada não concede acesso ao animal. |
| TF-18 | Cliente acessa rota operacional | O acesso a rotas não permitidas ao perfil Cliente é negado. |
| TF-19 | Isolamento do portal | O cliente visualiza apenas os animais e dados aos quais está vinculado. |
| TF-20 | Cadastro de veterinário | O cadastro respeita as validações aplicáveis, incluindo a unicidade do CRMV quando prevista. |

## Evidência
**Vídeo de demonstração:** enviado ao professor junto ao acesso ao repositório da clínica.

O vídeo deve ser usado para confirmar os cenários que aparecem na gravação. Se algum caso da tabela não tiver sido demonstrado, ele deve ser executado separadamente antes de ser considerado validado.


---

<!-- Página: Testes-Nao-Funcionais.md -->

# Testes não funcionais

Os testes não funcionais avaliam atributos de qualidade do sistema além das regras de negócio.

| ID | Dimensão | Verificação / critério |
|---|---|---|
| TNF-01 | Usabilidade | Formulários, rótulos e mensagens devem ser compreensíveis. |
| TNF-02 | Responsividade | As telas devem permanecer utilizáveis em desktop e em larguras de celular. |
| TNF-03 | Compatibilidade | Os fluxos principais devem funcionar em navegadores atuais suportados. |
| TNF-04 | Desempenho | Medir o tempo de abertura das telas em ambiente definido e registrar os valores; não há meta numérica formal neste documento. |
| TNF-05 | Autorização | Rotas protegidas devem impedir o acesso de perfis sem permissão. |
| TNF-06 | Proteção de credenciais | Senhas reais e strings de conexão privadas não devem ser versionadas no repositório. |
| TNF-07 | Integridade | A aprovação de vínculo deve associar tutores à ficha existente sem duplicar o animal. |
| TNF-08 | Confiabilidade | Falhas de conexão não devem expor detalhes técnicos sensíveis ao usuário final. |
| TNF-09 | Impressão | O relatório clínico deve ser legível e não apresentar cortes relevantes ao salvar como PDF. |
| TNF-10 | Manutenibilidade | A solução deve compilar no ambiente de desenvolvimento com as dependências corretas. |
| TNF-11 | Atualização de banco | O script de atualização deve ser testado em cópia de banco, preservando os dados existentes. |
| TNF-12 | Acessibilidade básica | Os principais controles devem ter rótulos e foco visível, com navegação por teclado quando aplicável. |

## Evidência e limitações
A demonstração em vídeo enviada ao professor registra os aspectos visuais e funcionais que aparecem na gravação. Testes de desempenho com medição, auditoria de segurança, compatibilidade abrangente e acessibilidade formal exigem verificações específicas; não devem ser declarados como aprovados apenas por aparecerem neste plano.


---

<!-- Página: Relatorio-de-Qualidade.md -->

# Relatório de qualidade de software

## 1. Identificação
- **Projeto:** VetCare — Sistema de Clínica Veterinária
- **Tecnologia:** ASP.NET Core MVC, .NET 8, C#, Entity Framework Core e MySQL
- **Arquivo de projeto:** `VetCare/VetCare.csproj`
- **Framework declarado:** `net8.0`
- **Evidência audiovisual:** vídeo de demonstração enviado ao professor junto ao acesso ao repositório da clínica.

## 2. Objetivo
Documentar a estratégia de validação da VetCare, os principais cenários funcionais e não funcionais e os limites da evidência disponível.

## 3. Resumo do sistema
O VetCare oferece funcionalidades para autenticação, gestão de tutores e animais, agendamentos, atendimentos clínicos, relatório para impressão e portal do tutor. A versão documentada utiliza um relacionamento entre tutores e animais que permite associar mais de um tutor ao mesmo animal sem criar uma ficha clínica duplicada.

## 4. Revisão estática do projeto
A inspeção dos arquivos do projeto confirma:
- O arquivo `VetCare.csproj` declara `TargetFramework` como `net8.0`.
- O projeto referencia `Microsoft.EntityFrameworkCore.Design` versão `8.0.11` e `Pomelo.EntityFrameworkCore.MySql` versão `8.0.3`.
- O README documenta .NET SDK 8, MySQL 8 ou compatível e execução pelo Visual Studio 2022.
- O projeto inclui controllers para autenticação, tutores, animais, agendamentos, atendimentos, portal e vínculos.
- O projeto contém scripts SQL separados para criação de uma base nova e atualização de uma base existente.

## 5. Evidência da execução
A demonstração prática dos fluxos do sistema foi gravada em vídeo e enviada ao professor junto ao acesso ao repositório da clínica. O vídeo constitui evidência dos cenários que aparecem efetivamente na gravação, incluindo as telas e interações demonstradas.

A documentação da Wiki complementa a demonstração com os critérios de teste e a descrição dos resultados esperados. Não são atribuídos resultados específicos a cenários que não estejam demonstrados ou confirmados por execução.

## 6. Avaliação funcional
Os principais fluxos definidos para validação são:
- Autenticação e cadastro de cliente.
- Validação de e-mail já utilizado.
- Cadastro e edição de tutores e animais.
- Prevenção de identificação duplicada.
- Criação e alteração de agendamentos.
- Registro de atendimento e consulta do relatório clínico.
- Solicitação e aprovação/recusa de vínculo familiar.
- Acesso ao portal do tutor e proteção das rotas operacionais.

A evidência final de cada fluxo deve ser interpretada conforme o que foi demonstrado no vídeo enviado ao professor.

## 7. Avaliação não funcional
Foram definidos critérios para usabilidade, responsividade, compatibilidade, desempenho, autorização, proteção de credenciais, integridade, confiabilidade, impressão, manutenibilidade e acessibilidade básica.

A presença dos critérios neste relatório representa o escopo de avaliação. Medições de desempenho, testes de carga, auditoria de segurança e avaliações formais de acessibilidade não são presumidos como realizados sem evidências específicas.

## 8. Limitações
- A revisão estática confirma a configuração declarada no projeto, mas não substitui a compilação em cada ambiente.
- A configuração local do MySQL pode influenciar a execução.
- A atualização de banco existente requer backup e uso do script apropriado.
- A impressão em PDF depende das opções do navegador.
- A demonstração em vídeo comprova apenas os cenários e resultados que aparecem efetivamente na gravação.

## 9. Conclusão
A VetCare está configurada no projeto para utilizar **.NET 8** e apresenta uma estrutura ASP.NET Core MVC com integração ao MySQL. A documentação descreve os fluxos funcionais centrais e os critérios não funcionais relevantes para o sistema.

A demonstração em vídeo foi enviada ao professor junto ao acesso ao repositório da clínica e deve ser considerada evidência dos cenários efetivamente apresentados. A avaliação de qualidade deve permanecer limitada às funcionalidades demonstradas e às verificações realizadas; testes de desempenho instrumentados, auditoria de segurança e outras avaliações especializadas exigem evidências próprias.

## 10. Referências internas
- `VetCare/VetCare.csproj`
- `VetCare/README.md`
- `VetCare/CHECKLIST_TESTES.md`
- `VetCare/Controllers/`
- `VetCare/Models/`
- `VetCare/Database/`


---

<!-- Página: Defeitos-e-Limitacoes.md -->

# Defeitos e limitações

## Registro de defeitos
Não registrar defeitos fictícios. Se nenhum defeito foi observado durante os testes demonstrados, informar que nenhum defeito foi registrado na evidência analisada, sem afirmar que o sistema está livre de defeitos.

| ID | Descrição | Severidade | Como reproduzir | Situação |
|---|---|---|---|---|
| — | Nenhum defeito documentado nesta página até o momento. Atualizar caso um problema seja identificado. | — | — | A revisar após testes |

## Critérios de severidade
- **Crítica:** exposição indevida de dados, perda/corrupção de registros ou bloqueio de uma função essencial sem alternativa.
- **Alta:** função essencial falha sem alternativa razoável.
- **Média:** falha parcial com alternativa temporária.
- **Baixa:** problema visual ou de conveniência sem impacto relevante nos dados.

## Limitações conhecidas
- O projeto exige .NET SDK 8 e uma conexão MySQL configurada.
- Para uma base existente, deve ser feito backup e executado o script de atualização apropriado uma única vez.
- O relatório clínico usa a impressão do navegador; o resultado deve ser conferido antes de entregar ou imprimir.
- O vídeo enviado ao professor comprova os passos que aparecem na gravação, mas não substitui medições de desempenho, auditoria de segurança ou testes de carga.
- A ausência de defeitos registrados nesta página não significa que não existam defeitos; significa apenas que nenhum foi documentado aqui.

## Como registrar um defeito
Para cada problema encontrado, informe:
1. ID (por exemplo, `DEF-001`).
2. Título e descrição.
3. Severidade.
4. Ambiente e pré-condições.
5. Passos para reproduzir.
6. Resultado esperado.
7. Resultado observado.
8. Evidência (captura, trecho do vídeo ou log sem dados sensíveis).
9. Situação (Aberto, Em correção, Resolvido ou Não reproduzido).
