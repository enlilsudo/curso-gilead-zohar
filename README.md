# Curso Gilead — Hakdamat HaZohar (Edição Interativa 3D)

Aplicação web interativa dedicada ao estudo da **Introdução (*Hakdamah*) do *Sefer ha-Zohar***, desenvolvida para o **Curso Gilead** (*O Zohar: Estrutura e Importância*). O projeto reúne texto original em aramaico, transliteração, tradução em português, visualização tridimensional das dez *sefirot*, variações de iluminação para leitura, caderno de notas e diálogo intertextual com a tradição judaica clássica.

---

## Funcionalidades Principais

- **Leitura Trilíngue por Fólios (*Dafim*):**
  - Texto original em **aramaico** (com suporte tipográfico para escrita hebraica);
  - **Transliteração** para acompanhamento fonético;
  - **Tradução comentada** em português, acompanhada de síntese simbólica.
- **Observatório 3D da *Hakdamah*:**
  - Representação tridimensional interativa da estrutura das dez *sefirot* (*Keter, Chokhmah, Binah, Chesed, Gevurah, Tiferet, Netzach, Hod, Yesod, Malkhut/Shekhinah*) a partir de *Ein Sof*;
  - Controles de câmera (`+` / `−`) e **Inspetor Simbólico sincronizado** com a cena 3D.
- **Variações de Iluminação e Fundo Clássico Judaico:**
  - **4 modos de iluminação:** *Vigília Noturna*, *Luz de Vela*, *Pergaminho Diurno* e *Safira & Ouro*;
  - Controle deslizante de intensidade da **Luz 3D (*Shefa*)** (`0.4×` a `2.2×`);
  - **Fundo transparente clássico judaico** com paisagem de Jerusalém e ajuste de opacidade.
- **Diálogo com Fontes Clássicas:**
  - Filtros interativos e paralelos exegéticos com:
    - **Talmud Babilônico** (*Berakhot 51b*, *Shabbat 119b*, *Chagigah 12a*, *Shabbat 88b*, entre outros);
    - **Midrash Rabbah** (*Shir Ha-Shirim Rabbah*, *Bereshit Rabbah*);
    - **Sefer Ha-Bahir**;
    - **Sefer Yetzirah**.
- **Caderno de Notas de Estudo:**
  - Registro de anotações filológicas, paralelos midráshicos e questões de aula categorizadas;
  - Persistência local na sessão e **exportação em arquivo de texto**.

---

## Estrutura Sugerida do Repositório

```text
curso-gilead-zohar-hakdamah/
├── index.html
├── README.md
├── assets/
│   ├── logo-curso-gilead.png
│   └── selo-mistico-cosmico.png
└── docs/
    └── Curso_Gilead_Zohar_Estrutura_e_Importancia.pptx
```

> **Nota:** Ao baixar o arquivo HTML pelo painel do projeto, renomeie-o para `index.html` na raiz do repositório para facilitar a hospedagem estática.

---

## Como Publicar no GitHub Pages

1. Crie um novo repositório no GitHub (por exemplo, `curso-gilead-zohar-hakdamah`).
2. Adicione o arquivo HTML renomeado como `index.html`, este `README.md` e os arquivos de imagem na pasta `assets/`.
3. Envie os arquivos para a branch `main` do seu repositório.
4. No GitHub, acesse **Settings → Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`, e clique em **Save**.
6. Em poucos minutos, o site ficará acessível no endereço público do seu GitHub Pages.

---

## Roteiro de Estudo (Curso Gilead)

A estrutura pedagógica do site segue as cinco lentes de estudo propostas na apresentação da aula:

1. **Filologia:** leitura do aramaico, hebraico, vocabulário e construções do texto.
2. **Exegese:** identificação do versículo bíblico, contexto e transformação interpretativa.
3. **História:** contextualização das ideias e formas literárias na Cabalá medieval.
4. **Simbolismo:** mapeamento das *sefirot*, *Shekhinah*, luz (*shefa*), união, exílio e redenção.
5. **Comparação:** diálogo com *Torah*, *Talmud Babilônico*, *Midrash Rabbah*, *Sefer Ha-Bahir* e *Sefer Yetzirah*.

---

## Referências

- **Arthur Green**, *Introduction* (pp. 9–20 e 45–53), conforme síntese do material do Curso Gilead.
- **Daniel C. Matt**, *The Zohar: Pritzker Edition*.
- **Isaiah Tishby**, *The Wisdom of the Zohar*.
- **Gershom Scholem**, estudos historiográficos sobre a Cabalá medieval.
- **Sefer ha-Zohar — Hakdamah (Introdução)**, texto original em aramaico via Wikisource / Sefaria.
