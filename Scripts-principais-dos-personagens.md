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

    private void Rotacao(){
        float mouseXInput = Input.GetAxis("Mouse X");
        transform.Rotate(0f, mouseXInput * rotationSpeed, 0f);
    }
```
O movimento do personagem é controlado por um Character Controller e utiliza as teclas W, A, S e D para se deslocar. Caso o jogador pressione uma tecla de movimento junto com "Left Shift", o personagem começa a correr. Durante a corrida, a barra de energia (stamina) do personagem diminui continuamente até o jogador parar ou até a energia chegar a zero.

Quando o personagem para de correr, a barra de energia começa a se regenerar após um tempo de descanso. Se a barra de energia atingir zero, a corrida é automaticamente cancelada, e o personagem retorna à velocidade normal de caminhada.

A rotação do personagem ocorre através da movimentação do mouse.

### Dash

```C#
    IEnumerator Dash()
    {
        animPerso.anim.SetBool("Dashing", true);
        somDash.Play();
        DashEfeito.Play();
        isDashing = true;
        float tempoIniciar = Time.time;

        while (Time.time < tempoIniciar + tempoDash)
        {
            Vector3 dashDirection = moveDirection.normalized * veloDash;
            dashDirection.y = 0; // Opcional: pode-se desejar manter a direção de dash apenas no plano horizontal
            controller.Move(dashDirection * Time.deltaTime);
            staminaPerso.value -= valorDesgasteDash * Time.deltaTime;
            yield return null;
        }

        isDashing = false;
        animPerso.anim.SetBool("Dashing", false);
    }

    IEnumerator TempoDash()
    {
        if (podeDash){
            podeDash = false;
            yield return StartCoroutine(Dash());
            yield return new WaitForSeconds(0.4f);
            podeDash = true;
        }
    }
```
O dash é uma função que faz com que o personagem de um impulso na direção da tecla que for apertada junto com a tecla de dash, ou seja, se a tecla que estiver sendo pressionada é "W" e a tecla de dash "Q" for apertada junto, o personagem dará um impulso para frente. Para isso, foi pego a posição atual do personagem e multiplicado pelo valor definido da velocidade de impulso.

Um controle de intervalos foi responsável por atribuir o tempo e a distância referente ao impulso. Primeiro é ativado a animação do personagem e ao finalizar o comando ela é desativada, além de diminuir um valor na barra de energia.

Um intervalo foi criado para dar um tempo entro o uso dos impulsos, ao usar, só poderá ser utilizado novamente após um curto tempo.

## Animações

```C#
    void Update()
    {
        if(!morrendo){
            anim.SetInteger("transition", 0);

            if(Input.GetKey(KeyCode.W)){
                anim.SetInteger("transition", 1);
            }
            if(Input.GetKey(KeyCode.A)){
                anim.SetInteger("transition", 3);
            }
            if(Input.GetKey(KeyCode.D)){
                anim.SetInteger("transition", 4);
            }
            if(Input.GetKey(KeyCode.S)){
                anim.SetInteger("transition", 5);
            }

            if(!movePerso.cansou){
                if(Input.GetKey(KeyCode.W) && Input.GetKey(KeyCode.LeftShift)){
                    anim.SetInteger("transition", 2);
                }
                if(Input.GetKey(KeyCode.S) && Input.GetKey(KeyCode.LeftShift)){
                    anim.SetInteger("transition", 6);
                }
            }
            
            if (Input.GetMouseButtonDown(0))
            {
                if(ferramenta.activeSelf){
                    anim.SetTrigger("attack");
                    anim.SetInteger("transition", 7);
                }
                else{
                    anim.SetTrigger("attack");
                    anim.SetInteger("transition", 8);
                }
            }
        }
    }
```

Foi criado um script separado para o controle das animações dos personagens, nele possui estruturas de condições que verificam as teclas e botões apertados, para que assim, ative a respectiva animação. Se nada estiver sendo pressionado, a animação de parado ativará.

## Ataque

```C#
    GameObject ProcurarInimigoAlvo()
    {
        foreach (GameObject inimigo in inimigos)
        {
            if (EstaOlhandoParaInimigo(inimigo, anguloDeVisao))
            {
                return inimigo;
            }
        }
        return null;
    }

    bool EstaOlhandoParaInimigo(GameObject _inimigo, float visao)
    {
        if (_inimigo == null)
            return false;

        Vector3 direcaoParaInimigo = (_inimigo.transform.position - transform.position).normalized;
        float angulo = Vector3.Angle(transform.forward, direcaoParaInimigo);

        return angulo < visao;
    }
