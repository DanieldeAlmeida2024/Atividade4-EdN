# Plano de testes

CT-01 Documentação e arquivos presentes.
CT-02 Compilação sintática dos .py via ast.parse.
CT-03 Testar exemplos do enunciado de cada exercício.
CT-04 Exercitar entradas inválidas e casos-limite quando aplicáveis.

Execute `python -m unittest discover -s tests -v`.

No CT-04, a suíte da calculadora verifica que booleanos, operandos inteiros fora da faixa e resultados inteiros acima da faixa resultam em `ValueError`. Também confirma que a soma inteira preserva precisão acima de `2**53` dentro da faixa suportada.
