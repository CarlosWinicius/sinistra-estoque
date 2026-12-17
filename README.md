# Sinistra · Estoque da Atlética

Protótipo front-end da AAAMAPE (Medicina · UFPE/CAA), com estado apenas em memória. Não há backend, banco de dados ou persistência real. Compradores, contatos e identificadores de pagamento são exemplos fictícios.

## Conteúdo

- Inventário oficial 2026: 166 peças; 123 precificadas e 43 aguardando a Diretoria.
- Perfis demonstrativos de Operacional, Coordenação e Diretoria.
- Estoque por variação, reservas, pedidos, pagamentos em etapas, trava visual de retirada, entradas e saídas justificadas.
- Fechamento valorado, exportação CSV, auditoria e três casos da rotina Sinistra.
- Layout responsivo com navegação compacta para celular.

## Desenvolvimento

```sh
npm ci
npm run dev
```

Verificações locais:

```sh
npm run typecheck
npm run build
```

O projeto usa `base: './'` para funcionar sob o caminho do projeto no GitHub Pages.
