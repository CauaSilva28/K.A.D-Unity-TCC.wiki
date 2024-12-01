<div align="center">

 # Script fase 5

 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/imgFase4KadNova.jpg" height="400px" />
</div>

## Inicio 1° andar

```C#
    void OnTriggerEnter(Collider other){
        if(other.gameObject.CompareTag("Player")){
            if(!aconteceu){
                StartCoroutine(decorrerAndar());
                aconteceu = true;
            }
        }
    }

    IEnumerator decorrerAndar(){
        inimigosForaBase.SetActive(false);
        barreiras[0].SetActive(true);
        spawnarInimigo.SetActive(true);
        portao.GetComponent<Animator>().SetInteger("transicao", 2);
        somPortaoFechando.Stop();

        yield return new WaitForSeconds(0.2f);

        somPortaoFechando.Play();

        yield return new WaitForSeconds(86f);

        barreiras[1].SetActive(false);
        areaMensagemFim.SetActive(true);
        spawnarInimigo.GetComponent<SpawnarInimigos>().perdendo = true;
        spawnarInimigo.SetActive(false);

        yield return new WaitForSeconds(2f);

        Destroy(gameObject);
    }
```

Este script gerencia o comportamento de uma área no jogo, onde ao entrar na área, o jogador aciona uma série de eventos. Ele desativa inimigos fora da base, ativa barreiras, inicia o spawn de inimigos e toca um som e animação de portão fechando. Após um tempo determinado, uma mensagem de fim de área é exibida, os inimigos são removidos e o objeto que contém o script é destruído. A sequência de ações é controlada por corrotinas para garantir a execução em momentos específicos, como o som e as mudanças visuais.

## Barra de vida inimigo

```C#
    void Start(){
        calculo = 1f / GetComponent<Inimigos>().vidaInimigo;
    }
    // Update is called once per frame
    void Update()
    {
        barraVidaInimigo.value = GetComponent<Inimigos>().vidaInimigo * calculo;
    }
```

Nos mini boss do jogo foram adicionadas as barras de vida acima de suas cabeças, são sliders. O script foi necessário para fazer com que a vida do boss, que é um valor inteiro, se adapte ao valor referente ao slider (de 0 a 1).

## Andar final

```C#
    void OnTriggerEnter(Collider other){
        if(other.gameObject.CompareTag("Player")){
            if(!aconteceu){
                StartCoroutine(iniciarCutsceneBoss());
                aconteceu = true;
            }
        }
    }

    IEnumerator iniciarCutsceneBoss(){
        barreira.SetActive(true);
        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(5f);

        player[selecaoPerso.numPerso].GetComponent<Rigidbody>().isKinematic = true;
        player[selecaoPerso.numPerso].GetComponent<Transform>().transform.position = posicaoPlayer.position;
        player[selecaoPerso.numPerso].GetComponent<Transform>().transform.rotation = posicaoPlayer.rotation;
        player[selecaoPerso.numPerso].GetComponent<Movimento>().perdendo = true;
        player[selecaoPerso.numPerso].GetComponent<AnimacoesPerso>().morrendo = true;
        player[selecaoPerso.numPerso].GetComponent<Animator>().SetInteger("transition", 0);
        cameraPlayer[selecaoPerso.numPerso].SetActive(false);
        musicasFundo[0].SetActive(false);
        musicasFundo[1].SetActive(true);
        cutsceneBoss.SetActive(true);
        boss.SetActive(true);
    }

    public void RetornarPlayer(){
        player[selecaoPerso.numPerso].GetComponent<Rigidbody>().isKinematic = false;
        player[selecaoPerso.numPerso].GetComponent<Movimento>().perdendo = false;
        player[selecaoPerso.numPerso].GetComponent<AnimacoesPerso>().morrendo = false;
        cameraPlayer[selecaoPerso.numPerso].SetActive(true);
    }
```

Quando o jogador entra na área de colisão com o objeto associado ao script, ele inicia uma série de ações. Primeiramente, ativa uma barreira e exibe uma tela de transição, enquanto desativa as músicas de fundo atuais e ativa uma nova música. O personagem do jogador é posicionado na posição designada para a luta contra o chefe, e o movimento do jogador é interrompido temporariamente para simular que ele está "perdendo". Após alguns segundos de espera, a cutscene do chefe é ativada, juntamente com a presença do próprio chefe no jogo. O script também possui um método que permite retornar o jogador ao estado normal, desativando a cinemática e permitindo que ele retome o controle, restaurando as configurações de movimento e animação.

