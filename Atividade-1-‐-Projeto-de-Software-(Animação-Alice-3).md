# Atividade 1 - Projeto de Software (Animação Alice 3)

**Autores:**
* Pedro Araújo Botelho - RA: 10738317
* Pedro Nicoletti Galante - RA: 10436275
---

## 1) Storyboard

<img width="1058" height="709" alt="StoryBoard_Atv1_PS" src="https://github.com/user-attachments/assets/91be9517-d913-481e-bec5-6025560d93ed" />

## 2) Planejamento da Implementação

O software consiste em uma animação 3D interativa desenvolvida na engine Alice 3. A narrativa acompanha um gato preto que deseja dormir, mas lembra que precisa fazer uma "atividade de P.S.". Ao se dirigir ao computador, o sistema solicita que ele pressione a tecla "Any". O personagem procura literalmente por uma tecla com a inscrição "Any" e, ao não encontrá-la, desiste da tarefa e volta a dormir.

### Arquitetura e POO
* **Arquitetura Baseada em Eventos:** O fluxo é engatilhado por ouvintes de eventos (*Event Listeners*), registrando um `SceneActivationListener` que dispara o método principal.
* **Grafo de Cena:** A classe `Scene` atua como um contêiner raiz que gerencia múltiplos componentes hierárquicos (atores e objetos 3D), cada um mantendo seu estado local de forma independente.
* **POO:** 
  * **Instanciação:** O cenário compõe-se de instâncias específicas (`desk`, `computer`, `blackCat`, e objetos `Billboard` para os close-ups).
  * **Herança:** Objetos inanimados herdam de `SProp`. O protagonista `BlackCat` herda de `Biped` e `SJointedModel`.
  * **Encapsulamento:** As instâncias possuem acesso `PRIVATE`. A manipulação de estados ocorre via setters/getters (ex: `setOpacity`, `getRightEar`).
  * **Polimorfismo:** Uso de métodos sobrecarregados parametrizados dinamicamente (ex: método `think` com *factory* de animação `duration(1.0)`).

### Fases de Implementação (myFirstMethod)
* **Fase 1 (Setup):** O monólogo inicial através de métodos de fala/pensamento ("wait, I forgot, I need to do that P.S activity").
* **Fase 2 (Deslocamento):** Alterar a pose do gato para `STANDING_POSE`, invocar `turnToFace` para o computador e executar a transição espacial via `move`.
* **Fase 3 (Interação):** Orientar a visão para o monitor, alternar a opacidade dos `billboards` (0.0 para 1.0) para emular as telas do storyboard ("TO START PRESS ANY KEY"), e acionar o método `say` com a piada visual.
* **Fase 4 (Resolução):** Rotação no eixo Y, execução de rotina de movimentação reversa para a cama, e redefinição para `RESTING_POSE` com pensamento final de sono ("Z z z z z").

---

## 3) Link para o Arquivo do projeto do Alice
[Clique aqui para acessar o arquivo do projeto (.a3p) (link 1)](https://drive.google.com/file/d/1yHg1MvbFrgQY5D7RDAUVQe6fFXxy0SK5/view?usp=drivesdk)

[Em caso de erro no arquivo do link acima, clique neste (link 2)](https://drive.google.com/file/d/130x5U2nMqJ5wrdfP2pP-vP1Ud0_nrsP5/view?usp=drive_link)

## 4) Link para o vídeo com a explicação
[Clique aqui para assistir ao vídeo explicativo](https://drive.google.com/file/d/1CAvkjvBqlxUhiAsBqiWXn4CSAt-yvATP/view?usp=sharing)