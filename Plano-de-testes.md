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
