# Caso de uso em teste: addDotIfAbbreviation(String name)


## Tabela de Decisões/Condições
| D | Condição | Condição Válida | Condição Inválida |
|---|----------|-----------------|-------------------|
| 40 | name == null | name == null | name != null |
| 40 | name == ‘’ | name == ‘’ | name.isEmpty == false |
| 52 | i > 0 | i > 0 | i <= 0 |
| 58 | currentChar == '.' | currentChar == '.' | currentChar != '.' |
| 60 | i + 1 < name.length() && Character.isUpperCase(name.charAt(i + 1) | i + 1 < name.length() && Character.isUpperCase(name.charAt(i + 1) | i + 1 >= name.length() | Character.isUpperCase(name.charAt(i + 1) == false |
| 66 | !currentIsUppercaseLetter == true | !currentIsUppercaseLetter == true | !currentIsUppercaseLetter == false |
| 72 | lastIsLowercaseLetter == true | lastIsLowercaseLetter == true | lastIsLowercaseLetter == false |
| 77 | (i + 1) >= name.length() | (i + 1) >= name.length() | (i + 1) < name.length() |
| 84 | ‘-’ == nextChar | ‘-’ == nextChar | ‘-’ != nextChar |
| 89 | ‘.’ == nextChar | ‘.’ == nextChar | ‘.’ != nextChar |
| 100 | Character.isWhitespace(furtherChar) | Character.isWhitespace(furtherChar) == true | Character.isWhitespace(furtherChar) == false |
| 100 | (furtherChar == '-') | (furtherChar == '-') == true | (furtherChar == '-') == false |
| 100 | (furtherChar == '~') | (furtherChar == '~') == true | (furtherChar == '~') == false |
| 100 |(furtherChar == '.') | (furtherChar == '.') == true | (furtherChar == '.') == false |
| 106 | !furtherIsUppercaseLetter | !furtherIsUppercaseLetter == true |!furtherIsUppercaseLetter == false |
| 111 |nextWordIsUppercase | nextWordIsUppercase == true | Palavra composta em que segunda palavra não se inicia com letra maiúscula |
| 112 | Character.isWhitespace(furtherChar) | Character.isWhitespace(furtherChar) == true | Character.isWhitespace(furtherChar) == false |
| 114 | Character.isWhitespace(furtherChar) == false | Palavra seguinte referente a atual for maiúscula com abreviação dupla | Palavra seguinte referente a atual for minúscula |


## Casos de Teste
|  Caso de Teste   |  Entrada  |  Saída Esperada  |
|------------------|-----------|------------------|
|  4  |  name = null  |  null  |
|  5  |  name = “”  |  “”  |
|  6  |  name = “asdf”  |  ”asdf”  |
|  7  |  name = “a”  |  “a”  |
|  8  |  name = “A-melia”  |  “A.-melia”  |
|  9  |  name = “AmeliA”  |  “AmeliA”  |
|  10  |  name = “Ameli A”  |  "Ameli A.”  |
|  11  |  name = “Ameli ”  |  “Ameli”  |
|  12  |  name = “Ameli AA”  |  “Ameli A. A.”  |
|  13  |  name = “1”  |  “1”  |
|  14  |  name = “1 23”  |  “1 23”  |