```

Esse script possui uma função booleana que faz com que o personagem só consiga atacar os inimigos se tiver olhando para eles. Para isso, é determinado um ângulo de visão e verificado se o inimigo está dentro dele ou não.

```C#
    void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("inimigo"))
        {
            inimigos.Add(collision.gameObject);
            atacando = true;
        }
    }
    void OnCollisionExit(Collision collision)
    {
        if (collision.gameObject.CompareTag("inimigo"))
        {
            inimigos.Remove(collision.gameObject);
            if (inimigos.Count == 0)
            {
                atacando = false;
            }
        }
    }
```

Todos os inimigos ao colidirem com o personagem são armazenados em uma lista que é usada para alterar suas propriedades, se sair da área de colisão, o inimigo é removido dela, assim, impedindo que qualquer ação do player afete-o.

### Ataques simples

O personagem é composto por dois ataques simples e o especial.

#### Ataque simples 1

```C#
   void Ataque1(){
        if(atacando){
            GameObject inimigoAlvo = ProcurarInimigoAlvo();
            if (inimigoAlvo != null)
            {
                Inimigos scriptInimigo = inimigoAlvo.GetComponent<Inimigos>();

                if(ferramenta.activeSelf){
                    scriptInimigo.vidaInimigo -= danoFerramenta;
                    scriptInimigo.efeitoDano.Play();
                    vidaFerramenta.value -= 0.05f;
                    sonsPerso[0].Play();
                }
                else{
                    scriptInimigo.vidaInimigo -= danoSoco;
                    scriptInimigo.efeitoDano.Play();
                    somSoco.Play();
                }
            }
            else{
                somVulto.Play();
            }
        }
        else if(naAreaObjeto){
            if(EstaOlhandoParaInimigo(objeto, anguloDeVisaoObjetos)){
                if(ferramenta.activeSelf){
                    sonsPerso[1].Play();
                    vidaObjeto.value -= danoObjetoFerramenta * Time.deltaTime;
                }
                else{
                    sonsPerso[1].Play();
                    vidaObjeto.value -= danoObjetoSoco * Time.deltaTime;
                }
            }
            else{
                somVulto.Play();
            }
        }
        else{
            somVulto.Play();
        }
    }
```

A função "Ataque1" está presente em um momento específico da animação de ataque do personagem através de um evento. Ao clicar com o botão esquerdo do mouse, a animação é ativada, se o personagem estiver colidindo com o inimigo, o dano e os efeitos são aplicados a ele, sem causar um recuo no inimigo. Caso o player ataque e não esteja colidindo com algum inimigo, um som de vulto é iniciado.
Possui uma verificação para ver se a ferramenta de ataque esta ativada ou não, se estiver, o dano é maior e o som produzido é diferente.

#### Ataque simples 2

```C#
    void Ataque2(){
        if(atacando){
            GameObject inimigoAlvo = ProcurarInimigoAlvo();
            if (inimigoAlvo != null)
            {
                Inimigos scriptInimigo = inimigoAlvo.GetComponent<Inimigos>();
                
                scriptInimigo.Recuar();

                if(ferramenta.activeSelf){
                    scriptInimigo.vidaInimigo -= danoFerramenta * 2;
                    scriptInimigo.efeitoDano.Play();
                    vidaFerramenta.value -= 0.05f;
                    sonsPerso[0].Play();
                }
                else{
                    scriptInimigo.vidaInimigo -= danoSoco * 2;
                    scriptInimigo.efeitoDano.Play();
                    somSoco.Play();
                }
            }
            else{
                somVulto.Play();
            }
        }
        else if(naAreaObjeto){
            if(EstaOlhandoParaInimigo(objeto, anguloDeVisaoObjetos)){
                if(ferramenta.activeSelf){
                    sonsPerso[1].Play();
                    vidaObjeto.value -= danoObjetoFerramenta * Time.deltaTime;
                }
                else{
                    sonsPerso[1].Play();
                    vidaObjeto.value -= danoObjetoSoco * Time.deltaTime;
                }
            }
            else{
                somVulto.Play();
            }
        }
        else{
            somVulto.Play();
        }
    }

