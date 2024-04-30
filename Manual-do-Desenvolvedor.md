# Ambiente de desenvolvimento
Para rodar o projeto, é necessário estar na branch V2, e ter o python 3.12 para funcionar. A aplicação possui um arquivo chamado requirements.txt que se encontra dentro da pasta precoMedioApi, este arquivo possui todas as bibliotecas pendentes para rodar o projeto, usando o comando **pip install -r requirements.txt** você baixa todas as dependências necessarias. Para fazer as requisições é recomendado o uso do postman ou insomnia para fazer as requisições. Para o banco de dados, é necessario instalar o sqlLite, pois o Django tem suporte integrado para o uso do SQL, para isso é necessário rodar o comando **python manage.py migrate** e **python3 manage.py makemigrations PrecoMedioApp**, assim as tabelas irão ser criadas no SQL. A aplicação também está em um contêiner docker, para rodar em qualquer ambiente.

![image](https://github.com/MLRG-CEFET-RJ/precomedio/assets/60118286/1b5d479b-a74f-4f23-9599-9a50f57a8dc2)

![Imagem do WhatsApp de 2024-04-14 à(s) 13 33 53_a39235e4](https://github.com/MLRG-CEFET-RJ/precomedio/assets/54674300/586d1116-66dc-4f6c-9e26-c1ab272c7678)


# Manual do usuário
Pra o usuário, a ferramenta será de busca de preço médio de produtos. O usuário ira ter um perfil, onde poderá favorita suas lojas e produtos.