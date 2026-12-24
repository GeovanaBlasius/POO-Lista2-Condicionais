# Lista 2 · Estruturas Condicionais

Exercícios de estruturas condicionais em Java (`if`/`else`, `switch`), com algumas validações de entrada usando laços.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Lista 2 da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul). Os exercícios ficam em `JAVA-2/`, cada um em sua pasta com um `src/Main.java`. O número 27 não existe na lista.

## Exercícios

| Nº | Pasta (em `JAVA-2/`) | O que faz |
|---|---|---|
| 1 | `1-MaiorNumero/` | Mostra o maior de dois números |
| 2 | `2-PositivoNegativo/` | Diz se o número é positivo, negativo ou zero |
| 3 | `3-F_or_M/` | Lê F ou M e mostra Feminino/Masculino (só aceita maiúsculas) |
| 4 | `4- Ano_Bissexto/` | Verifica ano bissexto (primeira versão, regra incorreta; ver problemas conhecidos) |
| 5 | `5-Vogal_or_No/` | Diz se a letra é vogal |
| 6 | `6-Inteiro_vira_par/` | Soma 1 ao número para trocar a paridade (par vira ímpar e vice-versa) |
| 7 | `7-Ordem_Decrescente/` | Ordena três números em ordem decrescente |
| 8 | `8-Media_Aluno/` | Média de duas notas: aprovado com média ≥ 6 |
| 9 | `9-Peso_Ideal/` | Peso ideal por sexo e altura e se está acima/abaixo dele |
| 10 | `10-Maior_and_Menor/` | Maior e menor de três números |
| 11 | `11-Turno/` | Lê o turno (M, V ou N) e responde Bom dia/Boa tarde/Boa noite |
| 12 | `12-Tabajara_Salario/` | Reajuste salarial por faixa (20%, 15%, 10%...) com valor do aumento e salário novo |
| 13 | `13-FolhaDePagamento/` | Folha com IR por faixa (0, 5, 10 ou 20%), sindicato (3%), FGTS (11%) e líquido |
| 14 | `14-DiaDaSemana/` | Número de 1 a 7 vira o dia da semana (`switch`) |
| 15 | `15-OrigemProduto/` | Código de origem vira a procedência (Sul, Norte, Nordeste, Importado...) |
| 16 | `16-MediaAtualizada/` | Média de duas notas: aprovado, exame ou reprovado |
| 17 | `17-NotaConceito/` | Converte a média em conceito A a E |
| 18 | `18-Triangulo/` | Verifica se três lados formam triângulo e classifica (equilátero, isósceles, escaleno) |
| 19 | `19-EquacaoSegGrau/` | Equação do 2º grau: delta e raízes reais |
| 20 | `20-AnoBissexto/` | Ano bissexto com a regra correta (divisível por 4 e não por 100, ou por 400) |
| 21 | `21-DataCorreta/` | Valida uma data `dd/mm/aaaa` (mês, dias do mês e fevereiro em ano bissexto) |
| 22 | `22-Numero_MenorQ1000/` | Lê um inteiro de 0 a 999 e separa centenas, dezenas e unidades |
| 23 | `23-Idade_Jovens/` | Média de idade de 3 alunos: turma jovem, adulta ou idosa |
| 24 | `24-NotasParciais/` | Média de 3 notas: aprovado com distinção, aprovado ou reprovado |
| 25 | `25-Banco/` | Saque de R$ 10 a R$ 600 decomposto em notas de 100, 50, 10, 5 e 1 |
| 26 | `26-Par_ou_impar_com_mod/` | Diz se o número digitado é inteiro ou decimal |
| 28 | `28-CalculoOrientado/` | Calculadora com menu; diz se o resultado é par/ímpar, positivo/negativo e inteiro/decimal |
| 29 | `29-Suspeito/` | Cinco perguntas sobre um crime; classifica como inocente, suspeita, cúmplice ou assassino |
| 30 | `30-PostoDeCombustivel/` | Valor a pagar por litros de álcool ou gasolina, com desconto conforme a quantidade |
| 31 | `31-MacaMorango/` | Compra de morango e maçã com preço por faixa de kg e 10% de desconto acima de 8 kg ou R$ 25 |
| 32 | `32-HiperMercadoTabajara/` | Promoção de carnes por tipo e quantidade, com 5% de desconto no cartão Tabajara |
| 33 | `33-Gabarito/` | Corrige uma prova de 10 questões comparando com um gabarito fixo |

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21); o exercício 12 exige JDK 24+ (ver abaixo)

## Como rodar

A partir da pasta do exercício:

```bash
cd JAVA-2/18-Triangulo
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

No IntelliJ IDEA: **File > Open** na pasta do exercício, marque `src` como *Sources Root* se preciso e rode `Main`.

## Estrutura

```
JAVA-2/
├── 1-MaiorNumero/src/Main.java
├── ...
└── 33-Gabarito/src/Main.java
```

## Problemas conhecidos

Encontrados ao ler e compilar o código (nada foi alterado nos exercícios):

- `7-Ordem_Decrescente`: **não compila**, há uma chave `}` sobrando no fim do arquivo.
- `12-Tabajara_Salario`: tem um `import java.lang.classfile.constantpool.DoubleEntry;` que não é usado e só existe no JDK 24+; em JDK 21 ou anterior não compila. Na faixa acima de R$ 1.500 o percentual está `0.5` (50%) em vez de `0.05`.
- `9-Peso_Ideal`: a condição `while (sexo != 'f' || sexo != 'm')` é sempre verdadeira, então o programa pede o sexo para sempre (deveria ser `&&`).
- `4- Ano_Bissexto`: usa `ano % 100 == 0` no lugar de `!= 0` (o exercício 20 traz a versão correta).
- `25-Banco`: a mensagem de erro fala "entre 1 e 600", mas o mínimo validado é 10.

## Status e próximos passos

Concluído (exercícios de aula). Ideias:

- Corrigir os itens acima
- Tratar entrada inválida com `try/catch` de `InputMismatchException`
- GitHub Actions que compila todas as pastas, para pegar erros como o do exercício 7

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
