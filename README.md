# 🔬 Radar Científico

### Monitoramento de notícias científicas da Agência FAPESP

O **Radar Científico** é um projeto acadêmico desenvolvido para coletar, organizar e apresentar notícias científicas publicadas pela **Agência FAPESP**, utilizando técnicas de Web Scraping e tecnologias de desenvolvimento web.

A aplicação disponibiliza uma interface interativa para acompanhar pesquisas, descobertas e inovações em diferentes áreas do conhecimento.

🌐 **[Acessar o Radar Científico](https://giulia-mb.github.io/radar-cientifico/)**

---

## 🎯 Objetivo

Desenvolver uma solução capaz de extrair informações de notícias científicas, estruturá-las em formato JSON e disponibilizá-las em uma página web organizada e interativa.

O projeto foi desenvolvido como atividade prática da disciplina de **Descoberta de Conhecimento**, da Especialização em Ciência de Dados do Instituto Federal do Triângulo Mineiro (IFTM).

## 📰 Funcionalidades

- Coleta de notícias diretamente da seção Notícias da Agência FAPESP.
- Extração de título, resumo, data, link, fonte, categoria e imagem.
- Organização dos dados em um arquivo JSON.
- Apresentação das notícias com imagens e cartões responsivos.
- Pesquisa por palavras-chave, com destaque dos termos encontrados.
- Filtragem de notícias por categoria.
- Contador de resultados.
- Representação gráfica para notícias sem imagem.
- Publicação do site por meio do GitHub Pages.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Coleta e processamento dos dados |
| Requests | Requisições HTTP |
| BeautifulSoup | Extração de informações do HTML |
| Pandas | Organização e validação dos registros |
| JSON | Armazenamento estruturado das notícias |
| HTML5 | Estrutura da interface web |
| CSS3 | Estilização e responsividade |
| JavaScript | Carregamento dos dados, pesquisa e filtros |
| Google Colab | Desenvolvimento e execução do Web Scraping |
| GitHub Pages | Hospedagem do site |

## 📂 Estrutura do repositório

```text
radar-cientifico/
├── index.html
├── noticias.json
├── logo_radar.png
├── README.md
└── .gitignore
```

**Descrição dos principais arquivos:**

- `index.html`: página web do Radar Científico.
- `noticias.json`: registros das notícias coletadas.
- `logo_radar.png`: identidade visual da aplicação.
- `README.md`: documentação e apresentação do projeto.

## 🔎 Fonte dos dados

As notícias são coletadas da página oficial da Agência FAPESP:

https://agencia.fapesp.br/noticias

A coleta é realizada em Python, por meio das bibliotecas Requests e BeautifulSoup.

Os conteúdos permanecem vinculados às publicações originais, permitindo acessar as matérias completas no site da fonte.

## 🔄 Atualização das notícias

Os dados são atualizados mediante a execução do processo de coleta no Google Colab.

Após gerar o arquivo `noticias.json`, os arquivos do site podem ser enviados ao repositório por meio da API REST do GitHub.

O GitHub Pages disponibiliza a versão publicada do projeto. A coleta não é executada automaticamente pelo GitHub Pages.

## 🎓 Informações acadêmicas

**Instituição:** Instituto Federal do Triângulo Mineiro (IFTM)  
**Curso:** Especialização em Ciência de Dados  
**Disciplina:** Descoberta de Conhecimento  
**Professor:** Prof. Dr. Ernani Viriato de Melo  
**Desenvolvedora:** Giulia Meirelles Bertolucci  
**Ano:** 2026

---

Projeto desenvolvido para fins acadêmicos. As notícias e imagens pertencem às respectivas fontes e são apresentadas com referência à Agência FAPESP.
