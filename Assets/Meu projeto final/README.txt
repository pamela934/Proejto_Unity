PROJETO FINAL - MEU PRIMEIRO AMBIENTE VR
Residência em TIC 29 - Web 3.0

=====================================
NOME DO PROJETO
=====================================
As 7 Maravilhas do Mundo Moderno em VR

=====================================
DESCRIÇÃO
=====================================
Ambiente virtual em primeira pessoa que recria as 7 Maravilhas 
do Mundo Moderno, permitindo ao usuário explorar livremente 
monumentos icônicos como o Cristo Redentor, Taj Mahal, 
Machu Picchu, Coliseu, Chichén Itzá, Grande Muralha da China 
e a Petra.

=====================================
COMO Usar
=====================================
- Mouse — Olhar ao redor
- ESC — Liberar o cursor do mouse

=====================================
OBJETOS NA CENA
=====================================
- Cristo Redentor (Brasil)
- Taj Mahal (Índia)
- Machu Picchu (Peru)
- Coliseu (Itália)
- Chichén Itzá (México)
- Grande Muralha da China (China)
- Petra (Jordânia)
- Skybox configurado

=====================================
ESTRUTURA DO PROJETO
=====================================
Assets/
  Meu projeto final/         → Modelos 3D (.fbx) e texturas
    textura_chichen_itza/
    textura_coliseu/
    textura_cristo_redentor/
    textura_machu_pichu/
    textura_Muralha_da_china/
    textura_Petra/
    textura_Taj_Mahal/

  Materials/                 → Materiais aplicados aos modelos
    Material_cristo_redentor/ → Materiais do Cristo Redentor
    Material_Taj_Mahal/       → Materiais do Taj Mahal

  Scenes/                    → Cena principal do projeto
  Settings/                  → Configurações do projeto

=====================================
TECNOLOGIAS UTILIZADAS
=====================================
- Unity 6.3 LTS (6000.3.8f1)
- Meta XR SDK (com.meta.xr.sdk.all)
- OpenXR Plugin
- C# para scripting de movimentação

=====================================
DIFICULDADES ENCONTRADAS
=====================================
1. Configuração do Meta XR SDK: Foi necessário entender a 
   diferença entre o Oculus e o OpenXR como Plug-in Provider,
   além de instalar o pacote correto pelo Package Manager.

2. Instalação do módulo Android: O suporte a Android não 
   estava instalado inicialmente, exigindo acesso ao Unity Hub
   para adicionar os módulos necessários.

3. Script de movimentação: Entender a estrutura de 
   Parent/Child na Hierarchy para separar a rotação horizontal
   (Player) da vertical (câmera) corretamente.

4. Organização do projeto: Manter uma hierarquia limpa e 
   nomear corretamente todos os assets e objetos da cena.

=====================================
AUTOR
=====================================
Residência em TIC 29 - Web 3.0
Data: Março 2026