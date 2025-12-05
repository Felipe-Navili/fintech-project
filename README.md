# FinFlow - Dashboard Financeiro

Um dashboard financeiro responsivo feito com HTML, CSS e Bootstrap. O projeto foi desenvolvido como atividade avaliativa e apresenta uma interface moderna para gerenciar finanças pessoais.

## O que é?

FinFlow é um dashboard que mostra um resumo da situação financeira de um usuário. Tem cards com saldo total, gastos do mês e investimentos. Também inclui um gráfico de gastos por categoria e um histórico de transações recentes.

## Como funciona

A página é totalmente responsiva, então funciona bem em celular, tablet e computador. Usei Bootstrap para fazer o layout e CSS personalizado para deixar com a cara que eu queria.

### Componentes principais:

- **Navbar**: Menu de navegação no topo com logo
- **Cards de saldo**: Mostra saldo total, gastos e investimentos
- **Gráfico de gastos**: Barras de progresso mostrando gastos por categoria
- **Transações recentes**: Lista das últimas movimentações
- **Ações rápidas**: Botões para transferência, pix, recarga e boleto
- **Footer**: Informações da empresa

## Como usar

### Abrir localmente

1. Clone o repositório
2. Abra o arquivo `index.html` em qualquer navegador
3. Pronto! Não precisa de nada mais

```bash
git clone 
cd fintech-project
```

### Requisitos

- Um navegador moderno (Chrome, Firefox, Safari, Edge)
- Conexão com internet (para carregar Bootstrap e Font Awesome)

## Estrutura do projeto

```
fintech-project/
├── index.html      # Página principal
├── style.css       # Estilos personalizados
└── README.md       # Este arquivo
```

## Tecnologias usadas

- **HTML5**: Estrutura da página
- **CSS3**: Estilos e animações
- **Bootstrap 5**: Framework para layout responsivo
- **Font Awesome 6**: Ícones

## Design

A paleta de cores é simples:
- Azul para elementos principais
- Verde para valores positivos
- Vermelho para gastos
- Cinza para textos secundários

Usei gradientes e sombras para deixar mais moderno. As transições são suaves e tem algumas animações legais quando você passa o mouse.

## Responsividade

A página se adapta para diferentes tamanhos de tela:
- **Desktop**: Layout completo com 3 colunas
- **Tablet**: Layout com 2 colunas
- **Mobile**: Coluna única com navegação otimizada

## Dados

Todos os dados que aparecem na página são estáticos, só para demonstração. É um exemplo de como ficaria com dados reais.

## Melhorias futuras

Se eu tivesse mais tempo, gostaria de:
- Conectar com uma API real de dados financeiros
- Adicionar gráficos interativos
- Fazer login de usuário
- Salvar dados no navegador
- Modo escuro

## Notas

- Não precisa de servidor, funciona direto no navegador
- Compatível com todos os navegadores modernos
- Usa CDN para carregar as dependências