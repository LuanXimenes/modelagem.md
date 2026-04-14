Parte 6

Entidades
Produto
Categoria
Pedido
ItemPedido
Cliente
Endereço
Pagamento

Definição de Classes

Produto
id
nome
preço
descrição

Métodos:

calcularPreco()
Pedido
id
data
status

Métodos:

calcularTotal()
finalizarPedido()
ItemPedido
quantidade
subtotal
Cliente
nome
telefone

Diagrama UML (texto)
Cliente 1 --- * Pedido
Pedido 1 --- * ItemPedido
ItemPedido * --- 1 Produto
Produto * --- 1 Categoria
Pedido 1 --- 1 Pagamento


Justificativa
Separação clara entre pedido e itens
Reutilização de produtos
Modelo compatível com e-commerce

Parte 10

1. É possível modelar sem ver código?

Sim

2. Importância da modelagem

Entender o sistema
Planejar melhorias
Reduzir erros
Facilitar manutenção

3. Diferença entre sistema real e didático

Sistema Real	Sistema Didático
Imperfeito	Ideal
Evolutivo	Planejado
Com limitações	Controlado
