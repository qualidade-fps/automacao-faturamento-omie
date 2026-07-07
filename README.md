# Documentação — Automação de Faturamento (Omie)

Script em Google Apps Script que atualiza contratos na Omie a partir da planilha de faturamento.
Função principal: **`importar_layout`**.

> 📍 **Onde fica o código-fonte:** na planilha, menu **Extensões → Apps Script**. Abra o editor e execute a função principal **`importar_layout`**.

---

## Abas utilizadas

| Aba | Papel |
|-----|-------|
| `Automação Faturamento` | Configuração. A célula **B7** guarda a linha onde a execução deve começar/continuar. |
| `Faturamento` | Dados de entrada. Cada linha = um serviço de um contrato. |
| `LogsAutomacaoFaturamento` | Registro de erros e paradas. |

> 📸 **Print:** aba `Automação Faturamento` com a célula **B7** destacada.
>
> ![Aba Automação Faturamento — célula B7](imagens/1.png)

---

## Colunas lidas da aba Faturamento

| Coluna | Índice | Conteúdo |
|--------|--------|----------|
| C | 2 | CNPJ do cliente |
| D | 3 | Número do contrato (`cNumCtr`) |
| AR | 43 | Quantidade do serviço |
| AV | 47 | Descrição completa do serviço |

Só entram no processamento as linhas com **CNPJ (C)** e **ID (D)** preenchidos.

> 📸 **Print:** trecho da aba `Faturamento` mostrando as colunas C, D, AR e AV.
>
> ![Aba Faturamento — colunas C, D, AR, AV](imagens/2.png)

---

## Fluxo geral

1. Lê a linha inicial em **B7**. O default no código é **2**, mas na prática começa-se sempre em **6**, por causa dos cabeçalhos da aba.
2. Carrega os dados de `A{linha}:BL` e descarta linhas sem CNPJ/ID.
3. Percorre as linhas **agrupando por contrato** (mesmo CNPJ + mesmo ID em linhas seguidas).
4. Para cada contrato: busca na Omie, ajusta os itens e envia **uma única atualização** com todos os serviços daquele contrato.
5. A cada passo grava em **B7** a próxima linha — permitindo retomar de onde parou.

> ⚠️ **Atenção:** o **B7 precisa ser gravado a cada atualização**. O Google Sheets tem **timeout de 30 minutos**; se a linha não for salva a cada atualização, quando o tempo estourar não há como saber em que linha a execução parou.

---

## Passo a passo do `importar_layout`

**1. Início do contrato (`contador === 0`)**
- Se o CNPJ+ID for o mesmo já consultado antes, pula sem chamar a API de novo.
- Caso contrário, busca o contrato com `getContratosOmie` (usa cache por CNPJ).
- Se não encontrar → grava erro no log e segue para a próxima linha.

**2. Ajuste dos itens do contrato**
Para cada item de `itensContrato`:
- Se a descrição do serviço (coluna **AV**) bater com `descrCompleta`, atualiza a **quantidade** (`quant`) com o valor da coluna **AR**.
- Em **todos** os itens, define:
  - `itemOutrasInf.nTipoItVigFinal = 2`
  - `itemOutrasInf.dItVigFinal = null`

  (ou seja, remove a data de vigência final dos itens).

**3. Fecha o grupo e envia**
- Se a **próxima linha** for o mesmo contrato → apenas incrementa o contador e continua acumulando.
- Se for outro contrato (ou acabou) → chama `postContratoOmie(contrato)`:
  - Sucesso → registra no Logger e avança **B7**.
  - Erro com **"API bloqueada"** → grava no log e **para a execução** (`break`), mantendo a posição em **B7** para retomar depois.

> 📸 **Print:** exemplo de linha no log `LogsAutomacaoFaturamento` (contrato não encontrado ou API bloqueada).
>
> ![Log LogsAutomacaoFaturamento](imagens/3.png)

---

## Mecanismos importantes

- **Retomada (B7):** a linha atual é salva o tempo todo. Se der erro ou timeout, basta rodar de novo que continua do ponto certo.
- **Cache por CNPJ (`cacheCnpj`):** contratos do mesmo CNPJ são buscados **uma única vez** e reaproveitados.
- **Controle de contrato repetido (`ultimoCnpjFalhou` / `ultimoIdFalhou`):** usa o **CNPJ + ID** para não consultar o mesmo contrato duas vezes quando ele aparece em várias linhas seguidas.
- **Agrupamento por contrato:** vários serviços do mesmo contrato viram **um único** POST para a Omie.
- **Parada por bloqueio de API:** interrompe com segurança quando a Omie bloqueia as chamadas.

> ⚠️ **Observação:** o log de sucesso na planilha está **comentado**. Hoje só chegam à aba de logs os **erros** (contrato não encontrado / API bloqueada); os sucessos aparecem apenas no Logger de execução do Apps Script.

---

## Funções auxiliares usadas

| Função | Para que serve |
|--------|----------------|
| `getContratosOmie(cnpj, id, cache)` | Busca os contratos do CNPJ na Omie. Tem cache e **3 tentativas** com espera em caso de erro **429**. |
| `postContratoOmie(contrato)` | Envia a atualização (`AlterarContrato`) e trata erro de HTTP, JSON e fault da Omie. |
