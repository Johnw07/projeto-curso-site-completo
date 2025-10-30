# 📱 Site Curiosidades de Tecnologia - História do Mascote do Android

Um site educativo e responsivo sobre a história do mascote do Android, desenvolvido como projeto do curso do **Curso em Vídeo**.

## 📋 Sobre o Projeto

Este projeto apresenta um artigo completo sobre como surgiu o mascote do Android, desde a primeira versão criada por Dan Morrill até o Bugdroid atual, desenhado pela ilustradora Irina Blok. O site inclui informações sobre as versões "adocicadas" do Android, desde o Cupcake até o Pie.

## 🎯 Características

- ✅ **Design Responsivo**: Adaptável a diferentes tamanhos de tela
- ✅ **HTML5 Semântico**: Estrutura semântica para melhor acessibilidade
- ✅ **CSS Moderno**: Uso de variáveis CSS, gradientes e flexbox
- ✅ **Tipografia Customizada**: Fonte Android personalizada e Google Fonts
- ✅ **Imagens Adaptativas**: Uso da tag `<picture>` para responsividade
- ✅ **Vídeo Embarcado**: Integração com YouTube
- ✅ **Navegação Intuitiva**: Menu de navegação com efeitos hover

## 🗂️ Estrutura do Projeto

```
projeto-curso-site-completo/
│
├── android.html              # Página principal do site
├── responsividade.html       # Página de teste de responsividade
├── android-site.txt          # Texto base do conteúdo
│
├── estilos/
│   ├── style.css            # Arquivo principal de estilos
│   └── style-DESKTOPJW.css  # Estilos alternativos
│
├── fontes/
│   └── idroid.otf           # Fonte personalizada do Android
│
└── imagens/
    ├── bugdroid.png         # Imagem do Bugdroid
    ├── dan-droids.png       # Primeira versão do mascote (grande)
    ├── dan-droids-pq.png    # Primeira versão do mascote (pequena)
    ├── irina-blok.jpg       # Foto da criadora (grande)
    ├── irina-blok-pq.jpg    # Foto da criadora (pequena)
    └── favicon.ico          # Ícone do site
```

## 🚀 Como Usar

1. **Clone ou baixe este repositório**

2. **Abra o arquivo `android.html` em seu navegador**

   - Você pode simplesmente dar um duplo clique no arquivo
   - Ou usar um servidor local (recomendado):
     ```bash
     # Com Python 3
     python -m http.server 8000
     
     # Com Node.js (http-server)
     npx http-server
     
     # Com PHP
     php -S localhost:8000
     ```

3. **Acesse no navegador**: `http://localhost:8000/android.html`

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica do site
- **CSS3**: 
  - Variáveis CSS (Custom Properties)
  - Gradientes lineares
  - Flexbox
  - Media queries
  - Transições
- **Google Fonts**: Tipografia (Bebas Neue, Fredericka the Great, Work Sans)
- **Fonte Customizada**: Android (idroid.otf)

## 🎨 Paleta de Cores

O projeto utiliza uma paleta de cores verde, inspirada no tema Android:

- `--cor0`: #c5ebd6 (verde claro de fundo)
- `--cor1`: #83e1ad (verde médio claro)
- `--cor2`: #3ddc84 (verde médio)
- `--cor3`: #2fa866 (verde médio escuro)
- `--cor4`: #1a5c37 (verde escuro)
- `--cor5`: #063d1e (verde muito escuro - usado em headers e navegação)

## 📱 Responsividade

O site foi desenvolvido com foco em responsividade:

- **Imagens adaptativas**: Uso da tag `<picture>` para carregar imagens menores em telas pequenas
- **Layout flexível**: Largura máxima de 1000px com margens automáticas
- **Tipografia responsiva**: Tamanhos de fonte adaptáveis
- **Menu de navegação**: Adapta-se a diferentes tamanhos de tela

## 📚 Conteúdo

O artigo cobre:

- A história da criação do mascote do Android
- A primeira versão (Dandroids) criada por Dan Morrill
- A evolução para o Bugdroid criado por Irina Blok
- Lista completa das versões "adocicadas" do Android (Cupcake até Pie)
- Vídeo explicativo sobre o tema

## 📝 Notas

- Projeto desenvolvido seguindo as aulas do **Curso em Vídeo** do professor Gustavo Guanabara
- Site criado para fins educacionais
- Todos os créditos das imagens e conteúdos estão referenciados no footer do site

## 🔗 Links Úteis

- [Curso em Vídeo](https://www.youtube.com/c/CursoemV%C3%ADdeo)
- [Gustavo Guanabara](https://gustavoguanabara.github.io/)
- [Android History](https://www.android.com/intl/en_uk/what-is-android/)

## 📄 Licença

Este projeto foi criado para fins educacionais como parte do curso do Curso em Vídeo.

---

**Desenvolvido por:** Projeto do Curso em Vídeo  
**Professor:** Gustavo Guanabara
