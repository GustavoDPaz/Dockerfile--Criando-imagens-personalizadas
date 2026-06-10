
# Dockerização de Aplicação Python

## Estrutura do Projeto

* `app.py`: Código da aplicação Flask.
* `requirements.txt`: Dependências do projeto (Flask).
* `.dockerignore`: Arquivos e pastas excluídos do contexto do Docker.
* `Dockerfile`: Instruções de construção da imagem.

## Instruções de Construção (Build)

Para construir a imagem Docker a partir do Dockerfile local, execute o seguinte comando no terminal da pasta do projeto:

```bash
docker build -t app-python-docker .

![imagem logs container](image.png)