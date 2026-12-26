# Site institucional — Cristal Cor

## Como visualizar
1. Extraia o arquivo ZIP.
2. Abra `index.html` no navegador. Para desenvolvimento, recomenda-se usar a extensão Live Server no VS Code.

## Estrutura
- `index.html`: conteúdo e estrutura das seções.
- `styles.css`: identidade visual e responsividade.
- `script.js`: menu mobile, ano automático e formulário que prepara uma mensagem no WhatsApp.
- `assets/logo.webp`: arquivo da logo fornecida, utilizado sem recriação.

## Trocar as fotos
As fotos atuais são imagens provisórias carregadas de URLs do Unsplash. Para usar fotos da Cristal Cor:
1. Coloque os arquivos na pasta `assets/`.
2. No `index.html`, substitua cada URL `https://images.unsplash.com/...` pelo caminho local, por exemplo `assets/foto-estoque.jpg`.
3. Ajuste o texto `alt` para descrever a foto.

## Dados de contato
Os telefones, endereço, horário e e-mail estão no `index.html`. O formulário não envia dados a um servidor: ele abre o WhatsApp com a mensagem preenchida para o visitante encaminhar.

## Publicação
Envie os arquivos mantendo a estrutura de pastas para sua hospedagem. Não remova a pasta `assets`.
