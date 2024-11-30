# Scripts gerais

Foram utilizados diversos scripts que estão presentes em diferentes cenas.

## Selecionar personagem jogável

<div align="center">
 <img src="https://github.com/CauaSilva28/K.A.D-Unity-TCC/blob/main/imgWiki/telaPersonagens.jpg" height="400px" />
</div>

```C#    
    public void SelecionarJeronimo()
    {
        numPerso = 0;
        somSelect.Play();
        StartCoroutine(SelecionarPersonagem());
    }

    public void SelecionarSeuZe()
    {
        numPerso = 1;
        somSelect.Play();
        StartCoroutine(SelecionarPersonagem());
    }

    public void SelecionarMirela()
    {
        numPerso = 2;
        somSelect.Play();
        StartCoroutine(SelecionarPersonagem());
    }

    public void SelecionarEnzo()
    {
        numPerso = 3;
        somSelect.Play();
        StartCoroutine(SelecionarPersonagem());
    }

    IEnumerator SelecionarPersonagem(){
        telaTransicao.SetActive(true);
        telaTransicao.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(4f);

        for(int i = 0;i<localNomePerso.Length;i++){
            localNomePerso[i].text = PersoNome[numPerso];
        }

        PersonagensSelecao[numPerso].SetActive(true);
        localImgPerso.sprite = PersoImg[numPerso];
        localImgFerramenta.sprite = FerramentaPersoImg[numPerso];
        
        jogo.SetActive(true);
        naoJogo.SetActive(false);
    }
```

O script foi utilizado para realizar a escolha entre os 4 personagens jogáveis, para isso, foram criadas funções para cada um, onde foram atribuídas em uma tela com suas imagens que são botões. Ao clicar em algum, o número referente ao personagem é atribuído e uma coroutine que controla o intervalo de transição entre as telas é iniciada.

## Aparecer textos na tela

```C#
    void Update()
    {
        if(aparecer){
            StopAllCoroutines();
            elementoTeclas.SetActive(true);
            elementoTeclas.GetComponent<Animator>().SetInteger("transition", 1);
            textoTeclas.text = texto;
        }
        else{
            StartCoroutine(SairTextoTeclas());
        }
    }

    IEnumerator SairTextoTeclas(){
        elementoTeclas.GetComponent<Animator>().SetInteger("transition", 2);

        yield return new WaitForSeconds(1f);

        elementoTeclas.GetComponent<Animator>().SetInteger("transition", 0);
        elementoTeclas.SetActive(false);
        textoTeclas.text = "";
    }
```

Este script exibe mensagens temporárias na interface do usuário quando o jogador entra em uma área específica. Ele ativa um painel com texto, utilizando animações para transições suaves de entrada e saída, e remove o texto após um tempo ou quando o jogador sai da área.

Ele foi utilizado para mostrar os objetivos do jogo e as teclas que devem ser apertadas em determinados momentos.

## Diálogos

```C#
    void Update()
    {
        adicionandoElementosPersosJogaveis();

        if (aparecerFalas)
        {
            telaDialogo.SetActive(true);
            telaDialogo.GetComponent<Animator>().SetInteger("transicao", 1);
            
            if (!iniciarDialogo)
            {
                StartCoroutine(ExibirDialogo());
                iniciarDialogo = true;       
            }
        }
    }

    IEnumerator ExibirDialogo(){
        for(int i = 0 ; i < dialogo.Length ; i++){
            nomePersonagem.text = nomePersonagemStr[i];
            imagemPersonagem.sprite = imgPersonagens[i];

            yield return new WaitForSeconds(0.5f);

            elementosDialogo.GetComponent<Animator>().SetInteger("transicao", 1);

            yield return new WaitForSeconds(1f);

            audiosInicioDialogo[i].Play();

            dialogoTexto.text = ""; 
            foreach (char letter in dialogo[i])
            {
                dialogoTexto.text += letter;
                audioTexto.SetActive(true);
                yield return new WaitForSeconds(segundosletras);
            }

            yield return dialogoTexto.text == dialogo[i];

            audioTexto.SetActive(false);

            yield return new WaitForSeconds(segundosPassarFala);

            elementosDialogo.GetComponent<Animator>().SetInteger("transicao", 2);

            yield return new WaitForSeconds(1f);

            dialogoTexto.text = ""; 

            yield return new WaitForSeconds(0.5f);
        }

        telaDialogo.GetComponent<Animator>().SetInteger("transicao", 2);
        aparecerFalas = false;

        yield return new WaitForSeconds(1f);

        telaDialogo.SetActive(false);
        Destroy(gameObject);
    }

    private void adicionandoElementosPersosJogaveis(){
        for(int i = 0 ; i < dialogo.Length ; i++){
            
            if(nomePersonagemStr[i] == "Personagem"){
                nomePersonagemStr[i] = nomePersoJogaveis[selecaoPerso.numPerso];
            }

            if(imgPersonagens[i] == null){
                imgPersonagens[i] = imgPersoJogaveis[selecaoPerso.numPerso];
            }

            if(audiosInicioDialogo[i] == null){
                audiosInicioDialogo[i] = audioPersoJogaveis[selecaoPerso.numPerso];
            }
            
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            if(!apareceu){
                aparecerFalas = true; 
                apareceu = true;
            }
        }
    }
```

