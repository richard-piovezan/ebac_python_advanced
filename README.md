# 🎬 IMDb Movie Scraper

Este projeto é um **web scraper** que coleta informações de filmes populares do site [IMDb](https://www.imdb.com/) e salva os dados em um arquivo `movies.csv`. O script usa **requisições paralelas** para acelerar o processo de coleta de dados.

## 📦 Funcionalidades

- Acessa a lista de filmes mais populares da IMDb.
- Visita a página de cada filme individualmente.
- Extrai:
  - 🎞️ Título
  - 📅 Data de lançamento
  - ⭐ Nota média
  - 📝 Sinopse (resumo do enredo)
- Salva os dados coletados em um arquivo **CSV**.

## ⚙️ Tecnologias usadas

- Python 3.x
- [requests](https://pypi.org/project/requests/)
- [BeautifulSoup (bs4)](https://pypi.org/project/beautifulsoup4/)
- [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html) (módulo padrão do Python)