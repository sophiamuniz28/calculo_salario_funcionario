# Cálculo de Salário de Funcionário

Este programa em **Python** calcula o salário de um funcionário com base no valor da hora trabalhada e no número de horas mensais. Além do salário bruto, o programa calcula os descontos de **INSS** e **taxa sindical**, mostrando também o salário líquido.

## Funcionalidades

- Recebe como entrada:
  - Valor ganho por hora (em reais)
  - Número de horas trabalhadas no mês
- Calcula:
  - Salário bruto
  - Contribuição ao INSS (8% do salário bruto)
  - Taxa sindical (5% do salário bruto)
  - Salário líquido (salário bruto menos descontos)
- Mostra os resultados formatados com duas casas decimais, cada um em uma linha.

## Como Executar

1. Clone ou faça o download deste repositório.  
2. Abra o terminal na pasta do arquivo.  
3. Execute o programa com Python:
```bash
python salario_funcionario.py


## **Arquivo Python: `salario_funcionario.py`**  

valor_hora = float(input())
numero_horas_mensais = int(input())

valor_salario_bruto = valor_hora * numero_horas_mensais
valor_inss = valor_salario_bruto * 0.08
taxa_sindical = valor_salario_bruto * 0.05
salario_liquido = valor_salario_bruto - (valor_inss + taxa_sindical)

print(f"{valor_salario_bruto:.2f}")
print(f"{valor_inss:.2f}")
print(f"{taxa_sindical:.2f}")
print(f"{salario_liquido:.2f}")


