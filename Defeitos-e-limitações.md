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
