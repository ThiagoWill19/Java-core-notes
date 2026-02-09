🇧🇷 Português | [🇺🇸 English](README.en.md)

# Stack vs Heap em Java: entendendo memória além do “funciona”

Quando falamos de Java, **stack** e **heap** aparecem o tempo todo — em entrevistas, erros em produção, discussões sobre performance e GC.  
Mesmo assim, muita gente usa esses conceitos sem realmente entender **como a memória é organizada** e **por que isso importa**.

---

## 📌 Visão geral rápida

- **Stack** → memória de execução, por thread
- **Heap** → memória de objetos, compartilhada
- **Referências** → ponte entre stack e heap

Entender isso evita bugs silenciosos e melhora decisões de design.

---

## 🧠 O que é a Stack

A Stack (pilha) é uma região de memória **reservada para armazenar dados locais como valores primitivos e referências de objetos**. Utilizando uma estrutura LIFO (Last in First Out), a stack cresce e diminui conforme métodos são chamados e retornam.

Características principais:
- Cada thread possui sua própria stack
- Estrutura LIFO (Last In, First Out)
- Armazena:
  - variáveis locais
  - parâmetros de métodos
  - referências para objetos
- Criação e liberação automáticas
- Muito rápida

Exemplo:

```java
void metodo() {
    int x = 10;
}
```

Nesse caso:
- `x` é uma variável local
- vive apenas durante a execução do método
- é removida automaticamente ao final

---

## 🧠 O que é o Heap

Heap é uma região de memória onde ficam os objetos. **Um objeto vive no heap enquanto existir uma referência alcançável apontando para ele**. Um objeto pode ter mais de uma referência apontando para ele. Se um objeto ficar sem referência que aponte para ele, então ele é qualificado para o Garbage Collector eliminá-lo para liberar espaço no heap.

Características principais:
- Compartilhado entre todas as threads
- Armazena instâncias de objetos e arrays
- Gerenciado pelo Garbage Collector
- Tempo de vida não é determinístico

Exemplo:

```java
Pessoa p = new Pessoa();
```

Aqui:
- o objeto `Pessoa` é criado no **heap**
- a variável `p` é apenas uma **referência**

---

## 🔗 Stack e Heap juntos: o papel das referências

Esse é um ponto **fundamental**:

```java
Pessoa p = new Pessoa();
```

- `p` → referência armazenada na **stack**
- `new Pessoa()` → objeto criado no **heap**

A stack **nunca guarda o objeto em si**, apenas o endereço de onde ele está no heap.

Esse detalhe explica:
- funcionamento do GC
- passagem de parâmetros
- aliasing de objetos

---

## ⚖️ Comparação direta

| Stack | Heap |
|------|------|
| Por thread | Compartilhado |
| Variáveis locais | Objetos |
| Vida curta | Vida indefinida |
| Muito rápida | Mais custosa |
| Sem GC | Gerenciado por GC |

---

- Objetos vivem no **heap**
- A stack é limpa automaticamente
- `StackOverflowError` ocorre por **excesso de chamadas recursivas**
- `OutOfMemoryError` geralmente envolve o **heap**

---

## 🚨 StackOverflowError vs OutOfMemoryError

### StackOverflowError
- Crescimento excessivo da call stack
- Recursão sem condição de parada
- Stack pequena demais

### OutOfMemoryError
- Heap cheio
- Objetos retidos
- Vazamentos de memória

São problemas **diferentes**, com causas diferentes.

---

## 🎯 Por que isso importa na prática

- Escrita de código mais previsível
- Análise de problemas de performance
- Leitura de logs e stack traces
- Compreensão do GC
- Concorrência e segurança de threads

É base para entender:
- ciclo de vida de objetos
- referências fracas
- escape analysis
- tuning de JVM

---

>> por: Thiago Pompeu
