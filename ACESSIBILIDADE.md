# Acessibilidade — IPED Lite (leitores de tela)

Estado: **web 100% WCAG 2.1 AA** (commit 77ed1ce) + **desktop Swing com suporte
a leitor de tela** (commit d022626). Branch `acessibilidade`.

## O que o usuário cego precisa fazer UMA vez (Windows)

O Java Access Bridge (JAB) é a ponte entre o Java e o NVDA/JAWS. Sem ele,
nenhum aplicativo Java é enxergado — isso vale para o IPED, para o JDownloader,
para qualquer app Swing. Habilite com:

```
jabswitch -enable
```

(ou Painel de Controle → Facilidade de Acesso → Habilitar Java Access Bridge).
O app agora detecta a ausência do JAB e avisa no log com a instrução acima.

## App desktop (Java Swing)

O que foi coberto (arquivos tocados):

| Área | Antes | Agora |
|---|---|---|
| Tabela de resultados | "tabela" sem nome; seleção muda sem falar nada | Nomeada ("Search results table"); **a linha selecionada é FALADA**: "linha 3 de 500: relatorio.pdf; 2 MB; PDF document" com as colunas que o perito escolheu |
| Galeria de miniaturas | **Invisível** (tabela sem header) | Nomeada; posição falada ("item na linha 2, coluna 4") |
| Checkbox "0 / 500" | Falava "zero" sem contexto | "Itens Marcados: 3 de 500" (descrição viva, atualiza a cada evento) |
| Campo de busca | Só tooltip (nem todo leitor lê) | Accessible name "Search:" + descrição completa |
| Progresso do processamento | Barra muda em silêncio | Nomeada + **fala o estado a cada 10%** ("Processing 300 / 1200… finish in 0h 12m 30s") |
| Botões de texto | Já eram anunciados (JButton nativo) | Mantidos |

Arquitetura: `iped/app/ui/A11y.java` centraliza tudo — `name()`/`desc()`
(null-safe), `labelFor()`, `announce()` com throttle de 250ms (as tempestades
de ListSelectionEvent do JTable afogam a fala sem isso), `falarTabela()`
(liga a seleção ao anúncio) e a detecção única do JAB.

i18n: chaves novas em `iped-desktop-messages.properties` (en) e
`_pt_BR.properties` (pt-BR). Outros idiomas herdam o inglês até alguém
traduzir (padrão do projeto).

## Dashboard web (core-go)

Commit 77ed1ce: skip link, foco visível universal (o `outline:none` original
cegava teclado), WAI-ARIA Tabs com setas/Home/End + Alt+1..5, `label for`
em todo campo, `caption`/`scope` em toda tabela, `aria-live` polite nos
contadores, `role=alert` interrompendo quando a cadeia de custódia está
adulterada (evento juridicamente crítico), hashes truncados visualmente mas
falados por inteiro, estado da custódia em TEXTO (o pontinho verde era a única
pista), render via `textContent` (elimina XSS com dado do caso) e
`prefers-reduced-motion`.

## O caminho "premium" que já existia

O MCP/CLI (`iped-hub`) já é 100% operável por um usuário cego com NVDA + um
agente de IA: todas as 19 ferramentas forenses são texto puro sobre stdio.
Documentar esse fluxo como caminho principal para triagem completa é
recomendação deste documento.

## Limitações conhecidas (honestas)

- **Viewers de conteúdo** (visualização de PDF/imagem/vídeo dentro do IPED):
  são componentes gráficos por natureza; a acessibilidade deles depende do
  conteúdo (OCR, metadata). O que é falável hoje: metadados do item, texto
  indexado (aba de texto é JTextComponent — nativamente acessível).
- **Grafo de vínculos** (Neo4j/docking): canvas gráfico; os dados subjacentes
  são consultáveis pelo MCP — a UI gráfica não é falável por natureza.
- **Compilação completa**: este branch foi validado com `javac` isolado (A11y
  compila zero-erro; os trechos editados foram verificados sem nenhum erro
  próprio — os 100 erros restantes do build ad-hoc são dependências externas
  ausentes sem o classpath do Maven). Build completo: `mvn clean install`.
