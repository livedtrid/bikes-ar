# bikes-ar
Model Viewer Demo — template didática de Google Model Viewer e WebAR.

## Como substituir os modelos 3D

1. **Modelos `.glb`:** coloca os três ficheiros em `assets/models/`.
2. **Imagens `.png`:** coloca as três imagens (usadas como poster e como imagem do botão) também em `assets/models/`.
3. **Código a editar:** abre `index.html` e procura `INÍCIO DA ÁREA EDITÁVEL PELOS ALUNOS`. Só deves editar o que estiver entre esse comentário e `FIM DA ÁREA EDITÁVEL PELOS ALUNOS`.
4. **Caminhos:** substitui os seis caminhos (`glb` e `png` de cada modelo), junto dos comentários `✏️ ALUNO`. Usa caminhos relativos, por exemplo `assets/models/o-meu-modelo.glb`. Cada caminho é definido apenas uma vez.
5. **Verificar:** serve o projeto com `python -m http.server 8000`, abre `http://localhost:8000/` e confirma que o primeiro modelo carrega, e que ao clicar em cada botão mudam o modelo, o poster e o botão selecionado (borda azul).
6. **Testar AR:** publica no GitHub Pages (HTTPS) e abre o endereço num telemóvel compatível (Android com ARCore / iPhone com Quick Look). Toca em "View in your space".

> **Nota importante:** o GitHub Pages distingue maiúsculas de minúsculas. `Bike.glb` e `bike.glb` são ficheiros diferentes; o nome no código tem de ser exatamente igual ao do ficheiro (incluindo a extensão). Evita espaços e acentos nos nomes.
