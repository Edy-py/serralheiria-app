# Serralheria App

Projeto de aplicativo para serralheria, voltado ao cálculo de materiais, corte e orçamento de portões. Está em estágio inicial: o repositório tem só a estrutura de pastas, com arquivos vazios ou com um comentário sobre o que cada um deve conter. Ainda não há nada para executar.

## Planejado

| Arquivo | O que deve conter |
|---|---|
| `src/core/base_model.py` | Classe abstrata comum a portões e telhados |
| `src/core/materials_db.py` | Catálogo de materiais, como metalons e chapas |
| `src/core/optimizer.py` | Algoritmo de corte, com OR-Tools |
| `src/core/pdf_maker.py` | Relatório em PDF |
| `src/core/scraper.py` | Coleta de preços na web |
| `src/modules/portoes/models.py` | Lógica paramétrica dos portões |
| `src/modules/portoes/views.py` | Componentes de tela dos portões |

## Autor

**Edílson Alves da Silva**, Ciência da Computação, Universidade Federal de Catalão (UFCAT).
