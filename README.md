# UNCHAINED SOUL RPG — Android

Projeto Android WebView do RPG UNCHAINED SOUL. Inclui protótipo 3D, controles de toque e importação de modelos GLB pelo seletor nativo Android.

## Estado deste repositório
Esta primeira publicação organiza os arquivos-fonte recebidos na conversa. O bioma **Abismo Vulcânico** foi adicionado à cena Three.js como ambiente 3D procedural: fortaleza gótica, torres, terreno vulcânico, rios de lava, espinhos de obsidiana, monólitos e iluminação vermelha. Ele aparece como área especial de nível 45+. A cena Three.js usa CDN e requer internet; o Import Map mapeia o módulo `three` usado pelo GLTFLoader. O arquivo GLB independente ainda não está armazenado neste repositório; o bioma integrado é construído em tempo de execução.

## Compilar
Abra o projeto no Android Studio com JDK 17 e deixe o Gradle sincronizar. Ou adicione o Gradle Wrapper e use GitHub Actions.
