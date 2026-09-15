# Sabor & Pão — versão profissional com MFA

Projeto acadêmico de e-commerce para uma padaria, inspirado na referência visual enviada.

## Principais recursos
- Interface inspirada na referência: header, hero, benefícios, categorias, catálogo e Minha Cesta.
- Fotografias reais/externas para os produtos, com correção específica de Pão Francês, Pastel de Carne e Torta de Limão.
- Autenticação obrigatória antes do acesso à loja.
- Segundo fator (MFA) de 6 dígitos com expiração e limite de tentativas.
- Senhas armazenadas localmente somente como hash SHA-256 para a demonstração.
- Bloqueio temporário após várias tentativas de senha.
- Sessão com expiração após 30 minutos de inatividade.
- Checkout solicita e-mail e telefone para o comprovante.
- Cartão: o projeto pede apenas os 4 últimos dígitos; não solicita/armazena número completo, CVV ou senha.
- Histórico de pedidos.
- Carrinho persistido em localStorage.

## Segurança — observação acadêmica
Este projeto é somente front-end e roda no navegador. Portanto, MFA, hash local, sessão e bloqueio são mecanismos demonstrativos, não substitutos de segurança de produção.

Em um sistema real, a autenticação deve ser feita no servidor, com senhas usando Argon2id/bcrypt/scrypt, MFA por TOTP/WebAuthn ou provedor de e-mail/SMS, sessões em cookies HttpOnly/Secure/SameSite, banco de dados, rate limiting no servidor, CSRF e validação server-side. Dados de cartão devem ser processados por um provedor de pagamentos, nunca pelo JavaScript da loja.

O envio automático de comprovante por e-mail/SMS também exige um backend ou serviço de mensagens. Nesta versão, a interface registra o contato e oferece um link `mailto:` para a demonstração acadêmica.

## Como usar
1. Extraia o ZIP.
2. Abra `index.html` em um navegador moderno.
3. Cadastre uma conta com senha forte.
4. O segundo fator será apresentado como código de demonstração.
5. Confirme o código para entrar na loja.


## Atualização do cardápio e modo offline
- Removida a Torta de Limão.
- Adicionados: Pudim — Fatia (R$ 8,00), Suco de Laranja — Jarra 1L (R$ 18,59), Cento de Salgado (R$ 19,99), X-Salada (R$ 9,00) e X-Caboquinho (R$ 15,90).
- As imagens do cardápio, banner, promoção e seção sobre foram empacotadas localmente em `assets/`, sem dependência de imagens externas.
- O checkout PIX exibe um QR Code **fictício** local para apresentação acadêmica; ele não processa pagamento real.
- As fontes externas foram removidas para que a interface também não dependa de internet para carregar sua tipografia.


## Imagens offline
As imagens do cardápio, hero e seções visuais estão armazenadas localmente na pasta `assets/` em formato JPG/PNG. O site não depende de URLs externas para carregar as imagens.

As fotografias usadas nesta versão são imagens de aparência fotográfica produzidas para a demonstração acadêmica; não são links externos nem representam fotografias oficiais da padaria.


## Atualização visual
- Imagens gastronômicas locais em alta resolução para o catálogo e hero.
- Logo vetorial local (`assets/logo.svg`).
- Cards interativos: clique no produto para abrir detalhes.
- Favoritos persistentes no navegador.
- Hero com troca automática e controles anterior/próximo.
- Toda a mídia da interface é local; o catálogo não depende de internet para carregar as imagens.


## Imagens
As fotografias dos produtos e do banner são carregadas da Internet via Unsplash para evitar os problemas que ocorreram com o pacote de imagens locais. Portanto, é necessária conexão com a Internet para visualizar as fotos. A logo e o QR Code demonstrativo permanecem locais.


## Correção de imagens
As fotos dos produtos e imagens de destaque desta versão são carregadas pela Internet. Os endereços foram separados por produto para evitar associação incorreta entre nome e fotografia.
