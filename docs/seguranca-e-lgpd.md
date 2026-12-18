# Segurança e LGPD

## Controle de acesso

- O app exige **login Google** e não é público.
- Todas as tabelas têm um **filtro de segurança**. Quem não está cadastrado em `Usuarios` com `Ativo = Sim` não recebe nenhum dado no aparelho:

```
AND(
  IN(USEREMAIL(), SELECT(Usuarios[Email], [Ativo])),
  IN(LOOKUP(USEREMAIL(), "Usuarios", "Email", "Perfil"),
     {"Diretoria", "Financeiro", "Jurídico", "Controladoria"})
)
```

- O **modo de atualização** de cada tabela depende do perfil. Exemplo da tabela `Juridico`:

```
IF(IN(Perfil, {"Diretoria"}), "ALL_CHANGES",
  IF(IN(Perfil, {"Jurídico"}), "ADDS_AND_UPDATES",
    IF(IN(Perfil, {"Financeiro"}), "ADDS_ONLY", "READ_ONLY")))
```

## Matriz de acesso por perfil

| Informação | Diretoria | Financeiro | Jurídico | Controladoria | Colaborador |
|---|---|---|---|---|---|
| Painel e indicadores | Tudo | Tudo | Só a área jurídica | Tudo | Não vê |
| Dados do cliente (CPF, telefone) | Edita | Edita a cobrança | Lê | Lê | Não vê |
| Valores e parcelas em aberto | Vê | Vê | Vê | Vê | Não vê |
| Atendimentos | Tudo | Cria e edita | Cria e edita | Lê | Não vê |
| Negociações e acordos | Tudo | Cria e edita | Lê | Lê | Não vê |
| Encaminhamentos ao Jurídico | Tudo | Só encaminha | Cria e edita | Lê | Não vê |
| Andamentos processuais | Tudo | Lê | Cria e edita | Lê | Não vê |
| Auditoria | Tudo | Edita | Não vê | Lê | Não vê |
| Usuários e permissões | Libera e bloqueia | Não vê | Não vê | Não vê | Não vê |
| Excluir registros | Só a Diretoria | Não | Não | Não | Não |

Mais regras:

- Os **dados vindos do Asaas** (nome, CPF/CNPJ, telefone, valores, parcelas, vencimento) só podem ser editados pela Diretoria: `Editable_If = (Perfil = "Diretoria")`.
- Cada usuário registra **quem liberou o acesso** e **em que data**, preenchidos automaticamente (`USEREMAIL()` e `TODAY()`).
- Os botões de ação só aparecem para os perfis autorizados (veja `regras-e-automacoes.md`).

## Medidas de LGPD (Lei nº 13.709/2018)

| Princípio | Medida aplicada |
|---|---|
| Finalidade e necessidade (artigo 6º, incisos I e III, da Lei nº 13.709/2018) | Só os dados necessários à cobrança: nome, CPF/CNPJ, telefone, **cidade e UF** (sem endereço completo) e valores |
| Segurança (artigo 46, da Lei nº 13.709/2018) | Login obrigatório, filtro por perfil, planilha-base sem compartilhamento, exclusão restrita à Diretoria |
| Prevenção | CPF/CNPJ mascarado (`***.***.123-45`) para quem não precisa do número completo |
| Responsabilização (artigo 6º, inciso X, da Lei nº 13.709/2018) | Registro de quem alterou cada cliente e quando; registro de quem liberou cada acesso |
| Registro das operações (artigo 37, da Lei nº 13.709/2018) | Aba **LGPD** com controlador, operadores, finalidade, base legal, dados tratados, compartilhamentos, retenção e medidas de segurança |
| Incidentes (Resolução CD/ANPD nº 15/2024) | Aba **Incidentes** para registrar qualquer incidente de segurança, comunicado ou não, guardado por no mínimo 5 anos |

## Pontos de atenção na implantação real

- Cada pessoa precisa usar a **própria conta Google**. Contas compartilhadas anulam o controle por perfil e o registro de alterações.
- A planilha-base **não deve ser compartilhada** com a equipe: quem abre a planilha vê tudo, sem os limites do app.
- Encarregado de dados, termos de confidencialidade da equipe e contratos com os operadores (Google, Asaas) ficam a cargo do escritório.
