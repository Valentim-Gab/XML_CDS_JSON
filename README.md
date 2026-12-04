<div align="center">

# XML to ClientDataSet to JSON (Delphi 7)

Português | [English](README.en.md)

Aplicação Delphi 7 que importa um **XML com arquivo de transformação (XTR)** para um **ClientDataSet** e exporta os dados em **JSON**.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)

</div>

## Sobre

Projeto de estudo de conversão de formatos de dados no Delphi 7, um cenário comum em integrações de sistemas legados. A pasta `test/` traz um `book.xml` e o `book.xtr` correspondente para testar.

## Como funciona

1. O usuário escolhe o arquivo XML e o arquivo de transformação XTR, gerado no XML Mapper.
2. O `TXMLTransform` aplica a transformação e o resultado vira o `XMLData` de um `TClientDataSet`.
3. Os campos e valores carregados são listados na tela.
4. A função `ClientDataSetToJSON` percorre registros e campos e monta um objeto com a lkJSON, que é salvo em arquivo `.json`.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Delphi 7 / Object Pascal | Formulário VCL com visualização dos dados |
| Xmlxform (`TXMLTransform`) | Transformação de XML com arquivo XTR |
| `TClientDataSet` | Dados em memória a partir do XML |
| lkJSON | Geração do JSON a partir dos campos |
| TextFile, `TOpenDialog`, `TSaveDialog` | Leitura dos arquivos de entrada e gravação do JSON |

## Como executar

Requer a biblioteca lkJSON. Abra `prjXmlCds.dpr` no Delphi 7, compile e execute. Para testar, use os arquivos de `test/`.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