## Boss seguindo o Player

```C#
    private void Update()
    {
        vidaSlideBoss.value = vidaBoss * calculoVida;

        Vitoria();

        if(vidaBoss < 5 && !ficouMaisForte){
            stopDuration /= 2;
            chargeForce += 20;
            ficouMaisForte = true;
        }

        if (isCharging && vidaPerso.value > 0 && vidaBoss > 0)
        {
            // Move o Boss diretamente na direção do alvo
            transform.position += chargeDirection * chargeForce * Time.deltaTime;

            // Rotaciona suavemente para a direção do movimento
            Quaternion targetRotation = Quaternion.LookRotation(chargeDirection);
            transform.rotation = Quaternion.Slerp(
                transform.rotation,
                targetRotation,
                rotationSpeed * Time.deltaTime
            );

            // Verifica se chegou ao destino
            if (Vector3.Distance(transform.position, targetPosition) <= 1f)
            {
                PararImpulso();
            }
        }
        else{
            animBoss.SetBool("correu", false);
        }
    }

    public void IniciarImpulso()
    {
        if (player[selecaoPerso.numPerso].GetComponent<Transform>() != null && !isWaiting && vidaPerso.value > 0 && vidaBoss > 0)
        {
            gritoBossAtaque.Play();
            animBoss.SetBool("correu", true);
            // Define o alvo como a posição atual do jogador
            targetPosition = player[selecaoPerso.numPerso].GetComponent<Transform>().position;

            // Define a direção da investida
            chargeDirection = (targetPosition - transform.position).normalized;

            // Inicia a investida
            isCharging = true;
        }
    }

    private void PararImpulso()
    {
        animBoss.SetBool("correu", false);
        isCharging = false;
        StartCoroutine(WaitBeforeNextCharge());
    }

    private IEnumerator WaitBeforeNextCharge()
    {
        isWaiting = true;

        // Aguarda o tempo de pausa
        yield return new WaitForSeconds(stopDuration);

        // Permite nova investida
        isWaiting = false;

        // Reinicia o ciclo de investida
        IniciarImpulso();
    }

    private void PararMoverLado()
    {
        StartCoroutine(recuarLado());

        // Pausa antes de tentar novamente
        PararImpulso();
    }

    IEnumerator recuarLado(){
        Vector3 direcaoRecuo = (transform.position - transform.right).normalized;
        Vector3 posicaoInicial = transform.position;
        Vector3 posicaoFinalRecuo = posicaoInicial + direcaoRecuo * 40f;

        float tempoInicio = Time.time;
        while (Time.time < tempoInicio + 1f)
        {
            Vector3 novaPosicao = Vector3.Lerp(posicaoInicial, posicaoFinalRecuo, (Time.time - tempoInicio) / 1f);
            novaPosicao.y = posicaoInicial.y;
            transform.position = novaPosicao;
            yield return null;
        }
    }

    private void Vitoria(){
        if(vidaBoss <= 0 && !aconteceuVitoria){
            StartCoroutine(vitoria());
            aconteceuVitoria = true;
        }
    }

    IEnumerator vitoria(){
        gritoBoss.Play();
        animBoss.SetBool("morreu", true);
        animBoss.SetBool("correu", false);
        GetComponent<Collider>().enabled = false;
        GetComponent<Rigidbody>().isKinematic = true;

        yield return new WaitForSeconds(4f);

        player[selecaoPerso.numPerso].GetComponent<Movimento>().perdendo = true;
        player[selecaoPerso.numPerso].GetComponent<AnimacoesPerso>().enabled = false;
        player[selecaoPerso.numPerso].GetComponent<Atacar>().enabled = false;
        player[selecaoPerso.numPerso].GetComponent<Rigidbody>().isKinematic = true;
        player[selecaoPerso.numPerso].GetComponent<Animator>().SetInteger("transition", 0);
        spawnInimigo.GetComponent<SpawnarInimigos>().DestruirTodosInimigos();
        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(1f);

        Destroy(spawnInimigo);

        yield return new WaitForSeconds(2f);

        gameObject.SetActive(false);
        personagens.SetActive(false);
        cutsceneFim.SetActive(true);
    }

    private void OnCollisionEnter(Collision other)
    {
        if (isCharging)
        {
            if (other.gameObject.CompareTag("Player"))
            {
                // Aplica dano ao jogador
                vidaPerso.value -= danoBoss;

                // Para a investida ao colidir
                PararImpulso();
            }
            else if (other.gameObject.CompareTag("parede"))
            {
                // Instancia a partícula ao chegar no destino
                Instantiate(particulaPrefab, transform.position, Quaternion.identity);

                // Reproduz som de colisão
                somColisao.Play();

                // Para a investida ao colidir com obstáculos
                PararImpulso();
            }
            else if(other.gameObject.CompareTag("pilar")){
                vidaBoss -= 1;
                other.gameObject.GetComponent<VidaPilar>().vidaPilar--;

                // Instancia a partícula ao chegar no destino
                Instantiate(particulaPrefab, transform.position, Quaternion.identity);

                // Reproduz som de colisão
                somColisao.Play();

                // Para a investida ao colidir com obstáculos
                PararMoverLado();
            }

            if(other.gameObject.CompareTag("inimigo")){
                Destroy(other.gameObject);

                Instantiate(particulaInimigoPrefab, transform.position, Quaternion.identity);

                somColisaoInimigo.Play();
            }
        }
    }
```

