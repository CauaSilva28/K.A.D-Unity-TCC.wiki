<div align="center">

 # Scripts inimigos

 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/imgInimigos.png" height="400px" />
</div>

# Inimigos principais

## Movimentação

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

Os inimigos são movimentados através da propriedade "NavMeshAgent" do Unity, sendo encaminhado na direção de um determinado objeto (Personagens), evitando quaisquer obstáculo dentro da sua área de movimento. As animações são controladas verificando o valor de sua velocidade.

## Ataque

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

Os ataques foram adicionados em eventos nos momentos específicos das animações dos inimigos, ao passar por ele e o inimigo estiver colidindo com o personagem, o dano é aplicado.

```C#
    bool EstaOlhandoParaPersonagem()
    {
        if (personagem[persoSelecionado.numPerso].GetComponent<Transform>() == null)
            return false;

        Vector3 direcaoParaPersonagem = (personagem[persoSelecionado.numPerso].GetComponent<Transform>().position - transform.position).normalized;
        float angulo = Vector3.Angle(transform.forward, direcaoParaPersonagem);

        return angulo < anguloDeVisao;
    }

    void RotacionarParaPersonagem()
    {
        if(perseguindoPlayer){
            if (personagem[persoSelecionado.numPerso].GetComponent<Transform>() == null)
                return;

            Vector3 direcaoParaPersonagem = (personagem[persoSelecionado.numPerso].GetComponent<Transform>().position - transform.position).normalized;
            Quaternion rotacaoParaPersonagem = Quaternion.LookRotation(direcaoParaPersonagem);
            transform.rotation = Quaternion.Slerp(transform.rotation, rotacaoParaPersonagem, velocidadeRotacao * Time.deltaTime);
        }
    }
```

Para que não ocorra de o inimigo atacar o personagem enquanto estiver de costas, um script foi utilizado para rotacioná-los com uma determinada velocidade na direção do player.

```C#
    public void DropItem()
    {
        if (!dropou)
        {
            int numeroAleatorio = Random.Range(1, 11);
            int curaAleatoria = Random.Range(0, curaPrefab.Length);

            if(ferramentaCena[persoSelecionado.numPerso].activeSelf){
                if (numeroAleatorio > 7)
                {
                    GameObject curaInstance = Instantiate(curaPrefab[curaAleatoria], transform.position, Quaternion.identity);
                    curaInstance.tag = "Cura";
                }
            }
            else{
                if (numeroAleatorio > 5 && numeroAleatorio < 9)
                {
                    GameObject curaInstance = Instantiate(curaPrefab[curaAleatoria], transform.position, Quaternion.identity);
                    curaInstance.tag = "Cura";
                }
                else if(numeroAleatorio >= 9){
                    GameObject ferramentaInstance = Instantiate(ferramentaObj[persoSelecionado.numPerso], transform.position, Quaternion.identity);
                    ferramentaInstance.tag = "Ferramenta";
                }
            }
            dropou = true;
        }
    }
```

Ao serem derrotados, os inimigos têm uma chance de deixar cair um item de cura. Caso a ferramenta pertencente aos personagens tenha sido destruída, ela também pode ser derrubada, embora com uma probabilidade menor. Para implementar essa mecânica, utilizam-se estruturas condicionais combinadas com o método Instantiate, que cria o objeto na posição onde o inimigo foi derrotado.

```C#
    public void Recuar()
    {
        StartCoroutine(RecuarCoroutine());
    }

    IEnumerator RecuarCoroutine()
    {
        recuando = true;
        anim.SetBool("taRecuando", true);
        anim.SetBool("taAtacando", false);
        anim.SetInteger("transition", 0);

        Vector3 direcaoRecuo = (transform.position - personagem[persoSelecionado.numPerso].GetComponent<Transform>().position).normalized;
        Vector3 posicaoInicial = transform.position;
        Vector3 posicaoFinalRecuo = posicaoInicial + direcaoRecuo * recuoDistancia;

        float tempoInicio = Time.time;
        while (Time.time < tempoInicio + recuoTempo)
        {
            Vector3 novaPosicao = Vector3.Lerp(posicaoInicial, posicaoFinalRecuo, (Time.time - tempoInicio) / recuoTempo);
            novaPosicao.y = posicaoInicial.y;
            transform.position = novaPosicao;
            yield return null;
        }

        anim.SetBool("taRecuando", false);

        navMeshAgent.speed = 0;

        yield return new WaitForSeconds(1f);

        recuando = false;
        navMeshAgent.speed = velocidadeInimigo;
    }
```

