# Tento na Língua — site de uma página

Molho de piri-piri artesanal de São Brás de Alportel (Algarve). Instagram: @tentonalingua.pt
Site estático (HTML + CSS + JS sem build). Para ver: `python3 -m http.server` nesta pasta e abrir http://localhost:8000
(os vídeos e imagens precisam de servidor, não abrem bem por duplo clique).

## Publicar no Coolify
1. Coolify → **+ New** → **Public Repository** → `https://github.com/rikmartins/Tento-na-Lingua`, branch `main`.
2. **Build Pack: Dockerfile** (usa o `Dockerfile` desta pasta: nginx a servir os ficheiros). Porta: **80**.
3. Em **Domains** pôr o domínio (ex.: `https://tentonalingua.pt`); o Coolify trata do HTTPS.
4. **Deploy**. Cada `git push` para `main` pode publicar sozinho (ativar *Auto Deploy* / webhook no Coolify).

O `nginx.conf` comprime o texto, põe imagens e vídeos em cache 7 dias e obriga a página a ser revalidada.

## Como está feito (scroll animado, tudo em `index.html`)
1. `#boca` — o scroll faz zoom (34x) para dentro da boca do logótipo e fica tudo preto.
2. `#frase` — três frases entram uma a uma; o tamanho da letra ajusta-se à largura do ecrã (`ajusta()`).
3. `#palco` — o scroll controla o vídeo do enchimento do frasco: 44 imagens em `media/frames/` desenhadas num `<canvas>` (scrubbing).
4. `#cora` — **Medidor de coragem**: cada gota (toque no frasco, botão, ou abanar o telemóvel) cai na língua e a cara aquece:
   o fundo passa de branco a vermelho escuro, aparece suor, fumo e a cara treme. 10 gotas no máximo, "Beber água" recomeça,
   "Desafiar alguém" partilha o resultado (partilha do telemóvel ou WhatsApp). Cara em `media/cara.webp` (logótipo sem fundo).
   Abanar: no iPhone (e Chrome recente) o browser pede autorização ao primeiro toque no frasco; só funciona em HTTPS.
5. `.atar` — vídeo das etiquetas, a tocar sozinho e sem som quando aparece no ecrã (`media/etiquetas.mp4`).
6. `.info` — preços, recarga, contactos (WhatsApp, Instagram) e mapa. Botão fixo de WhatsApp em baixo (`#wa`).

Som (`#som`, botão redondo no canto, desligado por defeito): sons gerados no browser (Web Audio, sem ficheiros):
"toc" quando a rolha entra no frasco (imagem 31 do enchimento), "plic" de cada gota, chiar a partir da 6.ª gota e "gole" ao beber água.
No Android as gotas também vibram.
Respeita `prefers-reduced-motion` (sem animações; no Medidor de coragem as gotas aparecem logo na língua).

## Dados do negócio (já na página)
- WhatsApp: +351 968 404 240 (`NUMERO` no script e links `wa.me` com mensagem pré-escrita)
- Frascos de 100 ml: 1 por 7 €, 2 por 12 € (6 € cada). Quem traz o frasco vazio tem 2 € de desconto (recargas em São Brás de Alportel, com marcação por WhatsApp).
- Ingredientes: malaguetas vermelhas, óleo vegetal, água, vinagre de sidra (sulfitos), alho, sal, tomilho, glutamato monossódico (E621). Alergénios: sulfitos.
- Depois de aberto, conservar no fresco.

## Por fazer
- Decidir entregas/portes (levantamento, entrega local, envio).
- Fotografia real de frasco com fundo liso e o logótipo em vetor (SVG/PDF) para zoom mais nítido.
- Textos das frases ("Tem tento na língua", etc.) e "Feito à mão"/"Em São Brás" são propostas, confirmar com os donos.
- Confirmar com os donos que os sulfitos vêm do vinagre de sidra (na página está "vinagre de sidra (**sulfitos**)"; o alergénio tem de estar destacado na lista de ingredientes, também no rótulo).
- Frases do Medidor de coragem (`frases` no script: "Morno como o mar em maio", "Mais quente que agosto em Faro"…) também são propostas.
- Quando houver domínio: pôr o endereço completo em `og:image` (ex.: `https://tentonalingua.pt/media/og.jpg`) para a pré-visualização no WhatsApp/Instagram ser fiável, e acrescentar `og:url`.
- Incorporar mapa (Google Maps embed) em vez do botão.
- Fontes: Oswald e Source Sans 3 (Google Fonts); ícones Font Awesome 6.5.2 (cdnjs).

## Pastas
- `media/` — ficheiros usados pelo site (logótipo, frames, vídeo das etiquetas).
- `media/og.jpg`, `media/icon-180.png`, `favicon.ico` — imagem de partilha e ícones (feitos a partir do logótipo).
- `originais/` — material enviado pelos donos (logótipo, foto, vídeos originais com som). Não vai para o git (repositório público).
