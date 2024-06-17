
# FastAPI Documentação

## Conteúdo criado para auxiliar no curso do Eduardo Mendes o Dunossauro
Lindo direto para o material  | Curso FastAPI | 
:---------: | :------:
[FastAPI do Zero](https://fastapidozero.dunossauro.com/) | [Playlist Youtube](https://www.youtube.com/playlist?list=PLOQgLBuj2-3IuFbt-wJw2p2NiV9WTRzIP) | 

## 1. Configurar Ambiente Windows para FastAPI
Para mais detalhes, acesse [FastAPI do Zero](https://fastapidozero.dunossauro.com/01/#__tabbed_1_2).

## 2. Instalar Ferramentas Necessárias

### 2.1 Instalar `pyenv`
Para instalar o `pyenv`, siga as instruções no [site oficial](https://pypi.org/project/pyenv-win/).

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
```

### 2.2 Instalar `pipx`
```bash
pip install pipx
```

### 2.3 Instalar `poetry`
```bash
pipx install poetry
```

Para atualizar o `poetry`, utilize:
```bash
pipx upgrade poetry
```

### 2.4 Instalar `ignr` para criar `.gitignore`
```bash
pipx install ignr
```

## 3. Iniciando com `poetry`

### 3.1 Criar um novo projeto
```bash
poetry new fast_zero
```

### 3.2 Instalar dependências do projeto
```bash
poetry install
```

Caso não funcione, utilize:
```bash
poetry lock
```

### 3.3 Adicionar dependências
Para instalar a biblioteca `fastapi`:
```bash
poetry add fastapi
```

Se o comando acima não funcionar, atualize com:
```bash
poetry update fastapi
```

Para instalar a última versão disponível:
```bash
poetry add fastapi@latest
```

### 3.4 Verificar todas as bibliotecas instaladas
```bash
poetry show
```

### 3.5 Executar o arquivo `.py`
Antes de executar, ative o ambiente virtual:
```bash
poetry shell
```

Para executar o arquivo principal `app.py`:
```bash
uvicorn app:app --reload
```

### 3.6 Exibir diretório criado no Windows 11
```bash
tree /f
```

**Observação**: O arquivo `poetry.lock` pode ser adicionado ao GitHub (remova do `.gitignore`).

## 4. Documentação do Swagger
Acesse a documentação do Swagger e ReDoc:
- [Swagger](http://127.0.0.1:8000/docs)
- [ReDoc](http://127.0.0.1:8000/redoc)

## 5. Instalando Ferramentas Úteis para FastAPI

### 5.1 Instalar `Ruff` (Linter)
Adicione `Ruff` como dependência de desenvolvimento:
```bash
poetry add --group dev ruff
```

### 5.2 Configurar `Ruff`
Adicione as seguintes configurações no arquivo `pyproject.toml`:

#### 1. Configurar limite de linha e excluir migrações
```toml
[tool.ruff]
line-length = 79
extend-exclude = ['migrations']
```

#### 2. Selecionar linters
```toml
[tool.ruff.lint]
preview = true
select = ['I', 'F', 'E', 'W', 'PL', 'PT']
```

#### 3. Formatador de código
```toml
[tool.ruff.format]
preview = true
quote-style = 'single'
```

### 5.3 Verificar o código
```bash
ruff check .
```

### 5.4 Organizar o código
```bash
ruff check . --fix
```

### 5.5 Formatar o código
```bash
ruff format .
```

Quando tudo estiver correto, aparecerá a mensagem: "all checks passed!".

## 6. Pytest

### 6.1  Instalar `Pytest` (testar código)
```bash
poetry add --group dev pytest pytest-cov
```

### 6.2 Adicionando no arquivo `toml`
```toml
[tool.pytest.ini_options]
pythonpath = "."
addopts = '-p no:warnings'
```

### 6.3 Verificar o que esta ou não testado `especificando o diretório`
```bash
pytest --cov=fast_zero
```

### 6.4 Gerar arquivo Html para verificar o testes
```bash
coverage html
```

## 7. taskipy

### 7.1 Instalar taskipy para lembrar de comandos 
Vamos adicionar esse comando no nosso poetry
```bash
poetry add --group dev taskipy
```

### 7.2 Criar minha taskipy no arquivo `toml`
```toml
[tool.taskipy.tasks]
run = 'fastapi dev fast_zero/app.py'
```

### 7.3 Agora posso rodar um comando simples para rodar o projeto
```bash
task run
```
ao invés de rodar
```bash
fastapi dev fast_zero/app.py
```

### 7.4 editar o arquivo `toml` como fizemos no passo 7.2 incluíndo testes
```toml
[tool.taskipy.tasks]
run = 'fastapi dev fast_zero/app.py'
test = 'pytest -s -x --cov=fast_zero -vv'
```

### 7.5 vamos retornar ao arquivo 7.2 e adicionar lint (podemos concatenar entre outras coisas)`
no comando lint abaixo, repare que utilizei dois "&& (ecomercial)" caso esteja no mac e linux pode utilizar ;
```toml
[tool.taskipy.tasks]
lint = 'ruff check . && ruff check . --diff'
format = 'ruff check . --fix && ruff format .'
```
### 7.6 executando cadeira de comandos para executar os testes.
isso verifica se esta tudo certo, vamos retornar no 7.2 e editar os arquivos novamente.
```toml
pre_test = 'task lint'
test = 'pytest -s -x --cov=fast_zero -vv'
post_test = 'coverage html'
````

### 7.8 Sendo assim, ficaremos com o arquivo completo 7.2
```toml
[tool.taskipy.tasks]
run = 'fastapi dev fast_zero/app.py'
pre_test = 'task lint'
test = 'pytest -s -x --cov=fast_zero -vv'
post_test = 'coverage html'
lint = 'ruff check . && ruff check . --diff'
format = 'ruff check . --fix && ruff format .'
```

### 7.9 caso eu queira ver todos os comandos task
```bash
task --list
```

## 8. Criar um arquivo de testes

### 8.1 Criar um arquivo no diretório `tests` com o nome abaixo:
```bash
touch test_app.py
```

### 8.2 Trabalhar no arquivo de test
A estrutura de um teste
* Organizar (Arrange)
* Agir (Act)
* Afirmar (Assert)
* teardown

### 8.3 Escrevendo Testes
```test_app.py
from http import HTTPStatus

from fastapi.testclient import TestClient

from fast_zero.app import app


def test_read_root_deve_retornar_ok_e_ola_mundo():
    client = TestClient(app)  # Arrange (Organização)

    response = client.get('/')  # Act (ação)

    assert response.status_code == HTTPStatus.OK  # Assert (ok)
    assert response.json() == {'message': 'Olá, Mundo!'}  # Assert
```