Ao sofrerem ataques específicos do jogador, os inimigos são empurrados para trás em um movimento de recuo, direcionado na direção oposta ao jogador. Esse recuo é configurado com uma força e uma duração determinada, criando uma resposta dinâmica aos ataques.

## Spawnar inimigos

```C#
    private void Start() {
        InvokeRepeating("SpawnInimigo", 1, tempoSpawn);
    }

    void Update(){
        if(vidaPerso.value <= 0){
            DesabilitarScriptsInimigos();
        }
    }

    void SpawnInimigo() {
        if(!perdendo){
            Quaternion valorRotacao = Quaternion.Euler(0f, 90f, 0f);
            int r = Random.Range(0, spawnpoints.Length);

            // Seleciona aleatoriamente entre dinoPrefab e punkPrefab
            if(doisInimigos){
                inimigoPrefab = Random.Range(0, 4) == 0 ? dinoPrefab : punkPrefab;
            }
            else{
                inimigoPrefab = punkPrefab;
            }

            GameObject inimigoInstance = Instantiate(inimigoPrefab, spawnpoints[r].position, valorRotacao);
            inimigoInstance.tag = "inimigo";
            
            Inimigos scriptInimigo = inimigoInstance.GetComponent<Inimigos>();
            scriptInimigo.personagem = personagem;
            scriptInimigo.notPersonagem = notPersoPosicao;
            scriptInimigo.vidaPerso = vidaPerso;
            scriptInimigo.SomDanoPlayer = SomDanoPlayer;
            scriptInimigo.ferramentaCena = ferramentaCena;
            scriptInimigo.persoSelecionado = persoSelecionado;


            if(fase1){
                InimigoColidiKombi scriptInimigo2 = inimigoInstance.GetComponent<InimigoColidiKombi>();
                scriptInimigo2.barraVidaKombi = barraVidaKombi;
            }

            inimigos.Add(inimigoInstance);
        }
    }

    public void DesabilitarScriptsInimigos() {
        perdendo = true;
        
        for (int i = inimigos.Count - 1; i >= 0; i--) {
            if (inimigos[i] == null) {
                inimigos.RemoveAt(i); // Remove objetos destruídos da lista
                continue;
            }

            Inimigos scriptInimigo = inimigos[i].GetComponent<Inimigos>();
            if (scriptInimigo != null && scriptInimigo.vidaInimigo > 0) {
                scriptInimigo.anim.SetInteger("transition", 0);
                scriptInimigo.navMeshAgent.speed = 0;
            }
        }
    }

    public void DestruirTodosInimigos()
    {
        for (int i = inimigos.Count - 1; i >= 0; i--)
        {
            if (inimigos[i] != null)
            {
                Destroy(inimigos[i]);
            }
            inimigos.RemoveAt(i);
        }
    }
```

Esse script gerencia o surgimento de inimigos em locais pré-determinados com um intervalo de tempo específico. Ele foi projetado para ser usado em mecânicas específicas de fases, nas quais o jogador deve combater múltiplos inimigos para evitar ser derrotado. Além disso, o script permite desativar os inimigos quando o jogador é derrotado e oferece a funcionalidade de destruir todos os inimigos presentes na cena.

### Aparição de inimigos:

No método Start(), o comando "InvokeRepeating" chama periodicamente o método "SpawnInimigo", que é responsável por instanciar inimigos nos pontos de surgimento definidos.
O método "SpawnInimigo" seleciona aleatoriamente um ponto de surgimento e decide qual inimigo instanciar, entre "dinoPrefab" e "punkPrefab", com base em uma condição aleatória. Caso apenas um tipo de inimigo seja necessário, ele instancia sempre o "punkPrefab".

### Configuração dos inimigos:

Cada inimigo instanciado recebe configurações específicas, como referências ao personagem, posição de referência, barra de vida, sons de dano, e ferramenta associada à cena.
Em fases específicas, como a primeira (fase1), inimigos também interagem com uma barra de vida da Kombi, adicionando mais complexidade ao comportamento.

