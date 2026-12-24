# Aprenda+

Site para quem está aprendendo a usar o celular e o computador. Os jogos treinam a digitação e as aulas, com voz, ensinam situações reais como Pix, consulta e golpe.

No ar em https://aprendamaisjogos.netlify.app. Todo push na `main` atualiza o site sozinho.

## Como abrir

É um site estático, sem instalação. Na pasta do projeto:

```
python3 -m http.server 8000
```

Depois abra http://localhost:8000.

## Arquivos

- `index.html`: o site inteiro (telas, jogos e aulas)
- `voz/`: as falas gravadas, um mp3 para cada passo
- `ptr.js`: puxar para atualizar no app instalado do iPhone
- `site.webmanifest` e ícones: instalação na tela de início
- `netlify.toml`: configuração da Netlify

O progresso da pessoa fica guardado só no navegador dela.
