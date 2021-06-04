### ⚙ Arquitetura

**História**<br>
Exemplo arquivo json responsável pro direcionar os acontecimentos ao decorrer da história.
```
[
  {
      "id":"1a",
      "turnSide":"neutral",
      "whoSpeaks":"Master",
      "words":["Olá guerreiros","Bem vindos ao caos","Preparados para sofrer?"],
      "wordsSongsPath":["etc/songs/speaks1.mp3"],
      "enemy":["cavaleiro"],
      "currentScenario":"taberna",
      "commands":["showButtons"],
      "showButtons":["Sim", "Não", "Estou pronto pra morte!"],
      "routes":["2a","3a","4a"]
  },
]
```

- ``id`` -> Endereço
- ``turnSide`` -> De qual lado é quem está falando (neutral, enemy, player)
- ``whoSpeaks`` -> Nome da pessoa que esta falando
- ``words`` -> Falas
- ``wordsSongsPath`` -> Caminho do arquivo de audio das falas
- ``enemy`` -> Endereço dos personagens que estão a falar e batalhar (caso o atributo "battle" exista na chave ``commands``)
- ``currentScenario`` -> Cenário
- ``commands`` -> Armazenará atributos que definirão certos comportamentos (``showButtons`` = Define o aparecimentos de botões de escolha na tela)
- ``showButtons`` -> Textos dos botões que irão aparecer (valor definido pela quantidade de atributos)
- ``routes`` -> Armazena o endereço dos proximos segmentos de script;
- ``loading`` -> Se existir essa chave, seu atributo (no loading.json) irá indicar os dados que serão mostrados na tela de carregamento
 
 Comportamentos da chave ``commands``:
   - ``showButtons`` -> Faz aparecer os botões de pergunta, eles são de acordo com a quandidade de textos na chave ``showButtons``
   - ``battle`` -> Indica que ao final dos textos de fala se iniciará o combate, ele vai de acordo com a quantidade e inimigos que se tem atribuidos na chave ``enemy``
   - ``changeScenario`` -> Indica a mudança de scenario (a view mudará imagem de fundo)
   - ``changeMusic`` -> Indica mudança de musica de fundo

**Cenário**<br>
Exemplo arquivo json responsável por conter dados de informações de cenários pertencentes ao mapa do jogo.
```
[
  {
      "id":"taberna",
      "pathImage":"path/img.png"
  }
]
```

- ``id`` -> Endereço
- ``pathImage`` -> Caminho para o documento da imagem de fundo do respectivo cenário

**Personagens**<br>
Exemplo arquivo json com dados dos personagens não jogáveis.
```
[
  {
		"id":"cavaleiro1",
		"name":"Erick Mavine ou só Cavaleiro, depende se é um NPC de fundo ou um NPC importante"
		"life": 100.0,
		"damage":20,
		"skill":"lançada",
		"pathimagebody": "pasta/imagemdecorpodoarqueiroY.png",
		"pathimageface": "pasta/imagemderostodoarqueiroY.png"
	},
]
```

- ``id`` -> Endereço
- ``name`` -> Nome do personagem
- ``damage`` -> Dano do personagem
- ``life`` -> Vida do inimigo
- ``skill`` -> Nome da habilidade de combate usada pelo personagem
- ``pathimagebody`` -> Caminho para o documento da imagem de corpo do personagem
- ``pathimageface`` -> Caminho para o documento da imagem de rosto do personagem

**Loadings**<br>
Aquivo json com dados que serão apresentados em cada tela de carregamento
```
[
	{
		"id":"city",
		"title":"Sanctus Helene",
        	"description":"A cidade de Sanctus Helene é x y z..",
		"music":"pasta/sanctusHeleneLoading.mp3",
		"pathImage":"pasta/sanctusHeleneLoading.png"
	},
]
```

- ``id`` -> Endereço
- ``title`` -> Titulo apresentado na tela
- ``description`` -> Descrição apresentada na tela
- ``music`` -> Caminho do arquivo da musica de fundo
- ``pathImage`` -> Caminho do arquivo com a imagem de fundo 

