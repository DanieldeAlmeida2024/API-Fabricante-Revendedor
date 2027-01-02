# Versionamento — API Fabricante ↔ Revendedor

## FR-MAIN 1.3.3 · 02/01/2027 — respostas incompletas do catálogo

- Dell e Fujioka distinguem falha de leitura de uma resposta legada de produto ausente. A consulta por ID continua aceitando `null` e `[]`.
- A listagem da Fujioka passa a rejeitar itens nulos, como já fazia o Dell. Os casos FR-D04 e FR-F04 usam um servidor HTTP local.

## FR-MAIN 1.3.2 · 10/12/2026 — runtime das ações do CI

- Checkout 7.0.1, setup-java 6.3.0 e setup-python 7.1.0 executam com Node.js 24 no GitHub Actions.
- A matriz continua compilando, testando e empacotando os três WARs com Temurin 17 e cache Maven por módulo. As anotações do compilador Java continuam habilitadas. As verificações documentais e da JSP continuam em Python 3.12.

## FR-MAIN 1.3.1 · 01/12/2026 — listagem do catálogo Dell

- O cliente Dell aceita `[]` como catálogo vazio e propaga `IOException` quando o corpo da resposta não representa uma lista de produtos.
- O caso FR-D03 cobre os dois resultados por HTTP local. A consulta por ID continua seguindo seu próprio contrato.

## FR-MAIN 1.3.0 · 14/11/2026 — Dell/Fujioka sobre main atual

- Integra as correções de clientes HTTP propostas nos PRs antigos #3/#4 **apenas** nos módulos Dell e Fujioka.
- Mantém sem regressão o catálogo ProdutosAPI da `main`, incluindo DTO/Servlet atuais, conexões SQLite por operação e testes JUnit5.
- Dell: JSON via Gson; HTTP não-2xx não pode gerar retorno de sucesso.
- Fujioka: valida status e formato JSON; falhas retornam 502/503; dados do catálogo são escapados em JSP antes de chegar ao DOM e ao JavaScript.
- CI: matriz Maven dos três WARs, regressões de catálogo, testes JUnit HTTP local e validação estática da JSP e de `.env` rastreado.
- Documentação independente para o fluxo Fujioka, cenários de teste e UML.

**Pendente:** Tomcat/Jasper em execução, integração HTTP entre os três serviços, autenticação por usuário e revendedor, URL dinâmica de serviço, TLS e testes dinâmicos de segurança. Não representa produto pronto para produção.

## Proveniência

Os PRs antigos são encadeados e não podem ser mesclados diretamente sem conflitos e risco de sobrescrever código mais novo. Este PR reaplica **somente** os arquivos específicos ainda faltantes no HEAD. Nenhuma reescrita de histórico ou migração de banco é feita.