### Desativação dos inimigos:

O método "DesabilitarScriptsInimigos" é chamado quando o jogador é derrotado (vida menor ou igual a zero). Ele interrompe o comportamento dos inimigos restantes, como animações e movimentação, garantindo que a cena reflete o estado de derrota do jogador.

### Destruição dos inimigos:

O método "DestruirTodosInimigos" percorre a lista de inimigos instanciados e destrói todos os objetos ainda presentes na cena, limpando a lista no processo.

## Scripts modo furtivo
<div align="center">
 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/imgInimigoVisao.jpg" height="400px" />
</div>
Esses scripts foram utilizados na fase 2 e 4, atribuindo um movimento automático aos inimigos e uma área de visão, onde se o player entrar, ele começa a ser perseguido.

### Script movimento automático do inimigo

```C#
    private void Update()
    {
        if (podeMover && pontoAtual < pontosCaminho.Length)
        {
            moveAtePonto(pontosCaminho[pontoAtual]);

            if (Vector3.Distance(transform.position, pontosCaminho[pontoAtual].position) < 1f)
            {
                if(andandoFrente){
                    pontoAtual++;
                }
                else{
                    pontoAtual--;
                }
                
                if (pontoAtual == pontosCaminho.Length)
                {
                    andandoFrente = false;
                    pontoAtual--;
                    StartCoroutine(IntervaloParado());
                }

                if(pontoAtual == -1){
                    andandoFrente = true;
                    pontoAtual++;
                    StartCoroutine(IntervaloParado());
                }
            }
        }
    }

    IEnumerator IntervaloParado(){
        anim.SetInteger("transition", 0);
        podeMover = false;

        yield return new WaitForSeconds(5f);

        podeMover = true;
    }

    private void moveAtePonto(Transform targetPoint)
    {
        Vector3 direction = (targetPoint.position - transform.position).normalized;
        transform.position += direction * speed * Time.deltaTime;
        var rotation = Quaternion.LookRotation (targetPoint.position - transform.position);
        transform.rotation = Quaternion.Slerp (transform.rotation, rotation, Time.deltaTime * 2);
        anim.SetInteger("transition", 1);
    }
```

São definidos pontos de posição que orientam a direção do movimento dos inimigos. Quando o inimigo alcança um ponto, ele é imediatamente redirecionado para o próximo. Ao atingir o último ponto, uma "coroutine" é iniciada para controlar os intervalos, fazendo com que o inimigo permaneça parado por um tempo antes de retornar pelo mesmo caminho, mas na direção inversa.

### Script área de visão do inimigo

```C#
    void Update()
    {
        if(!pegou){
            DistanciaPlayer();

            // Verifica se o jogador está dentro do alcance da visão do inimigo
            if (PlayerNaArea())
            {         
                StartCoroutine(perseguirPlayer());
                pegou = true;
            }
            else
            {
                // Volta a cor original do Spot Light
                enemySpotlight.color = originalColor;
            }
        }
        else{
            // Muda a cor do Spot Light para vermelho
            enemySpotlight.color = alertColor;
            barraVisao.SetActive(false);
        }
    }

    IEnumerator perseguirPlayer(){  
        gameObject.tag = "inimigo";
        scriptAparecerTeclas.aparecer = false;
        scriptAparecerTeclas.texto = "";
        Destroy(costasInimigo);
        Destroy(GetComponent<InimigosMovimentoAuto>());  
        GetComponent<NavMeshAgent>().enabled = true;

        yield return new WaitForSeconds(0.5f);

        GetComponent<Inimigos>().enabled = true;
    }

    void DistanciaPlayer(){
        if(Vector3.Distance(transform.position, player[persoSelecionado.numPerso].GetComponent<Transform>().transform.position) <= 70f){
            barraVisao.GetComponent<Slider>().value -= 0.3f * Time.deltaTime;
        }
        else{
            barraVisao.GetComponent<Slider>().value = 1;
        }

        if(barraVisao.GetComponent<Slider>().value <= 0){
            StartCoroutine(perseguirPlayer());
            pegou = true;
        }
    }

    bool PlayerNaArea()
    {
         // Calcula a direção do inimigo para o jogador
        Vector3 directionToPlayer = player[persoSelecionado.numPerso].GetComponent<Transform>().position - transform.position;

        // Verifica se o jogador está dentro do cone de visão do Spot Light
        float angleToPlayer = Vector3.Angle(transform.forward, directionToPlayer);

        if (angleToPlayer < enemySpotlight.spotAngle / 2 && directionToPlayer.magnitude <= detectionRange)
        {
            // Verifica se há algum objeto na linha de visão que está em uma layer que bloqueia a visão
            if (!Physics.Linecast(transform.position, player[persoSelecionado.numPerso].GetComponent<Transform>().position, LayersBloqueadas))
            {
                return true; // Retorna verdadeiro se não houver bloqueio
            }
        }

        return false; // Retorna falso se o jogador estiver fora da visão ou bloqueado
    }
```

