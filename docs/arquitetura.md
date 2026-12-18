# Arquitetura

O SGI tem duas camadas:

1. **Google Planilhas.** É a base de dados: uma aba por tabela, mais as abas de painel, pesquisa, histórico, LGPD e incidentes.
2. **AppSheet.** É o aplicativo usado pela equipe: telas, colunas calculadas, ações, regras de segurança e painéis.

As regras de negócio ficam nas **colunas virtuais** do AppSheet. Assim a planilha guarda apenas dados, e os cálculos são refeitos a cada sincronização.

## Tabelas

| Tabela | Chave | Para que serve |
|---|---|---|
| `Clientes` | `ID` (CLI-0001…) | Uma linha por cliente com cobrança vencida no Asaas |
| `Auditoria` | `ID` (AUD-0001…) | Resultado da conferência do cliente com o contrato ou aditivo vigente |
| `Atendimentos` | `ID` | Contatos com o cliente (canal, setor, resumo, próxima ação) |
| `Negociacoes` | `ID` | Propostas, acordos e valores recuperados |
| `Juridico` | `ID` | Encaminhamentos ao Jurídico: etapa, notificação, processo, prazo interno |
| `Andamentos` | `ID` | Andamentos de cada encaminhamento ou processo |
| `Usuarios` | `Email` | Quem pode usar o app, com perfil, setor, situação (ativo) e quem liberou o acesso |
| `Indicadores` | `ID` | Uma linha com os totais usados no painel executivo |

### Colunas de `Clientes`

| Grupo | Colunas | Quem preenche |
|---|---|---|
| Dados do Asaas | Cliente, CPF CNPJ, Telefone, Cidade UF, UF, Valor em aberto, Parcelas vencidas, Vencimento mais antigo, Atualizado em, Origem | Importação diária (só leitura no app) |
| Cobrança | Situação financeira, Responsável, Próxima ação, Data próxima ação, Observações financeiras, Resposta do revisor | Financeiro |
| Jurídico | Observações jurídicas, Data do repasse ao Jurídico | Jurídico / ação de encaminhamento |
| Auditoria de alterações | Alterado por, Alterado em | Automático |

## Colunas virtuais (regras de negócio)

| Tabela | Coluna | Fórmula |
|---|---|---|
| Clientes | Dias em atraso | `IF(ISBLANK([Vencimento mais antigo]), 0, HOUR(TODAY() - [Vencimento mais antigo]) / 24)` |
| Clientes | Faixa de atraso | `IFS([Dias em atraso] <= 30, "1. Até 30 dias", [Dias em atraso] <= 90, "2. 31 a 90 dias", [Dias em atraso] <= 180, "3. 91 a 180 dias", [Dias em atraso] <= 365, "4. 181 a 365 dias", TRUE, "5. Acima de 1 ano")` |
| Clientes | Prioridade | `IFS([Situação financeira] = "Regularizado", "5. Regularizada", [Situação financeira] = "Em observação", "4. Em observação", [Dias em atraso] > 180, "1. Crítica", [Dias em atraso] > 90, "2. Alta", TRUE, "3. Moderada")` |
| Clientes | Resultado da auditoria | `ANY(SELECT(Auditoria[Resultado], AND([Cliente] = [_THISROW].[ID], [Vigente])))` |
| Clientes | Último atendimento | `MAX(SELECT(Atendimentos[Data], [Cliente] = [_THISROW].[ID]))` |
| Clientes | Valor recuperado | `SUM(SELECT(Negociacoes[Valor recuperado], [Cliente] = [_THISROW].[ID]))` |
| Clientes | Etapa jurídica | `ANY(SELECT(Juridico[Etapa], [Cliente] = [_THISROW].[ID]))` |
| Clientes | Data da notificação extrajudicial | `MAX(SELECT(Atendimentos[Data], AND([Cliente] = [_THISROW].[ID], STARTSWITH([Resumo do atendimento], "Mensagem extrajudicial"))))` |
| Clientes | Prazo da notificação | `IF(ISBLANK([Data da notificação extrajudicial]), "", WORKDAY([Data da notificação extrajudicial], 5))` |
| Clientes | CPF/CNPJ protegido | `IF(ISBLANK([CPF CNPJ]), "", CONCATENATE("***.***.", RIGHT([CPF CNPJ], 6)))` |
| Clientes | Ranking | Posição do cliente pelo valor em aberto, para o gráfico dos 10 maiores débitos |
| Indicadores | Clientes críticos | `COUNT(SELECT(Clientes[ID], [Prioridade] = "1. Crítica"))` |
| Indicadores | Prazo vencido para repasse | `COUNT(SELECT(Clientes[ID], AND([Situação financeira] = "Notificação extrajudicial enviada", ISNOTBLANK([Prazo da notificação]), TODAY() > [Prazo da notificação])))` |

### Providência pendente

É a coluna que diz à equipe **o que fazer agora** com cada cliente. As condições são testadas em ordem, e vale a primeira verdadeira:

```
IFS(
  AND([Situação financeira] = "Notificação extrajudicial enviada",
      ISNOTBLANK([Prazo da notificação]), TODAY() > [Prazo da notificação]),
    "Prazo da notificação vencido: avaliar repasse",
  AND(ISNOTBLANK([Data próxima ação]), [Data próxima ação] <= TODAY()),
    "Ação agendada vencida",
  AND(IN([Resultado da auditoria], {"Divergente", "Pendente"}),
      [Revisão da auditoria] <> "Revisado"),
    "Revisar divergência da auditoria",
  AND([Situação financeira] = "Encaminhado ao Jurídico", ISBLANK([Etapa jurídica])),
    "Registrar encaminhamento no Jurídico",
  AND([Prioridade] = "1. Crítica", ISBLANK([Último atendimento])),
    "Contato prioritário pendente",
  TRUE, ""
)
```

## Fatias (slices) usadas nas telas

| Fatia | Tabela | Uso |
|---|---|---|
| Top 10 devedores | Clientes | Ranking do painel |
| Inadimplência crítica | Clientes | Prioridade "1. Crítica" na área Financeira |
| Providências pendentes | Clientes | Clientes com providência a cumprir |
| Prazos jurídicos vencidos | Juridico | Prazo interno vencido |
| Auditoria a revisar | Auditoria | Resultados "Divergente" ou "Pendente" ainda não revisados |
| Gráficos (Clientes, Auditoria, Jurídico) | — | Fonte dos gráficos do painel |

## Navegação

| Menu | Telas |
|---|---|
| Painel executivo | Indicadores principais, ranking, prioridade, auditoria, tempo de atraso, inadimplência por estado, providências |
| Clientes | Lista agrupada por prioridade e ficha com as seções Cadastro, Financeiro, Jurídico e Auditoria |
| Financeiro | Providências, inadimplência crítica, negociações e acordos, atendimentos |
| Jurídico | Encaminhamentos, prazos vencidos, andamentos, etapas |
| Auditoria | A revisar, conferências, resultado da auditoria |
| Acessos | Usuários e perfis (só a Diretoria vê) |

## Planilha (camada Google Planilhas)

Além das tabelas, a planilha tem:

- **Painel**: cards e gráficos com filtros por UF e responsável;
- **Pesquisa**: busca por nome, CPF/CNPJ ou telefone, com filtros;
- **Histórico**: uma linha por dia de atualização, que alimenta o gráfico de evolução;
- **LGPD** e **Incidentes**: registros exigidos pela legislação (veja `seguranca-e-lgpd.md`).
