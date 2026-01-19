# Dados dos Atletas

Aplicação em **JavaScript** que recebe informações de atletas e calcula **categoria**, **IMC** e **média válida das notas**, conforme regras de uma competição de ginástica artística.

## Funcionalidades
- Cadastro de nome, idade, peso, altura e notas
- Cálculo da categoria do atleta
- Cálculo do IMC
- Cálculo da média válida (descarta a maior e a menor nota)
- Exibição dos dados no console

## Regras
- Categorias por idade:
  - Infantil: 9–11
  - Juvenil: 12–13
  - Intermediário: 14–15
  - Adulto: 16–30
  - Demais: Sem categoria
- IMC = peso / (altura × altura)
- Média válida calculada com as três notas centrais

## Execução
```bash
node dados-atletas.js
