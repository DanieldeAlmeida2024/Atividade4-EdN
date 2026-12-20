> **Referência histórica de 11/11/2026.** Os testes atualmente executados são os do workflow principal e de `docs/PLANO_TESTES.md`. Não considerar o planejamento anterior uma evidência de aprovação.

# Controle de versões — Atividade4-EdN

## Runtime das ações do CI · 20/12/2026

Checkout 7.0.1 e setup-python 6.3.0 usam Node.js 24. A suíte dos quatro exercícios continua rodando em Python 3.12.

## 1.0.1 documental — faixa numérica da calculadora (10/12/2026)

- A validação converte falhas de representação numérica em `ValueError` e rejeita booleanos. A função preserva a aritmética dos operandos válidos e o terminal continua oferecendo nova tentativa quando recebe um erro de cálculo.
- CT-04 cobre operandos e resultados fora da faixa, booleanos e soma inteira exata.

**1.0.0 — 11/11/2026 — código `4fdca05322435b6f0e8f81c5b971607d724f8f58`**. Relato de inspeção, não de execução funcional.

| Arquivo | ID | Versão |
|---|---|---|
| [Projeto](../projeto/ESPECIFICACAO.md) | Atividade4-EdN-PROJ | 1.0.0 |
| [UML](../uml/README.md) | Atividade4-EdN-UML | 1.0.0 |
| [Testes](../testes/PLANO_DE_TESTES.md) | Atividade4-EdN-TST | 1.0.0 |

**Histórico:** v1.0.0 cria inventário individual e rastreabilidade de casos. MAJOR=entrada/saída incompatível, MINOR=novo exercício/fluxo, PATCH=correção editorial. Revisões exigem SHA e resultados reais.

## Revisão de reconciliação — 14/11/2026

Arquivos específicos da antiga modelagem de 11/11 preservados com identificação histórica, sem reverter testes ou código funcional da main. A evidência dos testes aprovados é obtida nas execuções atuais do CI.
