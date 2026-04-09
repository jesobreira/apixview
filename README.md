# Visualizador APIX (APIX001 / APIX002)

Visualizador local (HTML único, sem dependências) para arquivos XML do Pix nos formatos **APIX001** (envio periódico) e **APIX002** (envio sob demanda).

Permite abrir/colar o XML e visualizar os dados de forma estruturada, com interpretação dos códigos do Banco Central.

---

## Funcionalidades

* Suporte a:

  * APIX001 (layout estruturado completo)
  * APIX002 (interpretação genérica + códigos conhecidos)
* Decodificação automática de campos:

  * Tipo de envio
  * Finalidade de transações
  * Detalhamento de transações
  * Devoluções
  * Bloqueios cautelares
  * Fonte de receita
  * Tipo de pagador
  * Campos adicionais do APIX002 (fraude, canal, mecanismo, etc.)
* Tabelas organizadas por seção
* Resumo automático (APIX001)
* 100% offline (nenhuma chamada externa)

---

## Como usar

1. Acesse ou baixe e abra o arquivo `index.html`

2. Abra no navegador (Chrome, Firefox, etc.)

3. Use uma das opções:

   * Clique em "Escolher arquivo" e selecione o XML
   * Cole o XML diretamente no textarea

4. Clique em **Interpretar XML**

---

## Estrutura suportada

### APIX001

* Totalmente interpretado
* Seções suportadas:

  * Transações
  * Devoluções
  * Bloqueios cautelares
  * Receitas
  * Tempos (SPI / DICT)
  * Consultas DICT
  * Disponibilidade
  * Autorizações

### APIX002

* Interpretador genérico
* Agrupa automaticamente estruturas repetidas em tabelas
* Interpreta campos conhecidos quando possível
* Mostra estrutura mesmo para layouts não padronizados

Observação: o formato do APIX002 pode variar conforme a requisição do Banco Central.

---

## Segurança

* Nenhum dado é enviado para servidor
* Tudo roda localmente no navegador

---

## Limitações

* APIX002 não possui layout fixo → interpretação pode variar
* Campos desconhecidos são exibidos sem descrição
* Não valida schema XSD
* Não faz auditoria de consistência dos dados

## Licença

WTFPL.
