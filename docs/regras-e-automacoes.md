# Regras e automações

As ações do AppSheet transformam o fluxo de cobrança em botões. Cada botão só aparece quando faz sentido para aquele cliente e para o perfil de quem está usando.

`Perfil` abaixo é a abreviação de `LOOKUP(USEREMAIL(), "Usuarios", "Email", "Perfil")`.

## Ações na ficha do cliente

| Ação | Tipo | Aparece quando |
|---|---|---|
| **Registrar atendimento** | Abre o formulário de atendimento já ligado ao cliente | `IN(Perfil, {"Diretoria", "Financeiro", "Jurídico"})` |
| **Nova negociação** | Abre o formulário de negociação | `AND(IN(Perfil, {"Diretoria", "Financeiro"}), NOT(IN([Situação financeira], {"Regularizado", "Em observação"})))` |
| **Abrir WhatsApp** | Abre a conversa com o cliente | `AND(IN(Perfil, {"Diretoria", "Financeiro", "Jurídico"}), ISNOTBLANK([Telefone]), [Situação financeira] <> "Em observação")` |
| **Registrar mensagem extrajudicial** | Composta: lança a mensagem no histórico e marca "Notificação extrajudicial enviada" | Diretoria ou Financeiro; já houve atendimento; o cliente não está notificado, no Jurídico, regularizado, em observação nem com acordo |
| **Encaminhar ao Jurídico** | Composta: marca a data do repasse e cria o registro em `Juridico` | Diretoria ou Financeiro; notificação enviada; prazo de 5 dias úteis vencido; nenhum registro jurídico anterior |

## Ações automáticas (sincronização)

Depois de salvar um formulário, o sistema atualiza o cliente sozinho:

| Gatilho | O que acontece |
|---|---|
| Atendimento salvo | "Próxima ação" e "Data próxima ação" do cliente passam a ser as do atendimento |
| Negociação salva | A situação do cliente muda para "Em negociação" ou "Acordo firmado" |
| Encaminhamento salvo no Jurídico | A situação do cliente muda para "Encaminhado ao Jurídico" |
| Andamento salvo | O prazo interno do processo é atualizado com o do andamento |

## Fluxo completo de um cliente

1. **Entrada:** o cliente aparece no Asaas com cobrança vencida e entra na base com valor, parcelas e vencimento mais antigo.
2. **Conferência:** o valor é conferido no contrato ou no aditivo mais recente. O resultado (Confirmado, Pendente ou Divergente) vai para `Auditoria`.
3. **Prioridade:** o sistema calcula dias em atraso, faixa e prioridade.
4. **Cobrança:** o Financeiro registra atendimentos e negociações. Se houver acordo, acompanha as parcelas.
5. **Notificação:** sem acordo, o Financeiro registra a mensagem extrajudicial, e o prazo de 5 dias úteis começa.
6. **Repasse:** vencido o prazo, o botão "Encaminhar ao Jurídico" é liberado.
7. **Jurídico:** o Jurídico analisa, notifica, negocia ou ajuíza a execução e registra cada andamento.

## Exceções tratadas

- **Em observação:** cliente em tratativa direta com o advogado responsável. Não aparecem os botões de cobrança e WhatsApp, e ele não entra na fila de contatos.
- **Contrato não localizado:** o cliente fica "Pendente" na auditoria e entra na fila "A revisar". Não é cobrado até a revisão.
- **Sem telefone no Asaas:** a verificação cadastral aponta o alerta, e o telefone é procurado no contrato.
