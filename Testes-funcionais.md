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