Este script controla o sistema de diálogos automáticos do jogo. Ele exibe uma sequência de falas com texto, imagem e áudio associados a personagens, utilizando animações para transições suaves entre diálogos. O sistema personaliza os diálogos de acordo com o personagem jogável selecionado e inicia quando o jogador entra em uma área específica. Após exibir todas as falas, o painel de diálogo é fechado e o objeto que contém o script é destruído.

## Pause do jogo

```C#
    public void volumeMusica(){
        float volume = barraVolumeMusica.value;
        mixer.SetFloat("musica", Mathf.Log10(volume)*20);
    }

    // Update is called once per frame
    void Update()
    {   
        // Obtém todos os AudioSource no objeto (e seus filhos)
        allAudioSources = GetComponentsInChildren<AudioSource>();
        
        if(!perdendo){
            if(pausado){
                if(Input.GetKeyDown(KeyCode.Escape)){
                    Despausar();
                    voltarPause();
                }
            }
            else{
                if(Input.GetKeyDown(KeyCode.Escape)){
                    PauseJogo();
                }
            }
        }
    }

    void PauseJogo()
    {
        pausado = true;
        pauseMenu.SetActive(true);
        Time.timeScale = 0;
        Cursor.lockState = CursorLockMode.None;

        // Pausa todos os áudios
        for (int i = 0; i < allAudioSources.Length; i++)
        {
            if (allAudioSources[i] != null)
            {
                allAudioSources[i].Pause();
            }
        }
    }

    public void Despausar()
    {
        somClick.Play();
        pausado = false;
        pauseMenu.SetActive(false);
        Time.timeScale = 1;
        Cursor.lockState = CursorLockMode.Locked;

        // Retoma todos os áudios
        for (int i = 0; i < allAudioSources.Length; i++)
        {
            if (allAudioSources[i] != null)
            {
                allAudioSources[i].UnPause();
            }
        }
    }

    public void ReiniciarFase(){
        somClick.Play();
        Time.timeScale = 1;
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }

    public void abrirControles()
    {
        somClick.Play();
        telaControles.SetActive(true);
    }

    public void voltarPause()
    {
        somClick.Play();
        telaControles.SetActive(false);
    }

    public void voltarMenu()
    {
        somClick.Play();
        Time.timeScale = 1;
        SceneManager.LoadScene("Menu");
    }
```

Este script gerencia o sistema de pausa do jogo. Ele permite pausar e despausar o jogo, exibindo um menu de pausa com opções como ajustar o volume da música, reiniciar a fase, abrir a tela de controles e voltar ao menu principal. Durante a pausa, o tempo do jogo é congelado e todos os áudios são pausados, retomando quando o jogo é despausado. O sistema é ativado/desativado ao pressionar a tecla "Esc".

O volume da música é alterado através de um mixer ligado a um slider.

## Verificar progresso

```C#
    public GameObject[] fasesTrancada;
    // Start is called before the first frame update
    void Start()
    {
        if (PlayerPrefs.GetInt("Fase1Completa", 0) == 1)
        {   
            fasesTrancada[0].SetActive(false);
        }

        if (PlayerPrefs.GetInt("Fase2Completa", 0) == 1)
        {
            fasesTrancada[1].SetActive(false);
        }

        if (PlayerPrefs.GetInt("Fase3Completa", 0) == 1)
        {
            fasesTrancada[2].SetActive(false);
        }

        if (PlayerPrefs.GetInt("Fase4Completa", 0) == 1)
        {
            fasesTrancada[3].SetActive(false);
        }
    }
```

Este script verifica o progresso do jogador no jogo e desbloqueia fases concluídas. Utilizando o sistema "PlayerPrefs", ele verifica se cada fase foi marcada como concluída (valor 1) e desativa os objetos correspondentes que indicam que a fase está bloqueada. Isso ocorre no início do jogo, permitindo que o jogador acesse apenas as fases já completadas.

Essa função garante que os dados do jogador sejam armazenados de forma segura no sistema, permitindo sua recuperação em sessões futuras.
