# Scripts gerais

Foram utilizados diversos scripts que estão presentes em diferentes cenas.

## Selecionar personagem jogável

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