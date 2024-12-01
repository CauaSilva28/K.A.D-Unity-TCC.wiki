<div align="center">

 # Script fase 3

 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/imgFase3KadNova2.jpg" height="400px" />
</div>

## Movimento da Kombi

```C#
    void Update()
    {
        if(!pauseJogo.pausado){
            if(!colidiu && !dandoRe){
                utilizarTurbo();
            }
            else{
                turbo.SetActive(false);
            }

            RecuperarStamina();
            MovimentacaoKombi();

            // Rotaciona o carro baseado nas entradas horizontais
            if (Input.GetKey(KeyCode.D))
            {
                transform.Rotate(0f, velodesvio, 0f);
            }
            if (Input.GetKey(KeyCode.A))
            {
                transform.Rotate(0f, -velodesvio, 0f);
            }
        }
    }

    void OnCollisionStay(Collision collider){
        if(!collider.gameObject.CompareTag("estrada")){
            colidiu = true;
            velocidade = 5f;
        }
    }

    void OnCollisionExit(Collision collider){
        if(!collider.gameObject.CompareTag("estrada")){
            colidiu = false;
            velocidade = valorVelocidade;
        }
    }

    void utilizarTurbo(){
        if(staminaKombi.value <= 0){
            fimNitro = true;
            turbo.SetActive(false);
        }

        if(Input.GetKey(KeyCode.LeftShift) && !fimNitro){
            turbo.SetActive(true);
            velocidade = valorVeloTurbo;
            staminaKombi.value -= 0.15f * Time.deltaTime;
        }
        else{
            turbo.SetActive(false);
            velocidade = valorVelocidade;
        }
    }

    private void MovimentacaoKombi(){
        float currentVeloGiroRoda = veloGiroRoda * Time.deltaTime+2;

        for (var i = 0; i < rodas.Length; i++)
        {
            rodas[i].transform.Rotate(0f, 0f, -currentVeloGiroRoda);
        }

        Vector3 movement = transform.right * velocidade * Time.deltaTime;

        if(Input.GetKeyDown(KeyCode.S)){
            dandoRe = true;
        }
        else if(Input.GetKeyDown(KeyCode.W)){
            dandoRe = false;
        }

        if(dandoRe){
            transform.position -= movement;
        }
        else{
            transform.position += movement;
        }
    }

    private void RecuperarStamina(){
        if(fimNitro){
            tempoDescanco += Time.deltaTime * 1;
            if(tempoDescanco > 2){
                staminaKombi.value += 0.09f * Time.deltaTime;
                if(staminaKombi.value >= 1){
                    fimNitro = false;
                }
            }
        }
        else{
            tempoDescanco = 0f;
        }
    }
```

Este script controla o movimento de uma Kombi no jogo, incluindo aceleração, rotação, uso de turbo e recuperação de stamina. A Kombi se move para frente ou para trás, dependendo das entradas do jogador (W e S), e pode virar com base nas teclas D (direita) e A (esquerda).

### Movimento e Rotação:

A Kombi se move para frente ou para trás com base nas teclas W e S.
A rotação é controlada pelas teclas A e D, fazendo a Kombi virar à esquerda ou à direita.
As rodas da Kombi são rotacionadas de acordo com a velocidade e as teclas pressionadas.

### Turbo:

O jogador pode ativar o turbo pressionando a tecla LeftShift, o que aumenta a velocidade da Kombi (valorVeloTurbo).
O turbo consome stamina, representada por um Slider chamado staminaKombi. Quando a stamina se esgota, o turbo desativa automaticamente.
Quando o turbo é usado, a velocidade da Kombi aumenta, mas o consumo de stamina é proporcional ao tempo que o turbo é mantido.

### Colisão:

Se a Kombi colide com algo que não seja a estrada, sua velocidade é reduzida para 5, e o movimento do veículo é interrompido até que a colisão termine.
Quando a colisão termina, a velocidade volta ao valor padrão.

### Recuperação de Stamina:

Após o uso do turbo, a stamina da Kombi começa a se recuperar automaticamente, mas de forma lenta, até que a stamina se recupere totalmente.
A recuperação é ativada quando o turbo é desativado e a Kombi fica "em descanso" por um tempo (2 segundos).

## Kombi perdendo vida

```C#
    void Update(){
        if(vidaKombi.value <= 0.2f){
            chromaticAberration.intensity.value = 1f;
            colorGrading.mixerRedOutRedIn.value = 200f;
        }
        else{
            chromaticAberration.intensity.value = 0.1f;
            colorGrading.mixerRedOutRedIn.value = 100f;
        }

        if(vidaKombi.value <= 0){
            StartCoroutine(Perdendo());
        }
    }

    IEnumerator explodir(GameObject explosivo){
        if(!explodiu){
            vidaKombi.value -= 0.4f;
            explodiu = true;
        }

        yield return new WaitForSeconds(1f);

        explodiu = false;
        Destroy(explosivo);
    }

    IEnumerator Perdendo(){
        somVeiculo.SetActive(false);
        GetComponent<MovimentoKombi>().enabled = false;
        GetComponent<Rigidbody>().isKinematic = true;
        gameObject.tag = "Untagged";
        GetComponent<MovimentoKombi>().turbo.SetActive(false);
        pauseJogo.perdendo = true;

        yield return new WaitForSeconds(2f);

        explosaoKombi.SetActive(true);
        somExplosaoKombi.SetActive(true);

        yield return new WaitForSeconds(1f);

        fogoKombi.SetActive(true);

        yield return new WaitForSeconds(3f);

        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);
        inimigo.GetComponent<VeiculoInimigo>().navMeshAgent.speed = 0;

        yield return new WaitForSeconds(5f);

        somGameOver.SetActive(true);
        Cursor.lockState = CursorLockMode.None;
        telaGameOver.SetActive(true);
        telaGameOver.GetComponent<Animator>().SetBool("surgir", true);

        yield return new WaitForSeconds(1f);

        AudioListener.volume = 0;
    }
```

