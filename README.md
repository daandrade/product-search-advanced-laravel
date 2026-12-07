# 🔍 Sistema de Busca Avançada com Laravel, Livewire e TailwindCSS

Este projeto implementa um sistema robusto de busca combinada de produtos utilizando **Laravel 12**, **Livewire 3**, **TailwindCSS** e **Vite**. É uma solução moderna e elegante para filtragem de dados dinâmicos, com foco em performance, UX e boas práticas.

---

## 🚀 Tecnologias Utilizadas

- [Laravel 12](https://laravel.com/)
- [Livewire 3](https://livewire.laravel.com/)
- [TailwindCSS](https://tailwindcss.com/)
- [Vite](https://vitejs.dev/)
- [Sail (Docker nativo do Laravel)](https://laravel.com/docs/12.x/sail)
- PHPUnit para testes automatizados

---

## ⚙️ Funcionalidades

- 🔍 Filtro por nome do produto (suporta múltiplas palavras)
- 🧠 Filtro combinável por categorias e marcas (multi-select)
- 🧼 Reset de filtros com botão dedicado
- 📄 Paginação integrada com Livewire
- 💡 UX responsiva com layout limpo e elegante em TailwindCSS
- ✅ Testes automatizados de comportamento da busca e filtros

---

## 🧠 Arquitetura

A aplicação é intencionalmente simples: um único componente Livewire concentra o estado da busca e a montagem da consulta, enquanto o Eloquent resolve a persistência. Não há API separada nem JavaScript próprio — o Livewire faz a ponte entre a view Blade e o servidor.

```mermaid
flowchart LR
    User[Usuário] --> View[Blade + TailwindCSS<br/>livewire/product-search.blade.php]
    View -->|wire:model| Livewire[Livewire 3<br/>ProductSearch]
    Livewire -->|queryString| URL[URL sincronizada<br/>?search= · categories= · brands= · page=]
    Livewire -->|Product::with| Eloquent[Eloquent<br/>Product · Category · Brand]
    Eloquent --> DB[(MySQL<br/>via Sail)]
    Livewire -->|paginate 10| View
```

### Fluxo de uma busca

1. O usuário digita no campo de busca ou marca categorias e marcas na view (`resources/views/livewire/product-search.blade.php`).
2. O Livewire atualiza as propriedades públicas do componente (`$search`, `$selectedCategories`, `$selectedBrands`) sem recarregar a página.
3. A cada mudança, `updated()` chama `resetPage()`, para o resultado voltar sempre à primeira página.
4. O método `render()` monta a consulta no Eloquent, aplica os filtros ativos e pagina o resultado (10 itens por página).
5. A view recebe `products`, `categories` e `brands` e renderiza a lista com a paginação do Livewire.

### Como os filtros são montados

Trecho real de `app/Livewire/ProductSearch.php`:

```php
$query = Product::with(['category', 'brand']);

if (! empty($this->search)) {
    $terms = explode(' ', $this->search);

    foreach ($terms as $term) {
        $query->where(function ($query) use ($term) {
            $query->where('name', 'like', '%'.$term.'%')
                ->orWhere('name', 'like', '%'.$term.'%');
        });
    }
}

if (! empty($this->selectedCategories)) {
    $query->whereIn('category_id', $this->selectedCategories);
}

if (! empty($this->selectedBrands)) {
    $query->whereIn('brand_id', $this->selectedBrands);
}

$products = $query->paginate(10);
```

Detalhes que importam:

- **Busca por palavras**: o texto é dividido por espaços e cada palavra vira um `LIKE` sobre `name`, combinado com `AND` entre as palavras. "notebook gamer" só retorna produtos cujo nome contenha as duas palavras.
- **Filtros combináveis**: categoria e marca usam `whereIn`, então vários valores podem ser selecionados ao mesmo tempo e se somam aos demais filtros.
- **Eager loading**: `with(['category', 'brand'])` carrega os relacionamentos de uma só vez e evita o problema de N+1 ao exibir a lista.
- **Limpeza de filtros**: `resetFilters()` zera `search`, `selectedCategories` e `selectedBrands` e volta para a primeira página.

### Decisões de design

| Decisão | Por quê | Prós | Contras / limites |
| --- | --- | --- | --- |
| **Livewire 3 em vez de API REST + SPA** | A busca é uma interação de UI simples, sem necessidade de API pública ou de um frontend separado | Menos código e menos peças móveis: estado e renderização ficam no servidor, em PHP; sem build de SPA nem endpoints extras | Cada interação faz uma requisição ao servidor; para volumes muito grandes de tráfego, uma API com cache ou busca full-text dedicada escalaria melhor |
| **`$queryString` para sincronizar os filtros com a URL** | O estado da busca vive na URL (`search`, `selectedCategories`, `selectedBrands`, `page`), com os valores padrão omitidos (`except`) | A busca pode ser compartilhada por link, recarregada sem perder os filtros e navegada com voltar/avançar do navegador | A URL cresce com muitos filtros selecionados; filtros mais complexos (faixas, por exemplo) precisariam de serialização própria |
| **`WithPagination` do Livewire** | Paginação reativa sem escrever lógica própria de página | `resetPage()` automático ao mudar qualquer filtro (via `updated()`), e os links de paginação preservam o estado da busca | A paginação é por `offset/limit` (`paginate(10)`); em bases muito grandes, paginação por cursor seria mais eficiente |
| **Filtros em `LIKE` sobre `name`** | Simples e suficiente para o volume de dados do projeto | Sem dependência externa, fácil de testar e de entender | `LIKE '%termo%'` não usa índice e não entende sinônimos nem relevância; para catálogos grandes, o ideal seria full-text (MySQL FULLTEXT, Meilisearch ou similar) |
| **Eager loading com `with()`** | A lista exibe a categoria e a marca de cada produto | Evita o N+1: os relacionamentos vêm em poucas queries, em vez de uma por produto | `Category::all()` e `Brand::all()` carregam todas as categorias e marcas a cada renderização; com milhares de registros, seria melhor paginar ou cachear essas listas |

> **Observação:** a versão atual implementa filtros por **nome, categoria e marca**, além de paginação. Filtro por faixa de preço e ordenação por colunas ainda não existem no código — estão listados em [Melhorias Futuras](#-melhorias-futuras).

---

## 📦 Instalação

### Pré-requisitos

- Docker Desktop instalado e em execução
- PHP 8.2+ (caso rode sem Sail)
- Composer
- Node.js e NPM

### Passos

```bash
# Clone o repositório
git clone https://github.com/daandrade/product-search-advanced-laravel.git
cd product-search-advanced-laravel

# Instale as dependências do PHP
composer install

# Copie o arquivo de ambiente
cp .env.example .env

# Suba os containers com o Laravel Sail
./vendor/bin/sail up -d

# Gere a chave da aplicação
./vendor/bin/sail artisan key:generate

# Rode as migrations e popule o banco com dados de exemplo
./vendor/bin/sail artisan migrate --seed

# Instale as dependências do frontend e compile os assets
npm install
npm run dev
```

Acesse a aplicação em [http://localhost](http://localhost).

---

## 📁 Estrutura do Projeto

```text
app/
├── Livewire/
│   └── ProductSearch.php          # Componente Livewire: estado, filtros, paginação e query
├── Models/
│   ├── Product.php                # Produto, com relações belongsTo de Category e Brand
│   ├── Category.php               # Categoria
│   └── Brand.php                  # Marca
database/
├── factories/                     # Factories de produtos, categorias e marcas (dados de exemplo)
├── migrations/                    # Tabelas products, categories e brands
└── seeders/                       # Seeders que populam o banco com dados de exemplo
resources/views/
├── livewire/
│   └── product-search.blade.php   # Interface reativa da busca (Blade + TailwindCSS)
└── welcome.blade.php              # Página inicial, que incorpora o componente com <livewire:product-search />
routes/
└── web.php                        # Rota `/` exibindo a view `welcome`
tests/
└── Feature/
    └── ProductSearchTest.php      # Testes de comportamento do componente Livewire
```

| Caminho | Papel no projeto |
| --- | --- |
| `app/Livewire/ProductSearch.php` | Coração da funcionalidade: guarda o estado dos filtros (`$search`, `$selectedCategories`, `$selectedBrands`, `$page`), sincroniza com a URL via `$queryString`, reseta a página em `updated()` e monta a consulta Eloquent em `render()` |
| `app/Models/Product.php` | Modelo Eloquent do produto, com os relacionamentos `brand()` e `category()` (`belongsTo`) usados pelo eager loading |
| `resources/views/livewire/product-search.blade.php` | Interface da busca: campo de texto, multi-selects de categoria e marca, botão de limpar filtros, lista de produtos e paginação |
| `resources/views/welcome.blade.php` | Página inicial da aplicação, que incorpora o componente de busca |
| `routes/web.php` | Uma única rota: `GET /` retornando a view `welcome` |
| `database/factories` e `database/seeders` | Geram dados de exemplo (produtos, categorias e marcas) para testar a busca |
| `tests/Feature/ProductSearchTest.php` | Testes automatizados do comportamento da busca e dos filtros |

---

## 🧪 Testes

Os testes usam o helper `Livewire::test()` e cobrem o comportamento do componente de ponta a ponta, sem tocar na interface:

| Teste | O que verifica |
| --- | --- |
| `test_component_can_render` | `GET /` retorna 200 e o componente `product-search` está presente na página |
| `test_can_filter_by_name` | Buscar por "Notebook Gamer" exibe esse produto e não exibe "Cadeira Gamer" |
| `test_can_filter_by_category` | Filtrar por uma categoria exibe só os produtos dela |
| `test_can_filter_by_brand` | Filtrar por uma marca exibe só os produtos dela |
| `test_can_clear_filters` | Após filtrar e clicar em limpar, os filtros voltam vazios e todos os produtos reaparecem |

Para rodar a suíte:

```bash
./vendor/bin/sail artisan test
# ou, sem Sail:
php artisan test
```

---

## 🧠 Conceitos Aplicados

- ✅ **Filtros Múltiplos**: busca por nome, categorias e marcas combináveis em uma única query
- ✅ **Paginação Automática**: integrada ao Livewire, reseta ao mudar filtros
- ✅ **Query String**: sincroniza o estado dos filtros com a URL, permitindo compartilhar links
- ✅ **Componentização**: separação clara entre lógica (componente Livewire) e interface (Blade + Tailwind)

---

## 🚀 Melhorias Futuras

- Ordenação por colunas (nome, preço, data)
- Exportação dos resultados em CSV/Excel

---

## 📄 Licença

Este projeto está licenciado sob a licença MIT.
