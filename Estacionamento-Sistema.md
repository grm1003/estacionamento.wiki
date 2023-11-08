# Estacionamento Sistema
# Introdução
O sistema proposto pelo nosso grupo é um sistema de gerenciamento de estacionamento em modelo de API Rest com Spring Boot Java com MongoDB, utilizado para aplicações web, no qual as vagas estão localizadas em 2 pisos (piso 0 e piso 1), sendo o primeiro com 50 vagas e o segundo com 30 vagas. Para que os carros possam estacionar, é necessário informar na “portaria” (informações serão passadas para o sistema) a placa, o modelo e a marca do carro e a vaga desejada, então é feita uma verificação para determinar se ela está ocupada e caso não esteja, o carro poderá ser estacionado, salvando o registro de mais um carro caso não o tenha registrado. O cliente recebe um cartão que será gerado e salvo pelo sistema que registra a hora de entrada e a informação da placa do carro, e quando ele desejar sair do estacionamento, é registrado o horário de saída e será calculado o valor que ele terá que pagar pelo período em que deixou seu automóvel estacionado. O cliente realiza o pagamento (através de cartão de crédito, cartão de débito ou pix), assim liberando o carro para sair da vaga e deixar o estacionamento.
## Motivação:
Desenvolvimento de um servidor local de gerenciamento de vagas de estacionamento que seja adaptável a vários estacionamentos e com código organizado e pronto para melhorias e extensões de funcionalidades, entregando um projeto de alto nível e de fácil manutenção e atualização, o qual preza pela praticidade e otimização do tempo gasto pelo cliente, calculando por meio de um cartão os valores a serem pagos e o tempo gasto no estacionamento, visando a fácil identificação de erros por meio de um sistema de logs e armazenamento das informações e movimentações diárias do estacionamento, sendo mais eficiente em casos de necessidade de ver os dados e problemas.
# Padrões de Projeto
 ##  Fábrica:
> Foi utilizado para centralizar a criação dos carros, colocando possibilidades de várias marcas para criação, facilitando a criação de carros e colocando elas em uma classe com somente essa responsabilidade, tornando a classe mais eficiente e concisa.
```

private HyundaiFabrica hyundai = new HyundaiFabrica();

    public Carro controiCarro(String placa, String modelo, String marca) {

        if (marca.equals("honda") || marca.equals("Honda")) {
            return honda.criaCarro(placa, modelo);
        } else {
            if (marca.equals("toyota") || marca.equals("Toyota")) {
                return toyota.criaCarro(placa, modelo);
            } else {
                if (marca.equals("Hyundai") || marca.equals("hyundai")) {
                    return hyundai.criaCarro(placa, modelo);
                } else return new Carro(placa, modelo, marca);
            }
        }
    }

```

##  Fachada:
> Foi utilizado para simplificar o Estacionamento na utilização das funcionalidades, deixando rituais/sequência de comandos prontos no Estacionamento Fachada para simplificar a utilização das funções nas camadas mais exteriores e perto do usuário. Nesse caso, criando um método único com toda a sequência de entrada de um carro no estacionamento.
```

//processo de saida de um carro no estacionamento
    @Transactional
    public Boolean saiCarro(PisoEstacionamento piso, int vaga, Cartao cartao, String tipoPagamento){
        try {
            //verifica se tem vagas preenchidas
            if(piso.ContaVagasDisponiveis() < piso.tamanhoEstacionamento()) {
                Vaga[] verif = piso.getVagas();
                if(verif[vaga].isVazia()) throw new IllegalStateException("Vaga está vazia");

                //retorna valor a ser pago e realiza pagamento
                RealizaPagamento(cartao.registrarSaida(),cartao,tipoPagamento);
                atualizaCartao(cartao);
                //verifica se foi pago se sim ele libera a vaga do carro
                if(cartao.isPago())piso.LiberaVaga(vaga);
                //salvar registro de banco de pagamento e utilização da vaga
                Logger logger = Logger.getInstance();
                logger.println("Carro saiu do estacionamento");
                notificarObserver(piso);
                return true;
            }
        }catch (Exception e){
            System.out.println("Erro: "+ e);
        }
           return false;
    }

```

##  Observer:
> Foi utilizado para notificar a entrada e saída de carros nos pisos do Estacionamento e ter o controle do número de vagas, atualizando sempre a quantidade de vagas disponíveis em cada piso.
```

public class DisplayObserver implements Observer {
    @Override
    public void update(String nome, int vagas) {
        System.out.println( nome + " Vagas Disponíveis : " + vagas );
    }
}

```

##  Singleton: 
> Foi utilizado para fazer uma classe Logger que é usada no registro das ações do Estacionamento para estar no console da aplicação para melhor identificação de possíveis erros, assim reaproveitando o objeto e evitando desperdício de memória.
```

public class Logger {
    private Logger() {} // proibir chamada new
    private static Logger instance;

    public static Logger getInstance() {
        if (instance == null) {
            instance = new Logger();
        }
        return instance;
    }

    public void println(String message) {
        System.out.println(message);
    }
}

```

