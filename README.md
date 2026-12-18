# SGI · Sistema de Gestão de Inadimplência

Sistema de gestão de inadimplência feito para o setor financeiro de um escritório de advocacia. O sistema conecta a cobrança do Financeiro à atuação do Jurídico, num processo único e rastreável. O nome do escritório foi omitido.

> **Todos os dados deste repositório são fictícios.** Os nomes foram inventados, e CPFs, CNPJs e telefones seguem um formato propositalmente inválido (CPF `000.xxx.xxx-00`, DDD `00`). Nenhum dado de cliente real foi usado.

![Demonstração do SGI](assets/demo.gif)

---

## O problema

Antes do sistema, o controle da inadimplência era manual:

- Mais de 100 clientes com cobranças vencidas no **Asaas** (plataforma de cobrança), conferidos **um a um** e copiados para uma planilha.
- Cada valor precisava bater com o **contrato de honorários ou com o aditivo mais recente**, guardados em sistemas diferentes (Clicksign, ADVBox, Dropbox, DataJuri). Era a forma de evitar cobrança indevida.
- Havia **divergências** de valor, telefone e cidade, e não existia um lugar para registrar o que foi conferido, por quem e quando.
- O **repasse ao Jurídico** era informal: não havia data do repasse, controle do prazo da notificação extrajudicial nem visão do andamento.

## A solução

Um aplicativo no **AppSheet** com base no **Google Planilhas**, organizado em cinco áreas:

| Área | O que faz |
|---|---|
| **Painel executivo** | Total em aberto, clientes críticos, auditorias confirmadas, valores recuperados, ranking dos maiores débitos e gráficos por prioridade, faixa de atraso e estado |
| **Clientes** | Base única, agrupada por prioridade (Crítica, Alta, Moderada). A ficha de cada cliente traz dados cadastrais, situação financeira, etapa jurídica e auditoria |
| **Financeiro** | Providências pendentes, inadimplência crítica, negociações, acordos e histórico de atendimentos |
| **Jurídico** | Encaminhamentos, prazos vencidos, andamentos e etapas, da notificação até a execução |
| **Auditoria** | Conferência de cada cliente contra o contrato ou aditivo vigente, com fila "a revisar" para as divergências |

## Fluxo de trabalho

```mermaid
flowchart TD
    A[Asaas: cobranças vencidas] --> B[Conferência no contrato<br/>aditivo mais recente primeiro]
    B -->|Confere| C[Situação no SGI<br/>prioridade calculada]
    B -->|Diverge ou não localizado| D[Revisão manual<br/>fila 'A revisar']
    D --> C
    C --> E[Atendimento e negociação<br/>Financeiro]
    E -->|Sem acordo| F[Mensagem extrajudicial<br/>prazo de 5 dias úteis]
    F -->|Prazo vencido| G[Encaminhar ao Jurídico]
    G --> H[Notificação, acordo ou execução<br/>andamentos registrados]
    C -->|Cliente em tratativa direta| I[Em observação<br/>sem cobrança]
```

Regras que valem em todo o fluxo:

- **Só vai ao Jurídico o que foi confirmado.** O botão "Encaminhar ao Jurídico" só aparece quando a notificação extrajudicial foi registrada e o prazo de 5 dias úteis já venceu.
- **Nenhuma cobrança sem conferência.** Divergências ficam registradas com o motivo e passam por revisão manual.
- **Dados do Asaas são só leitura** no aplicativo: ninguém altera valores ou parcelas pela interface.

## Telas

| | |
|---|---|
| ![Painel executivo](assets/screenshots/01-painel-executivo.jpg) **Painel executivo** | ![Clientes por prioridade](assets/screenshots/02-clientes-por-prioridade.jpg) **Clientes por prioridade** |
| ![Ficha do cliente](assets/screenshots/03-ficha-do-cliente.jpg) **Ficha do cliente** | ![Registrar atendimento](assets/screenshots/04-registrar-atendimento.jpg) **Registro de atendimento** |
| ![Área Financeira](assets/screenshots/05-area-financeira.jpg) **Área Financeira** | ![Área Jurídica](assets/screenshots/06-area-juridica.jpg) **Área Jurídica** |
| ![Auditoria](assets/screenshots/07-auditoria.jpg) **Auditoria** | ![Acessos por perfil](assets/screenshots/08-acessos-por-perfil.jpg) **Acessos por perfil** |

