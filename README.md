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

- `app/Livewire/ProductSearch.php`: componente Livewire que centraliza o estado dos filtros (busca, categorias, marcas, preço, ordenação e paginação), com `queryString` para sincronizar os filtros com a URL e `WithPagination` para a paginação reativa.
- `app/Models/Product.php`: modelo Eloquent com os relacionamentos de categoria e marca; a consulta é montada dinamicamente conforme os filtros ativos.
- `resources/views/livewire/product-search.blade.php`: interface reativa em Blade + TailwindCSS, atualizada sem recarregar a página.
- `database/factories` e `database/seeders`: geram dados de exemplo (produtos, categorias e marcas) para testar a busca.
- `tests/Feature/ProductSearchTest.php`: testes automatizados do comportamento da busca e dos filtros.

---

## 📦 Instalação

### Pré-requisitos

- Docker Desktop instalado e em execução
- Git

### 1. Clone o repositório

```bash
git clone https://github.com/daandrade/product-search-advanced-laravel.git
cd product-search-advanced-laravel
```

### 2. Instale as dependências do PHP

```bash
composer install
```

### 3. Configure o ambiente

```bash
cp .env.example .env
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
```

### 4. Instale as dependências do frontend

```bash
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev
```

### 5. Rode as migrations e seeds

```bash
./vendor/bin/sail artisan migrate --seed
```

---

## 🐳 Docker (Laravel Sail)

Este projeto utiliza Laravel Sail, o ambiente de desenvolvimento oficial do Laravel baseado em Docker. Você não precisa instalar PHP, MySQL ou Node localmente — tudo roda em containers.

## 🌐 Acesso à aplicação

Após subir os containers, acesse:

```
http://localhost
```

Para rodar com o servidor embutido do Laravel:

```bash
php artisan serve
```

## 🧪 Testes

```bash
./vendor/bin/sail artisan test --filter=ProductSearchTest
```

## 🧠 Conceitos aplicados

- Paginação reativa com WithPagination
- Query binding com wire:model e debounce
- Uso de queryString para manter filtros na URL
- Separação de lógica e apresentação via componentes Livewire
- Responsividade nativa com Tailwind

## 📁 Estrutura do Projeto

```
app/
├── Livewire/
│   └── ProductSearch.php   # Componente Livewire da busca e dos filtros
├── Models/
│   └── Product.php          # Modelo Eloquent de produto
database/
├── factories/               # Factories de produtos, categorias e marcas
└── seeders/                  # Seeds com dados de exemplo
resources/views/livewire/
└── product-search.blade.php # Interface da busca
tests/Feature/
└── ProductSearchTest.php    # Testes da busca e dos filtros
```

## ✨ Melhorias Futuras

- Ordenação por colunas
- Exportação de resultados (CSV/Excel)

## 📄 Licença

Este projeto está licenciado sob a licença MIT.