##  Strategy:
> Foi utilizado para tornar o algoritmo mais “aberto” para extensões de novos tipos de pagamentos, porém fechado para modificações.
```

public class CartaoCrédito implements PagamentosStrategy{
    static final  String tipo = "Crédito";
    @Override
    public void realizarPagamento(double valor) {
        Logger logger = Logger.getInstance();
        logger.println("Pagamento via cartão de crédito de R$" + valor);
    }
}

```

# Princípios de Projeto
##  Responsabilidade Única: 
> Foi utilizado para deixar o sistema mais coeso e não misturar as finalidades dos métodos, cada método tendo apenas uma função.
```

public void definePagamento(Cartao cartao, String tipoPagamento){
        if(tipoPagamento.equals("Pix")||tipoPagamento.equals("Crédito")||tipoPagamento.equals("Débito")) {
            cartao.setTipoPagamento(tipoPagamento);
            if (tipoPagamento.equals("Pix")) cartao.setPagamentoStrategy(new Pix());
            if (tipoPagamento.equals("Crédito")) cartao.setPagamentoStrategy(new CartaoCrédito());
            if (tipoPagamento.equals("Débito")) cartao.setPagamentoStrategy(new CartaoDédito());
        }else  throw new IllegalArgumentException("Pagamento inválido") ;
    }

    public void RealizaPagamento(double valor,Cartao cartao, String tipoPagamento){
        //setar metodo de pagamento a preferencia do usuário
        definePagamento(cartao, tipoPagamento);
        //realiza o pagamento do cartao e seta cartao como pago
        cartao.realizaPagamento(valor);
    }

```

##  Segregação de Interfaces:
> Foi utilizado para deixar o sistema mais coeso e não “engessar” classes que usam interfaces; todas as interfaces são simples, pequenas e coesas e as classes que as implementam podem cumprir sua função com suas particularidades.
```

public interface Observer {
    public void update(String nome, int vagas);
}

```

##  Demeter: 
> Foi utilizado para evitar a quebra de encapsulamento e manter as informações ocultas; usado especialmente com responsabilidade, pois ainda restaram cadeias de chamadas que não podiam ser desfeitas, caso contrário alteraria o funcionamento do sistema.
```

@Override
    public void notificarObserver( PisoEstacionamento pisos) {
        for (Observer a: observers){
            a.update(pisos.getNome(), pisos.ContaVagasDisponiveis());

        }
    }

```

## Prefira Composição à Herança: 
> Foi utilizado para não correr risco de haver o uso impróprio de herança.
```

public class Estacionamento{
    ArrayList<PisoEstacionamento> pisos;

    public Estacionamento() {
        EstacionamentoFachada estacionamentoFachada = new EstacionamentoFachada();
        this.pisos = estacionamentoFachada.estacionamentoAbre(new ArrayList<>());
    }

    public ArrayList<PisoEstacionamento> getPisos() {
        return pisos;
    }

}

```

# Framework

 O framework utilizado foi o framework Spring Boot, utilizado para facilitar o começo do desenvolvimento da aplicação, tendo uma criação de projeto mais fácil com a possibilidade da utilização de várias dependências que apoiam e suportar melhor o desenvolvimento do sistema e auxilia na conexão com o banco de dados. Como a ideia era um estacionamento, para calcular o tempo que o carro ficaria no estacionamento houve a necessidade da aplicação subir um servidor para poder continuar rodando e guardando as vagas preenchidas e disponíveis, além de possibilidade de salvar a data de entrada, a data de saída e após isso calcular o valor a ser pago pelo tempo. Depois de utilizar esse framework percebe-se que nas vantagens está a facilitação de desenvolvimento e injeção de dependências facilitadoras e úteis; uma das  desvantagens é que o framework possui uma sequência de padrões e estruturas muito bem definidas e para alguns projetos se torna muito complexo alterá-las para eles terem a funcionalidade desejada, além da grande complexidade oculta, na qual em casos de erros internos no sistema, não conseguimos identificar muito bem o que causou, pois a complexidade está “escondida”.
```

@SpringBootApplication
public class EstacionamentoApplication {

	public static void main(String[] args) {
		SpringApplication.run(EstacionamentoApplication.class, args);
	}

}

```

# Conclusão
Foi mais difícil do que achávamos incorporar os padrões de projeto no nosso sistema, pois tivemos que criar novas funções para que eles tivessem alguma utilização devido ao tema do projeto. Os princípios de projeto foram mais fáceis de integrar por que são a base dos padrões de projeto. Tivemos um pouco de dificuldade com a conexão com o banco de dados pela estrutura robusta do Spring, foi demorado mas conseguimos fazer ela funcionar, além disso tivemos dificuldades em relação a algumas injeções de dependência do Spring, pois algumas _notations_ só aceitam injeção de objetos com construtor sem parâmetros, o que fomos descobrir após vários testes, além de dificuldade com as _requests_ que davam erro na desserialização do Json para objeto, para poder utilizar os dados no sistema.

## Autores:
> Andressa Oliveira Bernardes - 12121BSI201 |
> Elton Calebe Martins Prates - 11911BSI215 |
> Gabriel Rezende Machado - 12121BSI217 |
> Guilherme Martins de Oliveira - 12121BSI202
