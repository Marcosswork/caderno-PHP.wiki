# Crindo o BD 
## Entre no mysql
* CREATE DATABASE escola;

## Crie uma tabela (opcional)
* USE escola;

* CREATE TABLE alunos (
* id int auto_increment PRIMARY KEY,
* nome VARCHAR(100),
* idade INT,
* curso VARCHAR(100)
* );

## Escreva o códig PHP para conexão
* !DOCTYPE html
* html lang="pt-br"
* head
*     meta charset="UTF-8"
*     meta name="viewport" content="width=device-width, initial-scale=1.0"
*     title>Conexão com Banco de Dados</title
* /head
* body
  *   ?php
  *   // Variáveis de conexão
  *   $servidor = "localhost";
  *   $usuario = "seu_usuario"; // Substitua pelo nome de usuário do seu banco de dados
  *   $senha = "sua_senha"; // Substitua pela senha do seu banco de dados
  *   $nomedb = "escola";

*     // Conexão
 *    $conn = new mysqli($servidor, $usuario, $senha, $nomedb);

*     // Checa conexão
*     if ($conn->connect_error) {
*         die("Conexão falhou: " . $conn->connect_error);
  *   }
    * echo "Conectado ao banco de dados" . "<br>";
 *    ?
* /body
* /html

## Consulta ao bd:

* !DOCTYPE html
* html lang="pt-br"
* head
    * meta charset="UTF-8"
    * meta name="viewport" content="width=device-width, initial-scale=1.0"
    * title Conexão com banco de Dados /title
*/head
* body
*     ?php
*     // Teste do PHP
*     echo "PHP funcionando!<br>";

*     // Inclui o arquivo de conexão
*     include 'conecta.php';

*     // Consulta ao banco de dados
*     $sql = "SELECT * FROM agenda";
*     $result = $conn->query($sql);

*     if ($result->num_rows > 0) {
*         // Exibe os dados de cada linha
      *   while ($row = $result->fetch_assoc()) {
*             echo "ID: " . $row["id"] . " - Nome: " . $row["nome"] . " " . $row["sobrenome"] . "<br>";
*         }
*     } else {
*         echo "0 resultados";
*     }
*     $conn->close(); // Fecha a conexão
*     ?
* /body
* /html

# PT FINAL
##  Criar bd:
* CREATE DATABASE escola2;

## Criar tabela agenda:
* USE escola2;
* CREATE TABLE agenda (id INT AUTO_INCREMENT PRIMARY KEY, nome VARCHAR(50), telefone VARCHAR(20));

## Inserindo dados na tabela

* INSERT INTO agenda (nome, telefone) 
* VALUES ('Fulano','123456789'),
* ('Ciclano','234567891'),
* ('Beltrano de tal', '345678912');
