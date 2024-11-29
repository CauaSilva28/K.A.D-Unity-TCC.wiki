<div align="center">

 # Script Personagens

 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/imgPersonagens.jpg" height="300px" />
</div>

## Movimentação

```C#
   private void Movimentacao(){
      if (Input.GetKey(KeyCode.W) && Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.S) && Input.GetKey(KeyCode.LeftShift))
      {
          if(!cansou){
              tempoDescanco = 0f;
              staminaPerso.value -= valorDesgaste * Time.deltaTime;
              velocidade = velocidadeCorrida;
              correndo = true;
          }
          else{
              velocidade = velocidadeAndando;
          }
      }
      else
      {
          velocidade = velocidadeAndando;
          correndo = false;
      }

      //Stamina-------------------------------------
      if(staminaPerso.value <= 0){
          cansou = true;
      }
      else{
          cansou = false;
      }

      if(!correndo && !isDashing){
          RecuperarStamina();
      }

      // Movimentacao-------------------------------
      moveDirection = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical")) * velocidade;
      moveDirection = transform.TransformDirection(moveDirection);
   }
```
O movimento do personagem é controlado por um Character Controller e utiliza as teclas W, A, S e D para se deslocar. Caso o jogador pressione uma tecla de movimento junto com "Left Shift", o personagem começa a correr. Durante a corrida, a barra de energia (stamina) do personagem diminui continuamente até o jogador parar ou até a energia chegar a zero.

Quando o personagem para de correr, a barra de energia começa a se regenerar após um tempo de descanso. Se a barra de energia atingir zero, a corrida é automaticamente cancelada, e o personagem retorna à velocidade normal de caminhada.

## Animações