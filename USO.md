Iniciando o uso da classe:
Como todas as bibliotecas para o python a importação do objeto raiz da classe é feito a partir
da seguinte sintaxe:

from dStorage.core import dStorage.

Em seguida vamos criar o primeiro objeto.

objeto = dStorage([0, "louren", "miggy", "louren@miggy"], ["id", "nome", "sobrenome", "email"])

Agora podemos suar a função show do objeto do tipo dStorage.

objeto.show()