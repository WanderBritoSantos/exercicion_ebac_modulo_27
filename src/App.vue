<template>
  <div class="container">
     <Header />
      <div class="quadro d-flex w-100 m-0 p-2 rounded text-white "> 
              <form action="" class=" d-flex col-12 ">
                  <div class="fontS col-3 d-flex pt-2 align-items-center ">
                        <p class=" w-100 text-center">
                           {{ val_A }} {{ operador_converdido }} {{ val_B }} = {{ res }}
                        </p>
                  </div>

                  <div style="height:100%; border:1px solid #fff; margin-right:1rem;">
                    
                  </div>

                    <div class="row  col-6">  
                        <div class="d-flex">

                              <label 
                              for="" 
                              class="d-flex align-items-center fontS">
                                Anote o valor de A aqui:
                                    <span>
                                       <img src="./assents/imagens/mao.png" alt="">
                                    </span>

                                  <input 
                                      v-model="val_A"
                                      type="number"
                                      class=" text-white text-center w-50 mt-3 padraoInput"
                                  >
                                   <span>
                                       <img src="./assents/imagens/icons8-sign-up-32.png" alt="">
                                    </span>
                               </label>     
                          </div> 

                          <div class="d-flex">

                              <label 
                              for="" 
                              class="d-flex align-items-center fontS">
                                Anote o valor de B aqui:
                                    <span>
                                       <img src="./assents/imagens/mao.png" alt="">
                                    </span>

                                  <input 
                                      v-model="val_B"
                                    
                                      type="number"
                                      class=" text-white text-center w-50 mt-3 padraoInput"
                                  >
                                   <span>
                                       <img src="./assents/imagens/icons8-sign-up-32.png" alt="">
                                    </span>
                               </label>     
                          </div>

                    </div>

                    <div   class="d-flex flex-column justify-content-center">
                     <div class="h-25 m-auto">   
                      <div class=" d-block">
                              <p class="m-0  text-center w-100">
                                <span>
                                   <img src="./assents/imagens/mao.png" class=""
                                        style="transform:rotate(90deg);" alt="">
                                </span>
                                selecione aqui a operação desejada:     
                             
                              </p>
                          </div>

                          <div class="d-flex">
                              <select @change="calucule(val_A,val_B)"
                                      v-model="operador"
                                      class="fontS1"
                                      >
                                    <option value="adic">+ Adição</option>
                                    <option value="sub">- Subtração</option>
                                    <option value="div">/ Divisão</option>
                                    <option value="mul">* Multiplicação</option>
                              </select>
                              <div class="">
                                    <p class="m-0  text-end">
                                        <span>
                                          <img src="./assents/imagens/icons8-sign-up-32.png" alt="">
                                        </span>
                                    </p>
                                </div>
                          </div>
                          </div>
                          <div class=" d-flex mt-auto">
                            
                                       <p class=" text-end">Apagar tudo </p>
                                        <button class="btn" @click="apagar()">
                                        <span>
                                          <img src="./assents/imagens/icons8-apagar-32.png" alt="">
                                        </span>
                                       
                            </button>
                          </div>

                        
                    </div>
              </form>

          

      </div>
  
  </div>

</template>

<script>
  import Header from './components/Header.vue';
 export default{
  
  data(){
    return{
      name:"calculadora_simples",
      val_A:"A",
      val_B:"B",
      res:"C",
      operador:"",
      operador_converdido:"...",
    }
  },
   components:{
    Header,
  },
  methods:{
      calucule(a,b){
          const  op={
              adic:a+b,
              sub:a-b,
              mul:a*b,
              div:a/b
                   }
           const sinal={
              adic:"+",
              sub:"-",
              mul:"*",
              div:"/"
           }        
        this.operador_converdido = (sinal[this.operador])
        if(this.operador!="" && a!="A" && b!="B"){
           this.res =op[this.operador]
        }   
      },
      apagar(){
         this.val_A="A"
         this.val_B="B"
         this.res= "C"
         this.operador=""
      }
  },
  watch:{
         val_A() {
         this.calucule(this.val_A,this.val_B)
          },
         val_B() {
          this.calucule(this.val_A,this.val_B)
          }
      }
  }
 
    
</script>

<style scoped>

    .bg-blue{
      background-color: rgb(93, 214, 230);
    }
 
  form{
      min-height:30vw;
      flex:1;
    }

    .quadro{
            min-width:600px;
            border:5px solid rgba(165, 9, 9, 0.61);
            background-color: rgb(12, 41, 5);
     }
      
  .fontS{
        font-size: 2rem;
      }

   input[type=number]::-webkit-inner-spin-button,
   input[type=number]::-webkit-outer-spin-button {
           -webkit-appearance: none;
            margin: 0;
               }

  .padraoInput{
         border:none;
         border-bottom:3px solid #b9ffa8;
         background-color: rgb(12, 41, 5);
         height:5vw;
         font-size: 2rem;
      }     

      select{
         border:none;
         border-bottom:3px solid #b9ffa8;
         background-color: rgb(12, 41, 5);
         color:#fff;
      }   

      img{
        filter: invert(90%);
      }
</style>