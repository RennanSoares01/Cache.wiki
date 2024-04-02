TUTORIAL PARA IMPLEMENTAR E UTILIZAR O CACHE EM UMA APLICAÇÃO REST

1 - Verificar se tem instalado Python e Flask em seu ambiente. 

2 - Instalar o Flask-Caching e para isso, você precisa abrir o terminal e executar o seguinte comando: pip install Flask-Caching

3 - Criar um arquivo chamado 'app.py' e dentro desse arquivo, escrever as seguintes linhas de código: 

from flask import Flask
from flask_caching import Cache

app = Flask(__name__)
cache = Cache(app, config={'CACHE_TYPE': 'simple'})

@app.route('/')
@cache.cached(timeout=60)
def index():
    return 'Hello, world!'

if __name__ == '__main__':
    app.run(debug=True)

4 - Para testar a sua aplicação, dê o comando: python app.py 

5 - Após isso, abra seu navegador e escreva a URL que foi gerada. 

6 - Irá aparecer a mensagem "Hello World" e se você ir atualizando a página, irá ver que o tempo de resposta continua rápido devido ao cache. 

Impactos do cache: O cache reduz o tempo de resposta do servidor, deixando melhor para o usuário.

Limitações: Tem um problema que se o cache não for configurado corretamente, ele pode trazer respostas desatualizadas e também ele acaba consumindo mais memória.

Benefícios: O cache melhora o desempenho da aplicação, ajudando a evitar que o servidor se sobrecarregue e aumenta a escalabilidade.