Além do aplicativo, a planilha-base tem um painel próprio, com filtros por UF e por responsável:

![Painel na planilha](assets/screenshots/09-planilha-painel.jpg)

## Destaques técnicos

- **Prioridade calculada automaticamente**, a partir dos dias em atraso e da situação: Crítica acima de 180 dias, Alta acima de 90, depois Moderada, Em observação e Regularizada.
- **Providência pendente por cliente**: o sistema aponta a próxima ação. Pode ser prazo da notificação vencido, ação agendada vencida, divergência de auditoria a revisar, encaminhamento sem registro no Jurídico ou contato prioritário pendente.
- **Prazo em dias úteis**: `WORKDAY([Data da notificação], 5)` controla o prazo da notificação extrajudicial.
- **Ações compostas**: "Encaminhar ao Jurídico" marca o repasse no cliente e cria o registro jurídico num único clique.
- **Rastreabilidade**: cada alteração grava quem alterou e quando. Cada atendimento, negociação e andamento fica no histórico do cliente.

Detalhes em [`docs/arquitetura.md`](docs/arquitetura.md) e [`docs/regras-e-automacoes.md`](docs/regras-e-automacoes.md).

## Segurança e LGPD

- **Login Google obrigatório.** Quem não está cadastrado e ativo em "Acessos" não vê nenhum dado.
- **Cinco perfis** (Diretoria, Financeiro, Jurídico, Controladoria e Colaborador), cada um com o que pode ver e alterar. Só a Diretoria libera acessos e exclui registros.
- **Minimização**: só Cidade/UF, sem endereço completo. O CPF/CNPJ aparece mascarado para quem não precisa dele.
- **Planilha-base não compartilhada** com a equipe: o acesso aos dados passa apenas pelo app, com as regras de perfil.
- **Registro das operações de tratamento** (artigo 37, da Lei nº 13.709/2018) e **registro de incidentes** (Resolução CD/ANPD nº 15/2024) mantidos na própria base.

Matriz completa em [`docs/seguranca-e-lgpd.md`](docs/seguranca-e-lgpd.md).

## Ferramentas

- **AppSheet** (Google): aplicativo, regras, ações e painéis
- **Google Planilhas**: base de dados e painel com fórmulas e gráficos
- **Asaas**: origem dos dados de cobrança (consulta)
- **Clicksign, ADVBox, Dropbox, DataJuri**: fontes dos contratos e aditivos usados na conferência
- **Claude (IA da Anthropic)**: apoio na modelagem, nas fórmulas, na conferência dos dados e na documentação

## Estrutura do repositório

```
├── README.md
├── assets/
│   ├── demo.gif                  # fluxo do app
│   └── screenshots/              # telas da cópia de demonstração
├── dados/
│   ├── planilha-modelo-dados-ficticios.xlsx
│   └── csv/                      # as mesmas tabelas em CSV
└── docs/
    ├── arquitetura.md            # tabelas, colunas e fórmulas
    ├── regras-e-automacoes.md    # ações, condições e fluxo
    └── seguranca-e-lgpd.md       # perfis, matriz de acesso e LGPD
```

## Como reproduzir

1. Importe `dados/planilha-modelo-dados-ficticios.xlsx` no Google Planilhas.
2. No Google Planilhas, abra **Extensões → AppSheet → Criar um app**.
3. Adicione as tabelas (Clientes, Auditoria, Atendimentos, Negociacoes, Juridico, Andamentos, Usuarios). Depois recrie as colunas virtuais, as ações e as regras de segurança descritas em `docs/`.
4. Cadastre o seu e-mail na tabela Usuarios com o perfil **Diretoria**.

## Meu papel

Sou o responsável pela verificação dos clientes inadimplentes no setor financeiro do escritório. Neste projeto, eu:

- mapeei o processo real de cobrança e os gargalos (cópia manual do Asaas, divergências entre sistemas, repasse informal ao Jurídico);
- defini as regras de negócio: conferência pelo aditivo mais recente, critérios de prioridade, prazo da notificação, quem pode fazer o quê;
- acompanhei os testes e pedi os ajustes de interface, de segurança por perfil e de adequação à LGPD.

O sistema foi construído com apoio de IA (Claude, da Anthropic), que ajudou nas fórmulas, na estrutura do app e na documentação.

---

*Projeto de portfólio. A versão em produção usa dados reais e não é pública; esta é uma cópia de demonstração com dados fictícios.*
