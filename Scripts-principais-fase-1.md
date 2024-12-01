<div align="center">

  # Scripts principais fase 1

  <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/telaFase1.jpg" height="400px" />

</div>

## Coleta de itens

```C#
    void Update()
    {
        if(itensColetados >= 6){
            if(!ativouFala){
                areaFalaColetaItens.SetActive(true);
                ativouFala = true;
            }
            barraVidaKombi.SetActive(true);
            barraConserto.SetActive(true);

            if(!perdendo){
                barraConserto.GetComponent<Slider>().value += 0.006f * Time.deltaTime;
            }

            if(!aconteceuEnumerator){
                StartCoroutine(textoInimigos());
            }

            spawnarInimigos.SetActive(true);
        }
        else{
            textosObjetivo.texto = "Procure os itens necessários para o conserto: " + itensColetados + "/6";
        }

        if (podeColetar && Input.GetKey(KeyCode.F))
        {
            somColetouItem.Play();
            itensColetados++;
            Destroy(itemParaColetar);
            podeColetar = false;
            scriptAparecerTeclas.aparecer = false;
        }
    }

    private void OnTriggerEnter(Collider other){
        if(other.gameObject.CompareTag("Itens")){
            scriptAparecerTeclas.aparecer = true;
            scriptAparecerTeclas.texto = "Aperte \"F\" para coletar o item";
            podeColetar = true;
            itemParaColetar = other.gameObject;
        }
    }

    private void OnTriggerExit(Collider other){
        if(other.gameObject.CompareTag("Itens")){
            scriptAparecerTeclas.aparecer = false;
            podeColetar = false;
            itemParaColetar = null;
        }
    }

    IEnumerator textoInimigos(){
        textosObjetivo.texto = "Proteja Seu Zé dos inimigos";

        yield return new WaitForSeconds(10f);

        textosObjetivo.aparecerTexto = false;
        aconteceuEnumerator = true;
    }
```

Este script controla o processo de coleta de itens necessários para consertar a Kombi. O jogador coleta itens ao interagir com objetos específicos no cenário, ativando uma mensagem que instrui a pressionar uma tecla para coletar. A cada item coletado, o progresso é registrado e exibido. Quando o jogador coleta todos os 6 itens, a barra de conserto e a barra de vida da Kombi são ativadas, e inimigos começam a aparecer. Além disso, o script exibe uma mensagem indicando a necessidade de proteger o personagem "Seu Zé" dos inimigos enquanto o conserto é realizado.

## Area da kombi

