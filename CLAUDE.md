# Stock de Implantes · Dentalsaúde

Instruções para o Claude Code trabalhar nesta app, no Mac ou numa sessão na cloud.
Atenção: este repositório é público e é servido pelo GitHub Pages. Nada de chaves secretas, palavras-passe ou dados de doentes aqui.

## O que é
App web (uma só página, sem build) para gerir o stock de implantes e material protético das duas clínicas: **Paredes** e **Póvoa de Lanhoso**.
Publicada em https://carlosarsilva76.github.io/implantes/ — o que entra no ramo `main` fica online em 1–2 minutos.

## Com quem falas
O dono (Carlos) não é programador. Responder em português de Portugal, explicar em linguagem simples, sem jargão.
Antes de enviar (push) para o `main`, mostrar o que muda e pedir OK: enviar = publicar para a equipa.

## Ficheiros
- `index.html` — a app inteira (HTML + CSS + JS num só ficheiro). Login com email/palavra-passe (Supabase Auth).
- `reconciliacao_DIO.html` — ferramenta antiga de reconciliação com a listagem DIO (usa as tabelas antigas `produtos`/`stock`; não mexer sem pedido).
- `manifest.json` + `icon-*.png`, `apple-touch-icon.png`, `favicon-32.png` — ícone da app (foto escolhida pelo Carlos; usar sem alterações).

## Supabase (partilhado com outras apps da Dentalsaúde)
- Tabelas desta app: `imp_produtos`, `imp_variantes` (stock por clínica: `qtd_paredes`, `qtd_povoa`), `imp_movimentos`, `imp_categorias`, `imp_desejos`; bucket de fotos `produtos`.
- Lotes (desde 18/12/2026, SQL em `Stock_implantes/18_12_2026/` fora do repo): `imp_variantes.gtin` (código (01) da caixa), `imp_movimentos.lote`, `imp_lotes` (qtd por variante+lote+clínica `paredes`/`povoa`; o total continua em `imp_variantes`, o que não tem lote é «sem lote»), `imp_colocacoes` (lote → doente pelo ID SMD, sem nome). Se estas tabelas faltarem a app esconde as funções de lotes.
- Leitura da caixa: etiqueta GS1 DataMatrix lida com `zxing-wasm` (jsdelivr); (01) GTIN, (10) lote, (17) validade. Por foto procura o código em bocados ampliados (é pequeno na etiqueta).
- Funções: `ler-fatura-implantes` (lê faturas com IA), `enviar-relatorio` (emails de encomenda e relatório).
- A chave no `index.html` é a pública (publishable); é normal estar lá.
- **Nunca** alterar a estrutura da base de dados, nem tabelas de outras apps (`stk_*` da Stock Clínicas, tabelas da App de faturação, `stock`/`movimentos` antigas). Alterações de SQL: escrever o script e pedir ao Carlos para o correr no painel do Supabase.

## Aspeto
- Pensada para telemóvel; coluna central de 560px em ecrãs largos.
- Cores (tiradas da foto do ícone): azul-noite `#111A2E`/`#1B2B4E` (cabeçalho, entrada), azul-real `#2B5BC8` (principal), ciano `#2F9CBA` (apoio). Vermelho/amarelo/verde só para avisos de stock e validade.
- Letras: Fraunces (títulos) e Outfit (texto).

## Como testar sem mexer nos dados reais
Não há dados de teste no Supabase. Para ver o layout: copiar `index.html` para uma pasta temporária, trocar
`import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';` por um cliente falso com dados fictícios, e servir com `python3 -m http.server`. Nunca carregar em botões que gravem dados na app real.

## Depois de cada alteração publicada
Abrir o site com `?v=<data>` para fugir à cache e confirmar que abre sem erros na consola. Quem tem a app no ecrã do telemóvel só precisa de a fechar e voltar a abrir.