Este script controla o comportamento da Kombi quando perde vida no jogo. Ele inclui efeitos visuais, como distorções na tela (chromatic aberration) e alterações na coloração (color grading) quando a vida da Kombi está baixa. Quando a vida chega a zero, o script ativa uma sequência de eventos que simula a explosão e destruição do veículo, desativa o movimento da Kombi e exibe uma tela de game over.

## Veículo inimigo

```C#
    void Update()
    {
        if(!spawnExplosivo){
            InvokeRepeating("SpawnarExplosivo", 1, tempoSpawnarExplosivo);
            spawnExplosivo = true;
        }

        float currentVeloGiroRoda = veloGiroRoda * Time.deltaTime+2;

        for (var i = 0; i < rodas.Length; i++)
        {
            rodas[i].transform.Rotate(0f, 0f, -currentVeloGiroRoda);
        }

        navMeshAgent.SetDestination(destino.position);

        // Ajustar a rotação para a direção do movimento
        Vector3 direction = navMeshAgent.velocity.normalized;
        Quaternion lookRotation = Quaternion.LookRotation(direction) * Quaternion.Euler(0, -90, 0); // Adicionar -90 graus à rotação
        transform.rotation = Quaternion.Slerp(transform.rotation, lookRotation, Time.deltaTime * navMeshAgent.angularSpeed);

        AcoesPerdaDeVida();
        Finais();
    }

    void SpawnarExplosivo(){
        if(navMeshAgent.speed > 0){
            GameObject explosivoInstance = Instantiate(explosivo, transform.position, Quaternion.identity);
            explosivoInstance.tag = "explosivo";
        }
    }

    void Finais(){
        if(vidaInimigo.value <= 0){
            StartCoroutine(iniciarCutsceneFim());
        }

        if(Vector3.Distance(transform.position, destino.transform.position) <= distanciaMinima || Vector3.Distance(transform.position, kombi.GetComponent<Transform>().transform.position) >= 2500f){
            StartCoroutine(inimigoEscapou());
        }
    }

    void AcoesPerdaDeVida(){
        if(vidaInimigo.value <= 0.7 && vidaInimigo.value >= 0.6){
            tempoSpawnarExplosivo = 6f;     
            CancelInvoke("SpawnarExplosivo");
            spawnExplosivo = false;
            objDialogos[0].SetActive(true);
        }

        if(vidaInimigo.value <= 0.2 && vidaInimigo.value >= 0.1){
            objDialogos[1].SetActive(true);
        }
    }

    IEnumerator iniciarCutsceneFim(){
        navMeshAgent.speed = 0;
        veloGiroRoda = 0;
        kombi.GetComponent<MovimentoKombi>().enabled = false;
        kombi.GetComponent<Rigidbody>().isKinematic = true;
        kombi.tag = "Untagged";
        kombi.GetComponent<MovimentoKombi>().turbo.SetActive(false);
        somVeiculo.SetActive(false);
        PlayerPrefs.SetInt("Fase3Completa", 1);

        yield return new WaitForSeconds(3f);
        
        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(5f);

        cutsceneFinal.SetActive(true);
        kombi.SetActive(false);
        gameObject.SetActive(false);
        musicaFundo.SetActive(false);
    }

    IEnumerator inimigoEscapou(){
        objDialogos[2].SetActive(true);
        kombi.GetComponent<MovimentoKombi>().enabled = false;
        kombi.GetComponent<Rigidbody>().isKinematic = true;
        kombi.tag = "Untagged";
        kombi.GetComponent<MovimentoKombi>().turbo.SetActive(false);
        kombi.GetComponent<MovimentoKombi>().pauseJogo.perdendo = true;
        somVeiculo.SetActive(false);

        yield return new WaitForSeconds(8f);

        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(4f);

        somGameOver.SetActive(true);
        Cursor.lockState = CursorLockMode.None;
        telaGameOver.SetActive(true);
        telaGameOver.GetComponent<Animator>().SetBool("surgir", true);

        yield return new WaitForSeconds(1f);

        AudioListener.volume = 0;
    }
```

Este script controla o comportamento de um veículo inimigo em um jogo, incluindo sua movimentação, interações com o jogador e a lógica para suas ações de morte e fuga. Ele usa o sistema de navegação do Unity (NavMeshAgent) para mover o inimigo em direção a um destino, além de lidar com a perda de vida e a geração de explosivos.

### Movimentação e Rotação 

O inimigo se move em direção ao destino usando NavMeshAgent, que é uma área onde ele segue na direção de um determinado objeto. Sua rotação segue a direção de movimento.

### Geração de Explosivos 

O inimigo gera explosivos periodicamente enquanto se move, que são instanciados ao redor do veículo.

### Interações com o Jogador: 

O inimigo perde vida ao colidir com o jogador, exceto quando o jogador está em modo de ré. Quando o inimigo perde vida, o tempo para a geração de explosivos é reduzido, e diálogos são ativados em certas condições de vida.

### Eventos Finais 

Quando a vida do inimigo chega a zero, ele ativa uma cutscene de fim, e o jogo transita para a próxima fase.

### Escapando do Combate 
Se o inimigo se distancia muito da Kombi ou chega ao destino, ele inicia um processo de fuga que leva à derrota do jogador.