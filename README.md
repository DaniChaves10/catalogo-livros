# 📚 Catálogo de Livros - EBAC

Projeto desenvolvido como parte do curso de Desenvolvedor Full Stack Java da EBAC (Módulo de React Componentes). O objetivo principal é gerenciar um catálogo de livros, permitindo a adição e exclusão de itens.

## 🚀 Tecnologias Utilizadas
* **React** (Vite)
* **TypeScript**
* **Tailwind CSS v4**
* **Lucide React** (Ícones)

## ⚙️ Funcionalidades
- [x] Listagem de livros com cards estilizados.
- [x] Formulário para adição de novos títulos.
- [x] Remoção de livros da lista.
- [x] Layout totalmente responsivo com Tailwind.

## ⚠️ Observação Técnica (Persistência de Dados)
Este projeto foi configurado para utilizar o **Estado Local (React useState)** para a gestão dos dados. 

**Motivo:** Durante o desenvolvimento, a API externa sugerida (`crudcrud.com`) apresentou instabilidades constantes e erros de política de CORS, impedindo a comunicação estável com o `localhost`. Para garantir que a interface permaneça 100% funcional, interativa e sem erros de rede durante a avaliação, optei por centralizar a lógica no `App.tsx`.

## 🛠️ Como rodar o projeto
1. Clone o repositório:
   ```bash
   git clone [https://github.com/DaniChaves10/catalogo-livros.git](https://github.com/DaniChaves10/catalogo-livros.git)