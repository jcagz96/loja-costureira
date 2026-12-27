# Linha & Ponto — Loja online de costura artesanal

Website de uma loja online de costureira, feito à mão e à medida.

## Produtos

- **Cortinados em onda** — vendidos ao metro, com calculadora de medidas
  (o tecido necessário é o dobro da largura da calha, para o efeito de onda)
  e opção de forro blackout.
- **Almofadas quadradas 90×90 cm** — seis padrões à escolha, com
  pré-visualização, capa lavável com fecho invisível e enchimento opcional.
- **Vestidos de criança** — tamanhos 2 e 3 anos, quatro padrões à escolha.

Inclui carrinho de compras, portes grátis acima de 75 € e formulário de
encomenda (confirmação e pagamento combinados depois por email).

## Como correr

É um site estático, sem dependências. Basta abrir o `index.html` no browser,
ou servir a pasta com qualquer servidor simples:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Estrutura

- `index.html` — página completa (HTML, CSS e JavaScript no mesmo ficheiro).
  Os produtos, preços e padrões estão definidos no início do `<script>`
  (`TECIDOS`, `PADROES_ALMOFADA`, `TAMANHOS`, `PADROES_VESTIDO`), por isso é
  fácil ajustar preços ou acrescentar padrões.

## Próximos passos possíveis

- Fotografias reais das peças e dos tecidos.
- Pagamentos online (MB WAY / cartão) e envio automático de emails.
- Área de encomendas especiais e arranjos.
