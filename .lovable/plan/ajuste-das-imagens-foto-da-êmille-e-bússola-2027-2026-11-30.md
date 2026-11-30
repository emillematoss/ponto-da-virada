# Ajuste das imagens: foto da Êmille e Bússola 2027

## O que muda
1. **Foto da Êmille (seção "Prazer, sou Êmille Matos")**: trocar a foto atual pela foto nova enviada (blazer bordô, fundo colorido), sem nenhum filtro, recorte artificial ou texto por cima. A foto fica natural, como foi tirada, com enquadramento centrado no rosto.
2. **Imagem da Bússola 2027**: substituir a imagem atual, que parece artificial, por uma nova foto realista de uma bússola dourada de verdade sobre tecido ou madeira em tom bordô, luz natural suave, sem nenhuma escrita na imagem.
3. **Imagem do topo (mulher caminhando ao portal)**: garantir que não tem escrita sobre ela — remover a legenda "UM NOVO OLHAR / COMEÇA EM VOCÊ" que fica em cima da imagem.

## Detalhes técnicos
- Foto nova enviada sobe como asset (lovable-assets) e substitui `/emille-matos-original.jpg` em `src/routes/index.tsx`; o arquivo antigo de 20 MB sai de `public/`.
- Nova imagem da bússola gerada com estilo fotográfico (sem texto), salva como asset, substituindo `/bussola-2027.png`.
- Remover `.pv-portal-caption` do JSX.
- Nenhuma mudança de texto, preço ou layout.
