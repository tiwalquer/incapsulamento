class
class carro{


   private String marca;
   private int velociade;
   private String modelo;
   private int idade;


   public carro(String modelo, String marca, int velociade, int idade){ // construtor
       this.modelo = modelo;
       this.marca = marca;
       this.velociade = velociade;
       this.idade = idade;


   }
   public carro setModeloNovo(String modelo){  //so tem como retorna as coisas de 'carro' / 'set' muda o dado inicial, da classe : do constructor
       this.modelo = modelo;
       return this;
   }
   public int getVelociade(){


       return velociade;
   }


}

main
class Main{
   public static void main(String[] args){
       //carro OCarro = new carro(); // por partes/ o 'carro' define o tipo de coisa que  aquela variavel(ate entao) pode receber e deve/ 'OCarro' nome da variavel/ 'new' um novo/ 'carro()' chama a classe,


       carro car = new carro("fusca" , "turbo", 100, 5);


       car.setModeloNovo("monza");  //muda o model do construtor


       car.getVelociade();
       System.out.println(car.getVelociade());
   }


}
