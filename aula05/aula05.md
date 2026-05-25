![alt text](images/image-1.png)

Essa atividade é focada em refinamento de prompt, e em como os comandos estruturados e diretos impactam no resultado do agente de IA.

# Atividade Prática: Calculadora e Conversão de Moedas

## Comparação empírica de resultados e ajuste progressivo para precisão

### Tema escolhido

Desenvolver uma solução capaz de:

- realizar operações básicas de uma calculadora;
- converter valores entre moedas diferentes.

---

## 1. Definir uma tarefa complexa de desenvolvimento ou análise de sistemas

Criar uma aplicação simples que funcione como **calculadora** e também como **conversor de moedas**.

A aplicação deve permitir:

- somar, subtrair, multiplicar e dividir;
- informar um valor em uma moeda de origem;
- converter esse valor para outra moeda;
- exibir o resultado de forma clara e organizada.

Exemplo:

- Entrada: `100 BRL para USD`
- Saída: `100 reais = 19,80 dólares`  
  _(valor apenas ilustrativo)_

---

## 2. Construir três variações de prompt

### Prompt 1 — Vago

Crie uma calculadora com conversão de moedas.

### Prompt 2 — Intermediário

Crie um programa que funcione como calculadora básica e também converta moedas. Ele deve permitir soma, subtração, multiplicação e divisão, além de converter valores entre real, dólar e euro.

### Prompt 3 — Altamente estruturado

Crie um programa em Python com menu interativo contendo:

1. **Calculadora básica**
   - soma
   - subtração
   - multiplicação
   - divisão

2. **Conversor de moedas**
   - converter entre BRL, USD e EUR
   - pedir ao usuário:
     - valor
     - moeda de origem
     - moeda de destino
   - usar taxas de câmbio definidas no próprio código
   - mostrar o resultado com 2 casas decimais

3. **Requisitos adicionais**
   - validar entradas inválidas
   - impedir divisão por zero
   - permitir repetir operações até o usuário escolher sair
   - organizar o código com funções

---

## 3. Executar as três variações contra os mesmos inputs idênticos

### Entrada de teste 1

- Operação: soma
- Valores: `10` e `5`

### Entrada de teste 2

- Operação: divisão
- Valores: `8` e `2`

### Entrada de teste 3

- Conversão:
  - valor: `100`
  - moeda de origem: `BRL`
  - moeda de destino: `USD`

### Entrada de teste 4

- Conversão:
  - valor: `50`
  - moeda de origem: `EUR`
  - moeda de destino: `BRL`

---

## 4. Avaliar a precisão gerada usando a matriz formal de métricas

| Critério                     | Prompt 1 | Prompt 2 | Prompt 3  |
| ---------------------------- | -------- | -------- | --------- |
| Entregou calculadora         | Parcial  | Sim      | Sim       |
| Entregou conversão de moedas | Parcial  | Sim      | Sim       |
| Organização do código        | Baixa    | Média    | Alta      |
| Tratamento de erros          | Não      | Parcial  | Sim       |
| Clareza da saída             | Média    | Boa      | Muito boa |
| Precisão do resultado        | Média    | Boa      | Excelente |

---

## 5. Conclusão

Ao comparar os três prompts, percebe-se que quanto mais detalhado e estruturado o comando, melhor tende a ser o resultado gerado.  
O **Prompt 1** é muito genérico e pode gerar respostas incompletas.  
O **Prompt 2** já direciona melhor a tarefa.  
O **Prompt 3** apresenta maior precisão, organização e confiabilidade, pois define claramente o que deve ser feito.

---

## Exemplo de código em Python

```python
def calculadora():
    print("\nCalculadora")
    print("1 - Soma")
    print("2 - Subtração")
    print("3 - Multiplicação")
    print("4 - Divisão")

    opcao = input("Escolha a operação: ")
    n1 = float(input("Digite o primeiro número: "))
    n2 = float(input("Digite o segundo número: "))

    if opcao == "1":
        print("Resultado:", n1 + n2)
    elif opcao == "2":
        print("Resultado:", n1 - n2)
    elif opcao == "3":
        print("Resultado:", n1 * n2)
    elif opcao == "4":
        if n2 != 0:
            print("Resultado:", n1 / n2)
        else:
            print("Erro: divisão por zero.")
    else:
        print("Opção inválida.")


def converter_moeda():
    taxas = {
        "BRL": 1.0,
        "USD": 5.05,
        "EUR": 5.45
    }

    print("\nConversor de Moedas")
    valor = float(input("Digite o valor: "))
    origem = input("Moeda de origem (BRL, USD, EUR): ").upper()
    destino = input("Moeda de destino (BRL, USD, EUR): ").upper()

    if origem in taxas and destino in taxas:
        valor_em_brl = valor * taxas[origem] if origem != "BRL" else valor
        if destino == "BRL":
            convertido = valor_em_brl
        else:
            convertido = valor_em_brl / taxas[destino]
        print(f"Valor convertido: {convertido:.2f} {destino}")
    else:
        print("Moeda inválida.")


while True:
    print("\nMenu Principal")
    print("1 - Calculadora")
    print("2 - Conversão de moedas")
    print("3 - Sair")

    escolha = input("Escolha uma opção: ")

    if escolha == "1":
        calculadora()
    elif escolha == "2":
        converter_moeda()
    elif escolha == "3":
        print("Encerrando o programa.")
        break
     else:
         print("Opção inválida.")
 ```
