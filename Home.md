**CREATE DATABASE**<br><br><br>
Nome<br><br>
CREATE DATABASE -- cria um banco de dados<br><br><br>
Sinopse<br><br>
CREATE DATABASE nome<br>
    [ [ WITH ] [ OWNER [=] dono_do_banco_de_dados ]<br>
           [ TEMPLATE [=] modelo ]<br>
           [ ENCODING [=] codificação ]<br>
           [ TABLESPACE [=] espaço_de_tabelas ]<br>
           [ CONNECTION LIMIT [=] limite_de_conexões ] ]<br><br><br>
Descrição<br><br>
O comando CREATE DATABASE cria um banco de dados do PostgreSQL.<br>
Para poder criar um banco de dados é necessário ser um superusuário ou possuir o privilégio especial CREATEDB.<br>


------------------------


**DROP DATABASE**<br><br><br>
Nome<br><br>
DROP DATABASE<br><br><br>
Sinopse<br><br>
DROP DATABASE name<br><br><br>
Descrição<br><br>
Use o comando DROP DATABASE para descartar um banco de dados. Ele também remove as entradas do catálogo para o banco de dados e exclui o diretório que contém os dados. O comando DROP DATABASE não pode ser desfeito. Não é possível emitir esse comando enquanto se está conectado ao banco de dados de destino.
<br>


------------------------


**CREATE TABLE**<br><br><br>
Nome<br><br>
CREATE TABLE<br><br><br>
Sinopse<br><br>
CREATE [ TEMPORARY | TEMP ] TABLE <br><BR><BR>
Descrição<br><br>
Use o comando CREATE TABLE para criar uma nova tabela inicialmente vazia no banco de dados atual. O comando CREATE TABLE cria automaticamente um tipo de dado que representa o tipo tupla (tipo de estrutura) correspondente a uma linha da tabela.
<br>