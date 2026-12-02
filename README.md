# 🛒 MegaMall

Loja virtual (e-commerce) fictícia de **eletrônicos**, feita com **HTML, CSS e JavaScript puro**, com foco em **acessibilidade**, **usabilidade** e **psicologia das cores**.

Projeto Final da disciplina **Desenvolvimento de Interfaces** (2/2026), do curso ministrado pelo Prof. Dr. Felipe Batista da Silva.

🔗 **Acesse o site:** [thalesrichard.github.io/MegaMall](https://thalesrichard.github.io/MegaMall/login/)

> **Login de teste:** qualquer e-mail válido (ex.: `nome@exemplo.com`) com senha de 6 ou mais caracteres. O login é simulado.

## 📸 Prévia

| Página inicial | Atalhos, benefícios e ofertas |
|---|---|
| ![Página inicial](docs/home.png) | ![Categorias e ofertas](docs/categorias.png) |

| Produtos com filtros | Página de produto |
|---|---|
| ![Produtos](docs/produtos.png) | ![Produto](docs/produto.png) |

## ✨ Funcionalidades

- **Página de login** com validação de e-mail e senha e saudação "Olá, nome" no cabeçalho.
- **Carrossel de banners** com fotos, setas, botão de pausa e indicador "Banner 1 de 3".
- **Cartões de produto** com selo de desconto, preço antigo riscado e parcelas.
- **Busca e filtros por categoria** (abas) nas páginas inicial e de produtos.
- **Página de produto** com foto grande, descrição e botão de compra.
- **Carrinho** com quantidades editáveis, total e **contador de itens sobre o ícone**, como uma notificação.
- **Central de Ajuda** com busca nas perguntas frequentes, assuntos, canais de contato e formulário que gera **número de protocolo**.
- **Cartões explicativos** (frete grátis, parcelamento e troca) e **rodapé** completo.
- **Responsivo**: funciona em computador e celular, sem rolagem horizontal.

## ♿ Acessibilidade

Um botão flutuante, com o símbolo de acessibilidade, fica na lateral direita de todas as páginas e abre um painel com:

- Tamanho do texto (100% a 175%)
- Modo claro/escuro
- Alto contraste
- Espaçamento do texto
- Fonte legível
- Destacar links
- Pausar animações
- Cursor grande
- Tradutor de Libras ([VLibras](https://vlibras.gov.br))
- Restaurar padrão

As escolhas ficam salvas no navegador. Há também uma página de [declaração de acessibilidade](acessibilidade/index.html).

**Atalhos de teclado:** `Alt+1` conteúdo · `Alt+2` início · `Alt+3` menu · `Alt+4` busca · `Alt+0` abre/fecha o painel · `Esc` fecha o painel.

Boas práticas aplicadas (WCAG 2.2, nível AA): texto alternativo nas imagens, contraste mínimo de 4,5:1, navegação completa por teclado, link "Pular para o conteúdo", foco visível, rótulos nos formulários, mensagens de erro em texto, pausa do carrossel e HTML semântico com ARIA.

## 🎨 Paleta de cores

| Cor | Código | Uso |
|---|---|---|
| 🟠 Laranja | `#FF6B00` | Cor da marca: botões, logotipo, promoções |
| ⚫ Preto | `#171717` | Cabeçalho, rodapé, texto e modo escuro |
| ⚪ Branco | `#FFFFFF` | Fundo das páginas |
| ◻️ Cinza claro | `#F5F5F5` | Cartões e superfícies |
| 🟤 Laranja escuro | `#B34600` | Links e preços sobre fundo claro |

Texto branco sobre o laranja não atinge o contraste mínimo (2,86:1). Por isso os botões laranja usam **texto preto (6,3:1)**.

## 🛠️ Tecnologias

HTML5 · CSS3 (variáveis CSS, flexbox e grid) · JavaScript (sem frameworks) · `localStorage` · WAI-ARIA · GitHub Pages

## 📁 Estrutura do projeto

```
MegaMall/
├── index.html                 redireciona para o login
├── login/index.html
├── home/index.html
├── produtos/index.html
├── produto/index.html
├── carrinho/index.html
├── contato/index.html         Central de Ajuda
├── acessibilidade/index.html
└── assets/
    ├── css/    estilo.css · acess.css · contato.css
    ├── js/     layout.js · acess.js · catalogo.js · home.js · login.js
    │           produtos.js · produto.js · carrinho.js · contato.js
    └── img/    produtos/<categoria>/ · banners/
```

## 🚀 Como rodar localmente

```bash
git clone https://github.com/thalesrichard/MegaMall.git
cd MegaMall
```

Abra a pasta em um servidor local (por exemplo, a extensão **Live Server** do VS Code) e acesse `login/index.html`.

> Abrir os arquivos direto do disco funciona, mas o navegador não abre as pastas (como `home/`) sozinho ao redirecionar. Em um servidor local ou no GitHub Pages isso não acontece.

## ➕ Como adicionar produtos

1. Salve a foto em `assets/img/produtos/<categoria>/` (JPG ou WebP, proporção 4:3).
2. Em `assets/js/catalogo.js`, copie um bloco `{ ... }` da lista `PRODUTOS`, use um `id` novo e preencha nome, categoria, preço, parcelas, foto e descrição. Informe `precoAntigo` para gerar o selo de desconto.
3. Para criar uma categoria, acrescente uma linha em `CATEGORIAS` e em `ICONES`. A aba e o menu aparecem sozinhos.

## ⚠️ Observações

- Não há servidor ou banco de dados: **login, carrinho e formulário de contato são simulados** e os dados ficam apenas no navegador.
- Preços, telefones, WhatsApp e e-mail são **ilustrativos**. Nomes de produtos e fotos são usados apenas para fins educacionais.

## 🙏 Créditos e uso de IA

- A paleta de cores-base foi pesquisada com o **ChatGPT** (OpenAI).
- O desenvolvimento do código, da documentação e do relatório contou com apoio do **Claude** (Anthropic). A redação conceitual do relatório foi escrita pelo autor, sem IA.
- Fontes: [Barlow](https://fonts.google.com/specimen/Barlow) (Google Fonts). Ícone de carrinho: [Material Icons](https://fonts.google.com/icons). Tradutor de Libras: [VLibras](https://vlibras.gov.br) (Governo Federal).

## 👤 Autor

**Thales Richard Pereira de Oliveira** · RA 22604552
Projeto acadêmico de Desenvolvimento de Interfaces, 2026.

