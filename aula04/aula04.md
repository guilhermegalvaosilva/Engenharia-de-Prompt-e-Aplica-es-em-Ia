![alt text](images/image-3.png)
![alt text](images/image-4.png)
![alt text](images/image-5.png)

Este aquivo trata-se de uma otimizaçao de prompt, usndo persona + contexto + reestrição de formato.

# Atividade: Transformando uma instrução vaga em um Prompt Mestre

## 1. Problema escolhido

Criar uma documentação simples para um projeto pessoal de verificação de CPF em JavaScript.

---

## 2. Primeira iteração (vaga)

### Prompt vago

Crie uma documentação para meu projeto de CPF em JavaScript.

### Resposta ruim

A resposta pode vir genérica, incompleta e pouco útil, por exemplo:

- Não explica o objetivo do projeto direito
- Não mostra como instalar
- Não ensina como executar
- Não informa a estrutura dos arquivos
- Não tem exemplos de uso
- Pode ficar muito curta ou confusa

### Problema da resposta

O prompt ficou muito aberto.  
Não define:

- quem deve escrever
- para quem é a documentação
- o contexto do projeto
- restrições
- formato de saída

---

## 3. Aplicando a Equação do Prompt

### Equação

**Persona + Contexto + Restrições + Formato**

### Prompt melhorado

Você é um desenvolvedor técnico especializado em documentação de projetos JavaScript para iniciantes.

Crie uma documentação README para um projeto pessoal que valida CPF usando JavaScript, HTML e CSS.

Contexto:

- O projeto foi feito para estudo
- Ele valida se o CPF digitado é válido ou inválido
- O usuário insere o CPF em um campo de formulário
- O sistema mostra o resultado na tela

Restrições:

- Use linguagem simples
- Explique como instalar e executar
- Inclua descrição das funcionalidades
- Inclua estrutura básica de pastas
- Inclua exemplo de uso
- Não invente tecnologias que não foram mencionadas

Formato:

- Responda em Markdown
- Organize com títulos e subtítulos
- Gere como se fosse um README.md pronto para GitHub

---

## 4. Resultado refinado

# Validador de CPF

## Sobre o projeto

Este é um projeto simples desenvolvido para estudo com o objetivo de validar números de CPF usando JavaScript. O usuário digita um CPF em um campo de entrada, e o sistema informa se ele é válido ou inválido.

## Funcionalidades

- Inserção de CPF em formulário
- Validação automática do número informado
- Exibição de mensagem de CPF válido ou inválido
- Interface simples e objetiva

## Tecnologias utilizadas

- HTML
- CSS
- JavaScript

## Como executar o projeto

1. Baixe ou clone este repositório
2. Abra a pasta do projeto
3. Execute o arquivo `index.html` no navegador

## Estrutura básica do projeto

```bash
/projeto-cpf
  ├── index.html
  ├── style.css
  └── script.js
```
