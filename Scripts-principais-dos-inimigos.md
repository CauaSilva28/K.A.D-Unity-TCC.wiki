# Script inimigos

## Inimigos principais

Os inimigos são movimentados através da propriedade "NavMeshAgent" do Unity, sendo encaminhado na direção de um determinado objeto (Personagens), evitando quaisquer obstáculo dentro da sua área de movimento.

``` C#
    private void MovimentoInimigo(){
        if(!perseguindoPlayer){
            navMeshAgent.SetDestination(notPersonagem.position);
        }
        else{
            navMeshAgent.SetDestination(personagem[persoSelecionado.numPerso].GetComponent<Transform>().position);
        }

        if (!sofrendoAcao)
        {
            if (navMeshAgent.speed >= velocidadeInimigo-10)
            {
                anim.SetInteger("transition", 1);
            }
            else if (navMeshAgent.speed <= 0)
            {
                anim.SetInteger("transition", 0);
            }
        }
    }
```

``` C#
    void AtacarPlayer(){
        if(vidaInimigo > 0 && !recuando && !foraColisao && EstaOlhandoParaPersonagem()){
            if(persoSelecionado.numPerso == 1){
                vidaPerso.value -= dano - 0.05f;
            }
            else{
                vidaPerso.value -= dano;
            }

            SomDanoPlayer[persoSelecionado.numPerso].Play();
        }
    }
```