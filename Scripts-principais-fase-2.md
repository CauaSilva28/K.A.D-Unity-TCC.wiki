<div align="center">

 # Script fase 2

 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/imgFase2KadNova.jpg" height="400px" />
</div>

## Entrar no mercado

```C#
    void Update()
    {
        
        if (entrarMercado)
        {
            if(entrandoNoMercado){
                if(dinosRua.Count == 0){
                    scriptAparecerTeclas.aparecer = true;
                    scriptAparecerTeclas.texto = "Aperte \"F\" para entrar no mercado";
                    if (Input.GetKeyDown(KeyCode.F))
                    {
                        StartCoroutine(teleporteMercado());
                        entrarMercado = false;
                    }
                }
                else{
                    scriptAparecerTeclas.aparecer = true;
                    scriptAparecerTeclas.texto = "Derrote todos os dinossauros!";
                }
            }
            else{      
                scriptAparecerTeclas.aparecer = true;
                scriptAparecerTeclas.texto = "Aperte \"F\" para sair do mercado";

                if (Input.GetKeyDown(KeyCode.F))
                {
                    StartCoroutine(teleporteMercado());
                    entrarMercado = false;
                }
            }
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            entrarMercado = true;
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("Player"))
        {
            entrarMercado = false;
            scriptAparecerTeclas.aparecer = false;
            scriptAparecerTeclas.texto = "";
        }
    }

    IEnumerator teleporteMercado(){
        transicao.SetActive(true);
        transicao.GetComponent<Animator>().SetInteger("transition", 1);

        yield return new WaitForSeconds(1f);

        Vector3 posicaoPlayerMercado = posicaoMercadoEntrada.position;
        player[selecaoPerso.numPerso].GetComponent<Transform>().position = posicaoPlayerMercado;
        player[selecaoPerso.numPerso].GetComponent<Movimento>().enabled = false; //é necessário desabilitar o script de movimento para que o personagem possa teleportar até o local determinado
        
        textoObjetivo.aparecerTexto = false;
        textoObjetivo.texto = "";
        scriptAparecerTeclas.aparecer = false;
        scriptAparecerTeclas.texto = "";

        if(!entrandoNoMercado){
            Mirela.GetComponent<Transform>().transform.position = posicaoMirelaForaMercado.position;
            Mirela.GetComponent<MovimentoNpcs>().enabled = false;
            Mirela.GetComponent<NavMeshAgent>().enabled = false;
        }

        yield return new WaitForSeconds(1f);

        player[selecaoPerso.numPerso].GetComponent<Movimento>().enabled = true;
        transicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(0.5f);

        transicao.GetComponent<Animator>().SetInteger("transition", 0);
        transicao.SetActive(false);

        if(!entrandoNoMercado){
            Mirela.GetComponent<MovimentoNpcs>().enabled = true;
            Mirela.GetComponent<NavMeshAgent>().enabled = true;
        }

        yield return new WaitForSeconds(0.5f);

        Destroy(gameObject);
    }
```

Este script permite que o jogador entre e saia de um mercado no jogo. Ao se aproximar da área de entrada do mercado, uma mensagem é exibida com a opção de pressionar a tecla "F" para entrar. No entanto, o jogador só pode entrar se todos os dinossauros da rua forem derrotados. Quando o jogador pressiona "F", o teleporte para o mercado é realizado, com uma transição visual e a posição do personagem sendo alterada para a entrada do mercado. 

O script também é utilizado para sair do mercado, onde junto, a personagem Mirela que estará seguindo-o através da função "NavMesh" da unity, se teleportam para uma posição na parte de fora. 

## Fala com a personagem Mirela

```C#
    void Update()
    {
        if(dialogoMirela.GetComponent<DialogosControlados>().aparecerFalas){
            if (inimigosMercado.Count == 0)
            {
                MirelaConversa.GetComponent<Animator>().SetBool("atacando", false);
                dialogoMirela.SetActive(true);

                if(dialogoMirela.GetComponent<DialogosControlados>().iniciarDialogo){
                    cameraConversa.SetActive(true);
                    PlayerConversa[selecaoPerso.numPerso].SetActive(true);
                    Player[selecaoPerso.numPerso].SetActive(false);
                    scriptAparecerTeclas.aparecer = false;
                    scriptAparecerTeclas.texto = "";
                }
            }
            else
            {
                if(!saiuArea){
                    scriptAparecerTeclas.aparecer = true;
                    scriptAparecerTeclas.texto = "Derrote todos os inimigos!";
                    dialogoMirela.SetActive(false);
                }
            }
        }

        if(dialogoMirela.GetComponent<DialogosControlados>().fimDoDialogo){
            fimDialogoMirela();     
        }
    }

    void fimDialogoMirela(){
        cameraConversa.SetActive(false);
        PlayerConversa[selecaoPerso.numPerso].SetActive(false);
        Player[selecaoPerso.numPerso].SetActive(true);
        MirelaConversa.SetActive(false);
        Mirela.SetActive(true);
        areasFinal.SetActive(true);
    }

    void OnTriggerEnter(Collider other){
        if(other.gameObject.CompareTag("Player")){
            saiuArea = false;
        }
    }

    void OnTriggerExit(Collider other){
        if(other.gameObject.CompareTag("Player")){
            scriptAparecerTeclas.aparecer = false;
            scriptAparecerTeclas.texto = "";
            saiuArea = true;
        }
    }
```

Este script gerencia o diálogo com a Mirela no jogo. Quando o jogador entra na área de interação, a mensagem "Derrote todos os inimigos!" é exibida até que todos os inimigos sejam derrotados. Após isso, o diálogo com Mirela é ativado, mostrando uma animação dela e iniciando uma conversa. Durante o diálogo, a câmera é ajustada para focar na conversa, e o personagem do jogador é substituído por sua versão de conversa. Após o diálogo ser concluído, o script retorna o jogador à sua posição original e ativa a área final do jogo. Além disso, a visibilidade e os comportamentos de diferentes objetos, como a Mirela e os jogadores, são alternados durante o processo de diálogo.