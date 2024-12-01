<div align="center">

 # Script fase 4

 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/imgFase4KadNova.jpg" height="400px" />
</div>

## Area Portao

```C#
    void Update()
    {
        if(vidaObjeto.value <= 0){
            somDestruindo.SetActive(true);
            particulaFumaca.Play();
            StartCoroutine(fimDeJogo());
        }
    }

    IEnumerator fimDeJogo(){
        spawnInimigos.GetComponent<SpawnarInimigos>().DesabilitarScriptsInimigos();
        player[selecaoPerso.numPerso].GetComponent<Movimento>().perdendo = true;
        PlayerPrefs.SetInt("Fase4Completa", 1);

        yield return new WaitForSeconds(1f);

        Destroy(portao);

        yield return new WaitForSeconds(1f);

        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(8f);

        SceneManager.LoadScene("Fase5");
    }

    void OnTriggerEnter(Collider other){
        if(other.gameObject.CompareTag("Player")){
            spawnInimigos.SetActive(true);
        }
    }
```

Este script gerencia a interação com um portão que, quando destruído, leva à transição para a próxima fase do jogo. Quando a vida do objeto, representado pela variável vidaObjeto, chega a zero, o portão é destruído, ativando um som de destruição e uma partícula de fumaça. Após a destruição, o script desativa os inimigos na área e marca a fase como completada. Uma animação de transição é iniciada, e após alguns segundos, a próxima fase (Fase 5) é carregada. Além disso, o script ativa o spawn de inimigos assim que o jogador entra na área de colisão com o portão. Esse fluxo garante a progressão do jogo ao vincular a destruição do portão à transição para o próximo nível, enquanto controla os efeitos visuais e sonoros.