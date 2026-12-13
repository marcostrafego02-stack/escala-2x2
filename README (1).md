# Minha rotina 2x2

Página de checklist para organizar a rotina em escala 2x2 (2 dias de folga, 2 de plantão), com foco em fazer sites como renda extra e cuidar do Instagram.

É um arquivo HTML único (`index.html`), sem dependências e sem servidor. Funciona no celular e no computador.

## O que a página faz

- **Rotina dia a dia**, de 12/dez/2026 a 31/jan/2027, dividida em ciclos de 4 dias:
  - **1ª folga:** produzir (sites de clientes, exemplo)
  - **2ª folga:** prospectar clientes e planejar o próximo ciclo
  - **Plantão:** descanso, no máximo 20 min de coisa leve
- **Tarefas marcáveis:** cada tarefa tem uma caixinha para marcar como feita. O dia fica riscado quando todas as tarefas dele estão marcadas.
- **Progresso:** porcentagem e barra no topo, com o total de tarefas feitas.
- **Botão "Ir para hoje":** leva direto ao dia atual, que aparece com borda verde.
- **Cronômetro fixo no topo:**
  - **Livre:** conta o tempo pra cima
  - **15, 25 ou 50 min:** timer de foco que apita no fim
  - Continua contando mesmo se a página for fechada e aberta de novo
- **Instagram** incluído em todos os dias de trabalho.
- **Natal (25/dez) e Ano Novo (1º/jan)** são dias livres.
- **Desmarcar tudo:** zera as marcações, pedindo confirmação antes.

## Onde ficam salvos os dados

As marcações e o cronômetro ficam salvos no **navegador** (localStorage), com as chaves:

- `rotina2x2-v1`: tarefas marcadas
- `rotina2x2-timer`: estado do cronômetro

Por isso:

- Funcionam só no mesmo aparelho e navegador em que foram marcados.
- Limpar os dados do navegador apaga as marcações.
- Nada é enviado para nenhum servidor.

## Como mudar as tarefas

Tudo fica no `<script>` no fim do `index.html`:

| O que mudar | Onde |
| --- | --- |
| Data de início | `START = new Date(2026,11,12)` (o mês começa em 0, então 11 = dezembro) |
| Quantos dias mostrar | `DAYS = 51` |
| Tarefas de um dia específico | `ESP`, com o número do dia contado a partir do início (0 = primeiro dia) |
| Tarefas que se repetem no ciclo | `GEN`, na ordem: 1ª folga, 2ª folga, plantão, plantão |
| Tarefas de Instagram | `INSTA` (repetidas) e `INSTA_ESP` (dias específicos) |
| Dias livres | `LIVRE = [13, 20]` |
| Nomes dos ciclos | `NOMES` |

**Atenção:** cada marcação fica salva pela posição da tarefa no dia (ex.: `0-1` = dia 0, 2ª tarefa). Para não bagunçar o que já foi marcado, acrescente tarefas novas **no fim** da lista do dia, e não no meio.

## Como publicar

- **GitHub Pages:** coloque o `index.html` numa pasta dentro de `public/` (ex.: `public/rotina/`). Depois do merge na `main`, a página fica em `.../rotina/`.
- **Qualquer hospedagem:** basta subir o arquivo. Também abre direto do computador, clicando duas vezes no arquivo.

A página tem `noindex`, então não aparece em buscadores. Mesmo assim, qualquer pessoa com o link consegue abrir.