Para detectar se o jogador está na área de visão do inimigo, foi utilizado um "SpotLight" que define a área de alcance visual. Uma função booleana chamada "PlayerNaArea" foi criada para verificar, por meio de estruturas condicionais, o ângulo de visão do "SpotLight" e a distância entre o jogador e o inimigo. Para impedir que o jogador seja detectado quando estiver escondido atrás de objetos, foi utilizado o método "Linecast", que bloqueia a visibilidade ao colidir com objetos de uma layer(camada) específica configurada para ocultar o jogador.

Caso o jogador seja detectado, uma "coroutine" é ativada para controlar o intervalo, habilitando os scripts de ataque e movimento do inimigo, que passa a perseguir o jogador. Além disso, a cor do "SpotLight" muda para indicar que o jogador está sendo observado.

Esses inimigos também possuem uma barra deslizante (Slider) posicionada acima de suas cabeças, que diminui progressivamente enquanto o jogador permanece dentro de uma distância específica. Essa funcionalidade é gerenciada pela função "DistanciaPlayer".

### Script derrotar inimigo silenciosamente

```C#
void Update()
    {
        if(podeEliminar && Input.GetKeyDown(KeyCode.F)){
            personagem[persoSelecionado.numPerso].GetComponent<Animator>().SetBool("EliminouSilencio", true);
            StartCoroutine(inimigoEliminado());
        }
    }

    IEnumerator inimigoEliminado(){
        eliminou = true;
        podeEliminar = false;
        scriptAparecerTeclas.aparecer = false;
        scriptAparecerTeclas.texto = "";
        inimigo.GetComponent<InimigosMovimentoAuto>().enabled = false;
        inimigo.GetComponent<VisaoInimigos>().enabled = false;  

        yield return new WaitForSeconds(0.5f);

        personagem[persoSelecionado.numPerso].GetComponent<Animator>().SetBool("EliminouSilencio", false);
        inimigo.GetComponent<Animator>().SetBool("taMorrendo", true);
        inimigo.GetComponent<Animator>().SetInteger("transition", 2);
        somAbate.Play();

        yield return new WaitForSeconds(3.5f);

        Destroy(inimigo);
    }

    void OnTriggerStay(Collider other){
        if(other.gameObject.CompareTag("Player") && !eliminou){
            scriptAparecerTeclas.aparecer = true;
            scriptAparecerTeclas.texto = "Aperte \"F\" para eliminar o inimigo";
            podeEliminar = true;
        }
    }

    void OnTriggerExit(Collider other){
        if(other.gameObject.CompareTag("Player") && !eliminou){
            scriptAparecerTeclas.aparecer = false;
            scriptAparecerTeclas.texto = "";
            podeEliminar = false;
        }
    }
```

É possível derrotar o inimigo de forma silenciosa. Para isso, foi adicionado um collider com a opção trigger ativada na área das costas do inimigo. Quando o jogador entra nesse espaço, a opção de pressionar a tecla "F" para derrotá-lo é habilitada.

Ao pressionar a tecla, uma coroutine é iniciada, ativando as animações do jogador realizando o ataque e do inimigo sendo derrotado. Simultaneamente, todas as propriedades do inimigo são desativadas, garantindo que ele não possa reagir, e o inimigo é destruído após um curto intervalo de tempo.