```C#
    void Update()
    {
        if (iniciarConserto)
        {
            ConsertoKombi();
        }

        if(barraVidaKombi.value <= 0){
            spawnInimigo.DesabilitarScriptsInimigos();
            StartCoroutine(KombiDestruida());
        }

        if(barraConserto.value >= 1){
            if(!apareceuFalaFim){
                areaFalaSeuZeFim.SetActive(true);
                apareceuFalaFim = true;
            }
            textoObjetivo.aparecerTexto = true;
            textoObjetivo.texto = "Corra para a Kombi!";

            finalizouConserto = true;
        }

        if(iniciarCutsceneFim){
            FimDeJogo();
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            if(!iniciouConserto){
                scriptAparecerTeclas.aparecer = true;
                scriptAparecerTeclas.texto = "Aperte \"F\" para iniciar o conserto";
            }

            if(finalizouConserto){
                scriptAparecerTeclas.aparecer = true;
                scriptAparecerTeclas.texto = "Aperte \"F\" para entrar na Kombi";
            }
        }

        if (other.gameObject.CompareTag("inimigo"))
        {
            audioKombi.PlayOneShot(somDanoKombi);
        }
    }

    private void OnTriggerStay(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            if (Input.GetKey(KeyCode.F))
            {
                if(!iniciouConserto){
                    iniciarConserto = true;
                }

                if(finalizouConserto){
                    iniciarCutsceneFim = true;
                }
            }
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            if(!iniciouConserto || finalizouConserto){
                scriptAparecerTeclas.aparecer = false;
            }
        }
    }

    IEnumerator KombiDestruida(){
        pauseJogo.perdendo = true;
        cameraKombi.SetActive(true);
        cameraPlayer.SetActive(false);
        player.GetComponent<ColetarItens>().perdendo = true;
        velho.SetActive(false);
        player.GetComponent<Movimento>().perdendo = true;
        player.GetComponent<Atacar>().enabled = false;
        player.GetComponent<AnimacoesPerso>().enabled = false;
        player.GetComponent<CurarVida>().enabled = false;
        player.GetComponent<Rigidbody>().isKinematic = true;
        player.GetComponent<Animator>().SetInteger("transition", 0);

        GetComponent<Collider>().enabled = true;

        yield return new WaitForSeconds(3f);

        fogoKombi.SetActive(true);
        somExplosao.SetActive(true);
        explosaoKombi.SetActive(true);

        yield return new WaitForSeconds(5f);

        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(5f);

        somGameOver.SetActive(true);
        Cursor.lockState = CursorLockMode.None;
        telaGameOver.SetActive(true);
        telaGameOver.GetComponent<Animator>().SetBool("surgir", true);

        yield return new WaitForSeconds(1f);

        AudioListener.volume = 0;
    }

    private void FimDeJogo(){
        SeuZeDirigindo.SetActive(true);
        player.GetComponent<Movimento>().perdendo = true;
        pauseJogo.perdendo = true;
        spawnInimigo.DesabilitarScriptsInimigos();
        objetosCanvas.SetActive(false);
        vidaKombi.SetActive(false);
        player.SetActive(false);
        velho.SetActive(false);
        gameObject.SetActive(false);
        cutsceneFim.SetActive(true);
        cutsceneFim.GetComponent<PlayableDirector>().Play();

        PlayerPrefs.SetInt("Fase1Completa", 1); //Comando responsavel por realizar o salvamento da fase 1 (sendo 1 o valor mostrando que foi completa)
    }

    private void ConsertoKombi(){
        Vector3 velhoConsertando = posicaoVelho.position;

        areaFalaSeuZe.SetActive(true);
        scriptAparecerTeclas.aparecer = false;
        itens.SetActive(true);
        player.GetComponent<ColetarItens>().enabled = true;
        SeuZe.GetComponent<MovimentoNpcs>().enabled = false;
        SeuZe.GetComponent<NavMeshAgent>().speed = 0;
        SeuZe.GetComponent<Animator>().SetInteger("transition", 2);
        SeuZe.GetComponent<Transform>().transform.position = velhoConsertando;
        SeuZe.GetComponent<Transform>().transform.rotation = posicaoVelho.rotation;
        iniciarConserto = false;
        iniciouConserto = true;
    }
```

Este script gerencia os eventos de uma área específica do jogo, envolvendo interações com a Kombi, incluindo seu conserto, destruição e o encerramento da fase.

### Interação com a Kombi:

Quando o jogador entra na área, o script exibe instruções, como "Aperte 'F' para iniciar o conserto" ou "Aperte 'F' para entrar na Kombi" após o conserto ser concluído.
O jogador pode iniciar o conserto da Kombi ao pressionar a tecla F, acionando uma série de eventos visuais e lógicos.

### Conserto da Kombi:

Durante o conserto, a barra de progresso de reparo é preenchida ao decorrer do tempo.
O personagem Seu Zé é posicionado e animado para simular a realização do reparo.
Itens coletáveis são ativados para que o jogador participe do processo de conserto.

### Dano à Kombi:

Inimigos podem causar dano à Kombi, reduzindo sua barra de vida.
Quando a vida da Kombi chega a zero, ela é destruída. A destruição inclui efeitos visuais (fogo, explosão), efeitos sonoros e a transição para uma tela de "Game Over".

### Conclusão do Conserto:

Após concluir o conserto, o objetivo muda, instruindo o jogador a correr para a Kombi.
O jogador pode entrar na Kombi para ativar uma cutscene de encerramento.
A fase é marcada como concluída no sistema de progresso do jogo (PlayerPrefs). Após a conclusão da fase, o script salva o progresso no sistema e carrega a próxima fase.