```

O "Ataque2" realiza os mesmo comandos que o primeiro, mas ocorre em outra animação e causa o dobro de dano, além de aplicar o recuo ao inimigo.

### Especial

```C#
        //Ataque especial
        if(barraEspecial.value >= 1){     
            if(Input.GetKeyDown(KeyCode.E)){
                GetComponent<AnimacoesPerso>().anim.SetBool("Especial", true);
                areaEspecial.SetActive(true);
                barraEspecial.value = 0;
            }
        }
        else{
            barraEspecial.value += 0.02f * Time.deltaTime;
        }

    void Especial()
    {
        if (EmAreaEspecial)
        {
            foreach (GameObject inimigoEspecial in inimigos) //Estrutura de loop que permite manipular todos os elementos na lista
            {
                if (inimigoEspecial != null)
                {
                    Inimigos scriptInimigo = inimigoEspecial.GetComponent<Inimigos>();
                    if(scriptInimigo != null){
                        scriptInimigo.vidaInimigo -= danoEspecial;
                        scriptInimigo.Recuar();
                        scriptInimigo.parado = false;
                    }
                }
            }
        }
    }

    void FimEspecial(){
        GetComponent<AnimacoesPerso>().anim.SetBool("Especial", false);
        areaEspecial.SetActive(false);
        inimigos.Clear();
        EmAreaEspecial = false;
    }
```

O personagem possui outra animação para o ataque especial. Ao clicar na tecla referente, um colisor com o trigger é ativado em volta do player, todos os inimigos que estiverem dentro dessa área sofrem as consequência do especial, que é uma alta quantidade de dano, junto com o recuo. A função "FimEspecial" limpa os inimigos e desativa a área em volta do player.

## Derrota do personagem

```C#
    void Start()
    {
        animPerso = GetComponent<AnimacoesPerso>();

        if (postProcessVolume.profile.TryGetSettings(out chromaticAberration) && postProcessVolume.profile.TryGetSettings(out colorGrading))
        {
            chromaticAberration.intensity.value = 0.1f;
            colorGrading.mixerRedOutRedIn.value = 100f;
        }
    }

    // Update is called once per frame
    void Update()
    {
        if(vidaPerso.value <= 0.3f){
            chromaticAberration.intensity.value = 1f;
            colorGrading.mixerRedOutRedIn.value = 200f;
        }
        else{
            chromaticAberration.intensity.value = 0.1f;
            colorGrading.mixerRedOutRedIn.value = 100f;
        }

        if(vidaPerso.value <= 0){
            gritoMorte.SetActive(true);
            animPerso.morrendo = true;
            animPerso.anim.SetBool("Morrendo", true);
            SomLevanoDano.SetActive(false);
            StartCoroutine(Morrendo());
        }
    }

    IEnumerator Morrendo(){
        pauseJogo.perdendo = true;
        GetComponent<Movimento>().perdendo = true;
        GetComponent<Atacar>().enabled = false;
        GetComponent<AnimacoesPerso>().enabled = false;
        GetComponent<CurarVida>().enabled = false;
        GetComponent<Rigidbody>().isKinematic = true;
        gameObject.tag = "Untagged";

        yield return new WaitForSeconds(4f);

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
```

Toda vez que o personagem receber ataques inimigos sua barra de vida é diminuída, se chegar a 0, uma função de derrota é executada.

Caso a vida do jogador esteja abaixo de 30%, a câmera sofre uma alteração em suas cores, deixando-a avermelhada.

Na coroutine "Morrendo" está as ações executadas na derrota do personagem separada por intervalos de tempo. Primeiro é tornado verdadeiro as condições de "perdendo" em diferentes códigos, logo em seguida, é desativado todas as propriedades do personagem tornando-o injogável. Após 5 segundos, a animação da tela de game over aparecendo é chamada, e o volume geral do jogo fica igual a 0. Nessa tela de game over possui um botão para reiniciar a fase.