# Transparência de Tributos – Combustíveis

Site estático (GitHub Pages) que gera todo mês o XML `TransparenciaTributos` a partir do PDF
"Carga tributária estadual" da [Fecombustíveis](https://www.fecombustiveis.org.br/tributacao).

**Site:** https://imextecnologia.github.io/tributacao/ · **Gerador do XML:** https://imextecnologia.github.io/tributacao/gerar.html · **Tributos por estado:** https://imextecnologia.github.io/tributacao/tributos.html

## Como funciona

1. **Busca do PDF** – a cada 8 horas um workflow procura o PDF novo na página da Fecombustíveis, salva em `pdf/`
   e já gera o XML do mês em `xml/` (veja [Busca automática do PDF](#busca-automática-do-pdf)).
2. **Leitura com IA** – o site envia o PDF ao Google Gemini, que devolve os valores por combustível e UF.
3. **Comparação** – os valores são comparados com o XML do mês anterior (em `xml/`) e o que mudou fica destacado.
4. **Geração** – para cada combustível que mudou, o bloco antigo termina no dia anterior (ex.: 30/09/2026) e é criado
   um bloco novo (ex.: 01/10/2026 até 01/01/2050). Combustíveis sem mudança ficam como estão.
   Também é possível baixar uma planilha Excel com os valores.

Tudo roda no navegador; não há servidor próprio.

## Uso mensal

1. Quando o PDF novo sair, a busca automática o coloca em `pdf/` e publica o site
   (ou rode na hora em *Actions → Buscar PDF da Fecombustíveis → Run workflow*).
2. Abra o site. No **Passo 1** o PDF mais recente já vem selecionado, com o XML do mês anterior como base
   e o início da vigência preenchido pelo mês do PDF.
3. Clique em **Extrair valores do PDF com IA**.
4. **Passo 2** – revise cada aba:
   - amarelo = mudou em relação ao XML base (o valor antigo aparece embaixo);
   - borda vermelha = conta não fecha (PMPF × alíquota ≠ ICMS, ou PMPF × 9,25% ≠ PIS/COFINS no GNV).

   Os valores podem ser corrigidos direto na tabela. Ajuste a *MensagemPadrao* se o decreto mudou.
5. **Passo 3** – *Gerar XML* e *Baixar XML* (e *Baixar Excel*, se quiser).
6. Salve o XML em `xml/` com o nome `TransparenciaTributos_AAAAMMDD.xml` (ex.: `TransparenciaTributos_20261101.xml`),
   faça commit e push.

O site evita chamar a IA sem necessidade:

- se o XML do mês do PDF já está em `xml/`, ele é carregado direto (comparado com o mês anterior);
- o resultado da IA fica salvo no navegador, então atualizar a página não chama a IA de novo.

Para usar outros arquivos, abra **Enviar arquivos manualmente** no Passo 1 (escolha o PDF/XML ou cole o XML).
Se a IA estiver indisponível, use **Preencher a partir do XML (edição manual)** e digite os valores olhando o PDF.

## Página de tributos por estado

`tributos.html` mostra a tributação dos combustíveis no formato da [página da Fecombustíveis](https://www.fecombustiveis.org.br/tributacao/tributos):

- **Referência** (ex.: 01 Outubro de 2026), tirada da data do XML mais recente de `xml/`, com link para o PDF do mesmo mês;
- **resumo** com o quadro oficial de tributação (%) da Fecombustíveis para gasolina, diesel, etanol e GNV;
- **tabelas por estado** de Gasolina C, Gasolina Premium, Diesel S-500, Diesel S-10, Etanol hidratado e GNV.

Ela se atualiza sozinha: basta colocar o XML do mês novo em `xml/`.

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `gerar.html` | Gerador do XML |
| `index.html` | Redireciona a raiz do site para `tributos.html` |
| `tributos.html` | Tabela pública de tributos por estado, montada a partir do XML mais recente de `xml/` |
| `site.css`, `tema.js` | Estilo e seletor de tema (claro/escuro/sistema) compartilhados pelas páginas |
| `pdf/` | PDFs da Fecombustíveis (baixados pela busca automática) |
| `xml/` | XMLs `TransparenciaTributos` de cada mês |
| `exemplos/` | PDF de outubro/2026 e o XML gerado a partir dele, para conferência |
| `scripts/buscar-pdf.js` | Procura e baixa o PDF novo da Fecombustíveis |
| `scripts/gerar-xml.js` | Gera o XML do PDF novo na busca automática (mesma IA e regras do site) |
| `scripts/buscar-painel.js` | Lê o quadro oficial de tributação (%) da página da Fecombustíveis e grava `painel.json` |
| `scripts/embutir-recursos.js` | No deploy, embute `site.css`, `tema.js` e o logo do rodapé nas páginas |
| `scripts/gerar-arquivos.js` | Gera `arquivos.json`, a lista de arquivos de `pdf/` e `xml/` que o site lê |
| `.github/workflows/pages.yml` | Publica o site a cada push na `main` |
| `.github/workflows/buscar-pdf.yml` | Roda a busca do PDF e do quadro de tributação a cada 8 horas |

## Configuração (uma vez)

### Chave do Gemini

1. Crie a chave grátis em [aistudio.google.com/apikey](https://aistudio.google.com/apikey) (conta Google, sem cartão).
2. No GitHub: **Settings → Secrets and variables → Actions → New repository secret**, nome `GEMINI_API_KEY`.
3. Rode o workflow de publicação de novo (*Actions → Publicar no GitHub Pages → Run workflow*).

> **Atenção:** a chave é gravada no `gerar.html` publicado e fica visível no código-fonte do site.
> Restrinja-a em [console.cloud.google.com/apis/credentials](https://console.cloud.google.com/apis/credentials):
> *Referenciadores HTTP* = `https://imextecnologia.github.io/*` e *Restrições de API* = Generative Language API.

- O site tenta os modelos `gemini-flash-latest`, `gemini-flash-lite-latest`, `gemini-2.5-flash` e `gemini-2.5-flash-lite`, nessa ordem.
- O plano gratuito tem limite por minuto/dia — de sobra para uso mensal. Erro 429 = aguarde um minuto.
- No plano gratuito o Google pode usar o conteúdo enviado para melhorar seus produtos; só o PDF público da Fecombustíveis é enviado.

### GitHub Pages

**Settings → Pages → Build and deployment → Source: GitHub Actions.**

A cada push na `main`, o workflow `pages.yml` gera a lista de arquivos, grava a chave no `gerar.html` e publica o site.

### Busca automática do PDF

O workflow `buscar-pdf.yml` roda às 00:00, 08:00 e 16:00 UTC (21:00, 05:00 e 13:00 em Brasília):

1. lê https://www.fecombustiveis.org.br/tributacao e pega o link do PDF "Carga tributária estadual" mais recente
   (pela data do nome, ex.: "10 OUTUBRO 2026" vem antes de "01 OUTUBRO 2026");
2. se a página falhar, tenta o link no padrão do mês atual e do próximo;
3. se o arquivo ainda não está em `pdf/`, salva com o mesmo nome do link;
4. gera o XML do PDF novo com `scripts/gerar-xml.js` (mesma IA e regras do site): a base é o XML mais recente
   anterior à data do PDF, os combustíveis que mudaram ganham bloco novo a partir dessa data e o bloco antigo termina
   no dia anterior. O resultado vai para `xml/TransparenciaTributos_AAAAMMDD.xml`. Se a IA falhar ou algum valor
   não fechar a conta, o XML **não** é gravado (gere e revise no site) e as execuções seguintes tentam de novo;
5. relê o quadro oficial de tributação da mesma página; se os percentuais mudaram, atualiza `painel.json`;
6. se algo mudou, faz commit, publica o site e avisa por e-mail e no Discord com o resumo do que mudou.

A MensagemPadrao é copiada do XML base. Se ela cita um período que já venceu (ex.: decreto até 09/10/2026),
o aviso pede para revisá-la no site.

Para testar a geração sem gravar nada: *Actions → Buscar PDF… → Run workflow* com **Só testar a geração do XML**
marcado. O log mostra o resumo e a diferença para o XML que já está em `xml/`.

Secrets usados: `GEMINI_API_KEY` (XML), `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_TO` (e-mail) e
`DISCORD_BOT_TOKEN`, `DISCORD_CHANNEL_ID` (Discord). Sem os de aviso, o workflow segue e só mostra um alerta.

## Desenvolvimento local

No VS Code, abra **Run and Debug** (Ctrl+Shift+D) e escolha **Edge (localhost:5500)** ou **Chrome (localhost:5500)**.
A tarefa gera o `arquivos.json`, sobe um servidor em `http://localhost:5500` (via `npx http-server`) e abre o navegador
com o debugger conectado. Localmente não há chave do Gemini — use a edição manual ou um XML já existente em `xml/`.

Sem o VS Code:

```bash
node scripts/gerar-arquivos.js
npx http-server -p 5500 -c-1
```

## Mapeamento de produtos (códigos ANP)

| Produto | codigoANP |
|---|---|
| Gasolina C | 320102001, 320102002 |
| Gasolina Premium | 320102003, 320102005 |
| Etanol hidratado | 810101001, 810101002, 810101003 |
| Diesel S-500 | 820101012, 820101013 |
| Diesel S-10 | 820101033, 820101034 |
| GNV | 220101005, 220101006 |

Para incluir outro produto, edite a constante `PRODUTOS` em `gerar.html`. Combustíveis com códigos não mapeados
são mantidos no XML sem alteração.
