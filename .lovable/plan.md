# Ajustes finais da página PONTO DA VIRADA

A página já está pronta. Proponho fechar o que falta para ela vender:

1. **Botões de compra levando ao checkout da Kiwify** — hoje "Quero viver meu PONTO DA VIRADA" e "Quero começar pelo autoconhecimento" só rolam a página. Vão abrir o link de pagamento (você informa o link; até lá fica um link provisório).
2. **Revisão no celular** — conferir textos, foto e preço em telas pequenas e corrigir o que quebrar.
3. **Prévia ao compartilhar** — quando o link for enviado no WhatsApp/Instagram, mostrar título, descrição e a imagem do portal.

## Detalhes técnicos
- Trocar `href="#proximo-passo"` e o CTA final por constante `CHECKOUT_URL` com `target="_blank" rel="noopener"`.
- Adicionar `og:image`/`twitter:image` com URL absoluta do site publicado e `twitter:card`.
- Verificar via Playwright em 390px de largura.