Este script gerencia o comportamento do boss no jogo, incluindo seu movimento, ataques, animações e interações com o jogador. O boss possui atributos como vida, dano e força de investida, além de variáveis para controlar sua rotação e pausa entre os ataques.

### Movimento e Ataques

Quando o jogador entra no alcance do boss, o script permite que ele inicie uma investida em direção ao jogador. Isso é feito por meio da função "IniciarImpulso", onde a direção e a força da investida são definidas com base na posição do jogador. Durante a investida, o boss se move em direção ao jogador, e sua rotação é suavemente ajustada para alinhar sua direção com o movimento. Caso o boss atinja um destino, a investida é interrompida pela função "PararImpulso", que também inicia uma pausa antes de permitir uma nova investida.

Se o boss atingir obstáculos, como paredes ou pilares, ele executa diferentes ações. Se colidir com uma parede, ele instância partículas de impacto e emite um som de colisão. Se colidir com um pilar, a vida do boss é reduzida, o pilar perde vida e o boss realiza um movimento lateral para recuar.

### Fortalecimento

Quando a vida do boss cai abaixo de 5, ele fica mais forte, aumentando sua força de investida e diminuindo a duração de suas pausas entre ataques, tornando-o mais agressivo.

### Colisões

Durante a investida, o boss verifica as colisões com objetos. Se atingir o jogador, ele causa dano ao jogador e interrompe a investida. Se atingir um inimigo, o inimigo é destruído e partículas de destruição são geradas. As colisões com obstáculos (como pilares ou paredes) também fazem com que o boss pare a investida e recua.

### Condições de Vitória

Quando a vida do boss chega a 0, o script gerencia a transição para a vitória. Isso envolve a execução de animações de morte do boss, desativando sua colisão e componentes de movimento, e desabilitando o controle do jogador. O jogo então realiza uma transição de cena, destruindo todos os inimigos e preparando uma cutscene final para exibir o fim da luta.

## Visao do boss

```C#
    void Start(){
        bossSeguePlayer = GetComponent<BossSeguePlayer>();
    }

    void Update()
    {
        if(bossSeguePlayer.vidaPerso.value > 0 && bossSeguePlayer.vidaBoss > 0){
            // Calcula a distância entre o vilão e o jogador
            float distanceToPlayer = Vector3.Distance(transform.position, bossSeguePlayer.player[bossSeguePlayer.selecaoPerso.numPerso].GetComponent<Transform>().position);

            // Verifica se o jogador está dentro do alcance de detecção, se o vilão não está carregando uma investida e se o vilão ainda tem vida
            if (distanceToPlayer < detectionRange && !bossSeguePlayer.isCharging && bossSeguePlayer.vidaBoss > 0)
            {
                bossSeguePlayer.IniciarImpulso();
            }
        }
    }
```

Este script controla a detecção do jogador pelo boss. Ele verifica a distância entre o boss e o jogador e, se o jogador estiver dentro do alcance de detecção definido, e o boss não estiver em meio a uma investida, ele ativa o ataque de investida do boss. O script também assegura que a detecção só aconteça quando o boss e o jogador estiverem vivos. A detecção é feita a cada atualização, permitindo que o boss inicie sua investida quando o jogador estiver próximo e as condições forem atendidas.