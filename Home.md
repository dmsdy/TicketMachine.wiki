## Wiki - Ticket Machine

### Introdução
O **Ticket Machine** é um sistema voltado para as estações de trem que possuem máquinas automáticas de venda de bilhetes. Essas máquinas permitem que um cliente insira uma quantia de dinheiro, representada por uma única nota de papel-moeda, para comprar bilhetes e receber troco quando necessário. O sistema também mantém um registro do valor total coletado durante a operação.

---

### 1. Requisitos

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

#### 1.1 Catálogo dos Atores

| Ator     | Descrição                              |
|----------|----------------------------------------|
| Cliente  | Usuário da máquina de vender bilhetes. |

---

### 1.2 Diagrama dos Casos de Uso

![Diagrama_dos_Casos_de_Uso](https://github.com/dmsdy/TicketMachine/blob/master/IMG/IMG-Diagrama_dos_Casos_de_Uso.png)

---

### 1.3 Especificação dos Casos de Uso

#### 1.3.1 CSU01 – Inserir dinheiro

- **Identificador**: CSU01  
- **Nome**: Inserir dinheiro  
- **Ator**: Cliente  
- **Sumário**: Uma quantia de dinheiro é inserida na máquina, representada por uma nota de papel-moeda.
- **Complexidade**: Médio  
- **Pós-condição**: O valor inserido é adicionado ao saldo total disponível.

**Fluxo Principal**:
1. O Cliente insere uma nota de papel-moeda.
2. O Sistema mostra uma mensagem informando para o cliente aguardar.
3. O Sistema valida a nota de papel-moeda.
4. O Sistema adiciona o valor ao saldo disponível.
5. O Sistema informa que a nota foi aceita.
6. O Sistema informa o saldo atual.

**Fluxo de Exceção**:
- Se a nota não for validada, o Sistema devolve a nota e o cliente pode tentar novamente.

---

#### 1.3.2 CSU02 – Solicitar bilhete

- **Identificador**: CSU02  
- **Nome**: Solicitar bilhete  
- **Ator**: Cliente  
- **Sumário**: Um bilhete de transporte é impresso.  
- **Complexidade**: Fácil  
- **Pós-condição**: Um bilhete é impresso e o valor é debitado do saldo disponível.

**Fluxo Principal**:
1. O Cliente solicita a impressão de um bilhete.
2. O Sistema verifica o saldo e emite o bilhete.
3. O Sistema informa o saldo atual.

**Fluxo de Exceção**:
- Se o saldo for insuficiente, o Sistema informa o cliente e volta ao estado anterior.

---

#### 1.3.3 CSU03 – Solicitar troco

- **Identificador**: CSU03  
- **Nome**: Solicitar troco  
- **Ator**: Cliente  
- **Sumário**: O troco é devolvido ao cliente.  
- **Complexidade**: Fácil  
- **Pós-condição**: O troco é devolvido e o saldo é zerado.

**Fluxo Principal**:
1. O Cliente solicita o troco.
2. O Sistema verifica o saldo e devolve o troco em notas.
3. O Sistema zera o saldo e informa o cliente.

---

### 2. Projeto Orientado a Objetos

#### 2.1 Diagrama de Classes Principal

![Diagrama_de_Classes_Principa](https://github.com/dmsdy/TicketMachine/blob/master/IMG/IMG-Diagrama_de_Classes_Principal.png)

---

#### 2.2 Diagrama de Classes de Interação

![Diagrama_de_Classes_de_interação](https://github.com/dmsdy/TicketMachine/blob/master/IMG/IMG-Diagrama_de_Classes_de_intera%C3%A7%C3%A3o.png)

---

#### 2.3 Diagrama de Sequência – Inserir Dinheiro

![IMG-Diagrama_de_Sequência(Inserir dinheiro)](https://github.com/dmsdy/TicketMachine/blob/master/IMG/IMG-Diagrama_de_Sequ%C3%AAncia(Inserir%20dinheiro).png)

---

#### 2.4 Diagrama de Sequência – Solicitar Bilhete

![IMG-Diagrama_de_Sequência(Solicitar bilhete)](https://github.com/dmsdy/TicketMachine/blob/master/IMG/IMG-Diagrama_de_Sequ%C3%AAncia(Solicitar%20bilhete).png)

---

#### 2.5 Diagrama de Sequência – Solicitar Troco

![IMG-Diagrama_de_Sequência(Solicitar troco)](https://github.com/dmsdy/TicketMachine/blob/master/IMG/IMG-Diagrama_de_Sequ%C3%AAncia(Solicitar%20troco).png)

---

### Observações
Os diagramas acima representam o fluxo principal dos casos de uso e podem não incluir todos os fluxos alternativos.
