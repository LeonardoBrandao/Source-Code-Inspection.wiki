Classe TicketMachine.

Em seu construtor recebe o valor cobrado pelo ticket.
Atributo ```java protected int saldo``` guarda o saldo total inserido pelo usuário.

### inserir(int quantia)
```java
public void inserir(int quantia) {
        try {
            boolean achou = false;

            for (int i = 0; i < papelMoeda.length && !achou; i++) {
                if (papelMoeda[i] == quantia) {
                    achou = true;
                    System.out.println("Moeda aceita!");
                }
            }

            if (!achou) {
                throw new PapelMoedaInvalidaException();
            }
            this.saldo += quantia;

        } catch (PapelMoedaInvalidaException e) {
            System.out.println("Sua nota não foi aceita! Por favor retirar! "
                    + "Digite 1 para informar que retirou sua nota!!");
            int retirou = in.nextInt();

            while (retirou != 1) {
                System.out.println("Por favor retirar a nota!");
                retirou = in.nextInt();
            }
        }
    }
```
Checa se o papel moeda inserido é valido. Se sim, é adicionado o valor do papel moeda ao saldo disponível para o usuário. Caso o papel moeda não for aceito, ele será devolvido.

### getSaldo()
```java
public int getSaldo() {
        return saldo;
    }
```
Retorna o valor atual do saldo.

### getTroco()
```java
public void getTroco() {
        if(this.saldo > 0) {
            System.out.println("Troco devolvido, retire seus R$" + this.saldo + " na máquina.");
            this.saldo = 0;
        } else {
            System.out.println("Não há troco para ser retirado.");
        }
    }
```
Devolve o saldo disponivel para o usuário se houver saldo para troco e zera o saldo.

### imprimir()
```java
public String imprimir() throws SaldoInsuficienteException{
        try {
            if (saldo < valor) {
                throw new SaldoInsuficienteException("Seu saldo é menor que o valor do Ticket!");
            }
            
            this.saldo -= this.valor;
                        
            String result = "*****************\n";
            result += "Retire seu bilhete!\n";
            result += "*****************\n";
            result += "Saldo restante:\n";
            result += "*** R$ " + saldo + ",00 ***\n";
            result += "*****************\n";
            return result;
            
        } catch (SaldoInsuficienteException e) {
            System.out.println(e.getMessage());
            return null;
        }
    }
```
Imprime um bilhete e desconta seu valor do saldo atual. Se não houver saldo para impressão do bilhete uma mensagem de erro é exibida.