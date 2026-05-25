![alt text](images/image.png)
![alt text](images/image-2.png)

Aplicação Prática: do conceito ao resultado (Perguntas sobre a matéria)

# Aplicação Prática: do conceito ao resultado (30/03)

## 1. Abordagem: DIRETO

**Foco em funcionalidade e clareza para o usuário.**

### Python

```python
def calcular_media(notas):
    if not notas:
        return 0
    return sum(notas) / len(notas)

def main():
    notas = []
    print("--- Calculadora de Média ---")
    print("Digite as notas (ou um número negativo para encerrar):")

    while True:
        try:
            entrada = float(input(f"Nota {len(notas) + 1}: "))

            if entrada < 0:
                break

            if 0 <= entrada <= 10:
                notas.append(entrada)
            else:
                print("Por favor, digite uma nota entre 0 e 10.")
        except ValueError:
            print("Entrada inválida. Digite apenas números.")

    if notas:
        media = calcular_media(notas)
        print(f"\nNotas inseridas: {notas}")
        print(f"A média final do aluno é: {media:.2f}")

        # Lógica de aprovação simples
        if media >= 7:
            print("Status: Aprovado")
        else:
            print("Status: Reprovado")
    else:
        print("Nenhuma nota foi registrada.")

if __name__ == "__main__":
    main()


    def calcular_media(notas):
    """Calcula a média aritmética de uma lista de notas."""
    if not notas:
        return 0
    return sum(notas) / len(notas)

def obter_notas():
    """Solicita as notas ao usuário com tratamento de erros."""
    notas = []
    print("--- Sistema de Notas ---")
    print("Digite as notas (ou 's' para sair e calcular):")

    while True:
        entrada = input("Digite uma nota: ").strip().lower()

        if entrada == 's':
            break

        try:
            nota = float(entrada)
            if 0 <= nota <= 10:
                notas.append(nota)
            else:
                print("Por favor, digite uma nota entre 0 e 10.")
        except ValueError:
            print("Entrada inválida! Digite um número ou 's' para sair.")

    return notas

def main():
    notas_aluno = obter_notas()

    if notas_aluno:
        media = calcular_media(notas_aluno)
        status = "Aprovado" if media >= 7 else "Reprovado"

        print("\n" + "=" * 20)
        print(f"Quantidade de notas: {len(notas_aluno)}")
        print(f"Média Final: {media:.2f}")
        print(f"Status: {status}")
        print("=" * 20)
    else:
        print("\nNenhuma nota foi registrada.")

if __name__ == "__main__":
    main()


    def calcular_media():
    notas = []
    while True:
        entrada = input("Digite uma nota (ou 'fim' para calcular): ").strip().lower()
        if entrada == 'fim':
            break
        try:
            nota = float(entrada)
            notas.append(nota)
        except ValueError:
            print("Entrada inválida. Digite um número.")

    if not notas:
        print("Nenhuma nota registrada.")
        return

    media = sum(notas) / len(notas)
    print(f"Quantidade de notas: {len(notas)}")
    print(f"Média final: {media:.2f}")

 if __name__ == "__main__":
     calcular_media()
 Aplicação Prática: do conceito ao resultado (Perguntas sobre a matéria)
 ```
