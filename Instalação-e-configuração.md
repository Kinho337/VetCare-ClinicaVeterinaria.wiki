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
