<div align="center">

# XML to ClientDataSet to JSON (Delphi 7)

[Português](README.md) | English

A Delphi 7 app that imports an **XML with a transformation file (XTR)** into a **ClientDataSet** and exports the data as **JSON**.

![Delphi](https://img.shields.io/badge/Delphi_7-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Object Pascal](https://img.shields.io/badge/Object_Pascal-1F5C99?style=for-the-badge&logoColor=white)

</div>

## About

A study project on data format conversion in Delphi 7, a common scenario in legacy system integrations. The `test/` folder has a `book.xml` and its matching `book.xtr` for testing.

## How it works

1. The user picks the XML file and the XTR transformation file, created in XML Mapper.
2. `TXMLTransform` applies the transformation and the result becomes the `XMLData` of a `TClientDataSet`.
3. The loaded fields and values are listed on screen.
4. The `ClientDataSetToJSON` function walks records and fields and builds an object with lkJSON, which is saved to a `.json` file.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Delphi 7 / Object Pascal | VCL form showing the data |
| Xmlxform (`TXMLTransform`) | Transforming XML with an XTR file |
| `TClientDataSet` | In-memory data from the XML |
| lkJSON | Generating JSON from the fields |
| TextFile, `TOpenDialog`, `TSaveDialog` | Reading input files and writing the JSON |

## Getting started

Requires the lkJSON library. Open `prjXmlCds.dpr` in Delphi 7, build and run. To test, use the files in `test/`.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
