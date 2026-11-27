# 💜 Projeto Mudando Vidas

Um site completo para a ONG Projeto Mudando Vidas, com página principal, história da ONG, área de doações, seção de acolhimento Warao, parceiros, área de transparência com relatórios e painel administrativo para gestão de relatórios.

## Funcionalidades

### Página Principal
- Hero section com a missão da ONG
- Seção sobre o trabalho realizado
- Carrossel com fotos do Projeto Acolhimento Warao
- Formas de doar (PIX, contato WhatsApp)
- Lista de parceiros
- Área de transparência com relatórios
- CTA (Call to Action) para entrar em contato

### Página da História
- Linha do tempo com os momentos importantes da ONG
- Foto e mensagem do presidente
- Carrossel com fotos históricas

### Página de Transparência
- Lista de relatórios financeiros e de atividades carregados diretamente do Supabase
- Links para visualizar os PDFs

### Área Administrativa
- Login seguro via Supabase Auth
- Upload de novos relatórios em PDF
- Lista de relatórios publicados com opção de visualizar e excluir
- Logout

## Tecnologias Utilizadas

- **HTML5** + **CSS3** (com Tailwind CSS)
- **JavaScript** (ES6+)
- **Supabase** (Banco de dados, Storage e Autenticação)

## Estrutura do Projeto

```
Projeto Mudando Vidas/
├── admin/
│   ├── index.html      # Página de login e painel admin
│   └── admin.js        # Logica do painel admin
├── history/
│   └── index.html      # Página da história da ONG
├── img/                # Imagens do site (logo, fotos, etc.)
├── transparencia/
│   └── index.html      # Página pública de transparência
├── index.html          # Página principal
├── script.js           # Script principal do site
├── style.css           # Estilos personalizados
└── README.md           
```
