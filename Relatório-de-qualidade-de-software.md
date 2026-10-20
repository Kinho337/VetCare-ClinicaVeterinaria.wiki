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
